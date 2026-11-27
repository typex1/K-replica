# Tech Stack

- Python 3 with a venv at `.venv`; dependencies are pinned in `requirements.txt` (keep exact `==` pins).
- Core: `strands-agents`, `strands-agents-tools`, `mcp`, `pydantic`, `boto3`, `ddgs`.
- Comparison/extras: `pydantic-ai-slim[bedrock]`, `crewai`, `fastapi`/`uvicorn`, `bedrock-agentcore`, `mangum`, `strands-agents-evals`, Jupyter.
- MCP servers run via `uvx` (see `.kiro/settings/mcp.json`); `db-mcp-server/` is a separate project with its own `pyproject.toml`/`uv.lock`.
- AWS: Bedrock (Nova Lite, region `us-east-1`), AgentCore (`agentcore/` has `deploy.sh`, `preflight.sh`, `teardown.sh`).

## Commands
```bash
source .venv/bin/activate
pip install -r requirements.txt
python 01_demos/01_basic_agent.py          # each demo is a standalone script
bash 0-install.sh                          # tool setup (uv, etc.)
```
Tests: `agentcore/tests/` (pytest). No global build step.

## Conventions
- Demo scripts start with a module docstring listing what they demonstrate; are numbered `NN_name.py`; run top to bottom without arguments.
- Create agents as `Agent(model="amazon.nova-lite-v1:0", system_prompt=..., callback_handler=None)` and print the final result. Use `@tool` for custom tools, `structured_output_model=` with Pydantic for typed output.
- Anthropic models on Bedrock need inference-profile IDs, not bare model IDs.
- Do not run `git push`; never commit secrets or AWS credentials.
- Do not edit `reference/` (upstream course/sample copies) unless asked.

## AgentCore infrastructure (`agentcore/deploy.sh`, region `eu-central-1`)
Source of truth is `agentcore/deploy.sh` (and `teardown.sh`); all resources are tagged `Project=agentcore-reisebegleiter`. The scripts are written but not yet tested against a live AWS account. Dashed items are optional or conditional.

```mermaid
flowchart LR
    User([Demo user / browser])

    subgraph FE["Frontend hosting (step 1, 9)"]
        CF[CloudFront + OAC]
        S3[(S3 bucket<br/>reisebegleiter-frontend-ACCOUNT-REGION)]
        Proxy["Proxy Lambda reisebegleiter-proxy<br/>(only MODE=proxy, /api/*)"]
    end

    subgraph AUTH["Cognito (step 4, 7)"]
        Pool[User pool reisebegleiter-users]
        Client[App client reisebegleiter-frontend]
        Users[Demo users]
    end

    subgraph AC["Bedrock AgentCore"]
        Runtime["Runtime reisebegleiter<br/>(Strands agent, CUSTOM_JWT)"]
        Memory[(Memory reisebegleiter_notes<br/>user notes, 90 days)]
        Gateway["Gateway reisebegleiter-gw<br/>(CUSTOM_JWT)"]
        Target[Target DbLambdaTarget]
        OnlineEval["Online evaluation config<br/>reisebegleiter_quality"]
    end

    subgraph BACK["DB backend (step 2, 3)"]
        Lambda[Lambda reisebegleiter-db-lambda<br/>+ role]
        Secret[Secrets Manager<br/>reisebegleiter/db-api-credentials]
        LogsL[CloudWatch logs<br/>/aws/lambda/...]
    end

    Bedrock[Bedrock model<br/>eu.anthropic.claude-sonnet-5]
    DBAPI[[Deutsche Bahn APIs<br/>open-boards, station-data, FaSta]]
    RTLogs[CloudWatch logs<br/>/aws/bedrock-agentcore/runtimes/...]
    EvalRole[Evaluation role<br/>AgentCoreEvaluationRole-reisebegleiter]

    User --> CF --> S3
    User -.->|/api/*| Proxy -.-> Runtime
    User -->|login| Pool
    Pool --- Client
    Pool --- Users
    User -->|"JWT, direct mode"| Runtime
    Runtime -->|validates JWT| Pool
    Runtime --> Bedrock
    Runtime <--> Memory
    Runtime -->|MCP + JWT| Gateway
    Gateway -->|validates JWT| Pool
    Gateway --> Target --> Lambda
    Lambda --> Secret
    Lambda --> DBAPI
    Lambda --> LogsL
    Runtime --> RTLogs
    RTLogs -.-> OnlineEval
    EvalRole -.-> OnlineEval
    OnlineEval -.->|judge model| Bedrock
```

Deploy order: frontend hosting, secret, memory, DB Lambda, Cognito, Gateway, Runtime (two `agentcore deploy` runs), Runtime memory policy, evaluation role and online evaluation (skipped if the Evaluations API is unavailable), demo users, frontend content. The CLI project is generated under `agentcore/build/` (git-ignored); do not edit it.
