# LangChain Chatbot with AWS Bedrock & Streamlit

A conversational chatbot built with LangChain, AWS Bedrock (Anthropic Claude), and a Streamlit frontend. The bot maintains conversation history using `ConversationSummaryBufferMemory`, summarising older messages to stay within token limits.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.10+ | [python.org](https://www.python.org/downloads/) |
| AWS Account | With Bedrock access enabled |
| AWS CLI | [Install guide](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) |
| AWS Bedrock model access | Claude 3.5 Sonnet must be enabled in `ap-southeast-2` |

---

## AWS Setup

### 1. Configure AWS credentials

Run the AWS CLI configuration wizard and enter your Access Key ID, Secret Access Key, and default region:

```bash
aws configure
```

This creates a `default` profile at `~/.aws/credentials`. The backend uses `credentials_profile_name='default'`, so ensure the credentials stored there have the following IAM permissions:

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:InvokeModelWithResponseStream"
  ],
  "Resource": "*"
}
```

### 2. Enable model access in AWS Bedrock

1. Sign in to the [AWS Console](https://console.aws.amazon.com/)
2. Navigate to **Amazon Bedrock** → **Model access** (in the left sidebar)
3. Select region **ap-southeast-2 (Sydney)**
4. Request access to **Anthropic Claude 3.5 Sonnet**
5. Wait for the status to change to **Access granted**

---

## Python Environment Setup

### 1. Clone / open the project

```bash
cd C:\Projects\LangChain
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows (PowerShell):**
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

You should see `(venv)` prepended to your terminal prompt once activated.

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

This installs:

| Package | Purpose |
|---|---|
| `streamlit` | Web UI framework |
| `langchain` | Core LangChain library (chains, memory) |
| `langchain-aws` | AWS Bedrock integration (`ChatBedrockConverse`) |
| `boto3` | AWS SDK used under the hood by `langchain-aws` |

### 5. (Optional) Pin exact versions after install

To lock the current installed versions for reproducibility:

```bash
pip freeze > requirements.txt
```

---

## Project Structure

```
LangChain/
├── chatbot_backend.py    # LangChain model + memory + conversation chain logic
├── chatbot_frontend.py   # Streamlit UI
├── requirements.txt      # Python dependencies
└── README.md
```

### `chatbot_backend.py`

| Function | Description |
|---|---|
| `demo_chatbot()` | Creates a `ChatBedrockConverse` client connected to Claude 3.5 Sonnet via an APAC inference profile |
| `demo_memory()` | Returns a `ConversationSummaryBufferMemory` instance (max 2 000 tokens) |
| `demo_conversation(input_text, memory)` | Runs the `ConversationChain` and returns the model's reply |

### `chatbot_frontend.py`

Streamlit app that:
- Initialises LangChain memory in `st.session_state`
- Renders the full chat history on every re-run
- Accepts user input, calls `demo_conversation`, and appends both turns to history

---

## Running the App

With the virtual environment **active**, run:

```bash
streamlit run chatbot_frontend.py
```

Streamlit will print a local URL (default `http://localhost:8501`). Open it in your browser.

To stop the app, press `Ctrl+C` in the terminal.

---

## Configuration

All model settings live in `chatbot_backend.py` inside `demo_chatbot()`:

| Parameter | Current value | Description |
|---|---|---|
| `credentials_profile_name` | `'default'` | AWS credentials profile to use |
| `model_id` | APAC Claude 3.5 Sonnet inference profile ARN | Target model |
| `temperature` | `0.1` | Lower = more deterministic responses |
| `max_tokens` | `1000` | Maximum tokens in a single response |
| `max_token_limit` (memory) | `2000` | Tokens kept in rolling summary memory |

To change the AWS profile, update `credentials_profile_name` to match a profile in `~/.aws/credentials`.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `botocore.exceptions.NoCredentialsError` | Run `aws configure` or check `~/.aws/credentials` |
| `AccessDeniedException` from Bedrock | Verify the IAM policy and that model access is granted in the correct region |
| `ModuleNotFoundError` | Ensure the virtual environment is activated and `pip install -r requirements.txt` completed without errors |
| Streamlit page blank / no response | Check the terminal running `streamlit run` for Python tracebacks |
