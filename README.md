# Agentic AWS Resource Management

**Inspect AWS resources and investigate Lambda errors through a chat interface backed by live AWS APIs.**

I built a Streamlit application that turns a natural-language request into an AWS operation. Claude selects a tool and supplies its arguments, a Python backend executes the call through boto3, and the application returns a plain-English summary of the AWS response.

**Python · FastAPI · Streamlit · Claude Haiku · boto3 · AWS Cloud Control API · CloudWatch Logs**

## What it can do

| Example request | What the application does |
| --- | --- |
| “Show me my S3 buckets.” | Uses AWS Cloud Control to list resources and returns a preview. |
| “Show me the configuration for this bucket.” | Looks up the resource by identifier and summarises its properties. |
| “Check for errors in my Lambda function over the last two hours.” | Filters the function’s CloudWatch logs for `ERROR` entries and displays the returned records alongside a summary. |
| “Create an S3 bucket.” | Prompts for missing details and submits the creation request once the required inputs are supplied. AWS returns a request token that can be used to check the outcome. |

## How it works

- **Conversation** — [Streamlit](frontend/chat.py) keeps the chat history and passes it to a [FastAPI endpoint](backend/api/main.py) so the model can use context from earlier turns.
- **Tool selection** — Claude selects an operation from [structured tool definitions](backend/tools/tools.json) and supplies the arguments for the backend.
- **Execution and reporting** — The [Python agent](backend/core/aws_agent.py) calls AWS through boto3. A second model call summarises the result for the user.

## Run locally

Set `ANTHROPIC_API_KEY`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_DEFAULT_REGION` in your shell or a local `.env` file. Use a sandbox AWS account and start with read-only permissions for resource lookups and log queries.

From the repository root, install the dependencies and start the API.

```bash
python -m pip install -r requirements.txt
python -m uvicorn backend.api.main:app --port 8000
```

In a second terminal, start the chat interface.

```bash
python -m streamlit run frontend/chat.py --server.port 8501
```

Open [localhost:8501](http://localhost:8501) to try the app.
