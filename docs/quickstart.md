# Quickstart

## 1. Register

Open [www.relayrouter.app](https://www.relayrouter.app) and choose the registration option.

### Sign in with another account

On the registration page, select Sign in at the bottom. On the login page, choose the GitHub, Google, or Linux DO icon to use that account.

## 2. Create an API key

After signing in:

1. Open the RelayRouter console.
2. Create an API key.
3. Copy the key to a secure location.
4. Never publish the key.

## 3. Select a model

Open the current model list in the RelayRouter console and copy an available model name. Model availability can change, so use the value currently shown in your account.

## 4. Choose the connection URL

Different clients may require different `BASE_URL` formats. Try these addresses in order:

1. `https://api.relayrouter.app`
2. `https://api.relayrouter.app/v1`
3. `https://api.relayrouter.app/v1/chat/completions`

The SDK examples in this repository use `https://api.relayrouter.app/v1` by default. If a client asks for a complete chat-completions endpoint instead of a base URL, use the third address.

## 5. Configure the environment

Copy the example configuration:

```powershell
Copy-Item .env.example .env
```

Then edit `.env`:

```dotenv
RELAYROUTER_API_KEY=your_api_key_here
RELAYROUTER_BASE_URL=https://api.relayrouter.app/v1
RELAYROUTER_MODEL=your_model_name
```

## 6. Run an example

Python:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python examples\python\chat.py
```

JavaScript:

```powershell
node examples\javascript\chat.mjs
```

PowerShell:

```powershell
pwsh examples\powershell\request.ps1
```

## 7. Check the result

A successful request returns a model response. If it fails, check the model name, account balance, API key, selected connection URL, network connection, and rate limits.
