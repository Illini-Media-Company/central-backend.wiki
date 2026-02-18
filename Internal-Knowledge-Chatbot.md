## Relevant files:
- `/util/slackbots/knowledge_slackbot.py`
- `/util/ask_oauth.py`
- `/util/discovery_engine.py`
- `/db/user.py`
- `/main.py`
- `/util/slackbots/_slackbot.py`
- `/constants.py` (OAuth, Discovery Engine, and Slack config)

---

## Functionality

The internal knowledge chatbot answers Illini Media questions through Slack (`/ask`) using Google Discovery Engine and accessing a Google Datastore connecting to company Google Drive files, with user-level auth and query limits.

- **`util/slackbots/knowledge_slackbot.py`**  
  Registers `/ask`, validates input, resolves the Slack user's email, enforces per-user rate limits, handles simple easter-egg prompts, and sends formatted answers/sources back to Slack.

- **`util/ask_oauth.py`**  
  Manages Google OAuth access tokens for `/ask`. Returns a cached token when still valid, otherwise refreshes it with the stored refresh token and persists the update.

- **`util/discovery_engine.py`**  
  Wraps Discovery Engine API calls (`answer` + `search`) and parses answer text, citation references, and fallback search results into a Slack-friendly source list.

- **`db/user.py`**  
  Stores chatbot-related user state (`ask_oauth_access_token`, `ask_oauth_refresh_token`, `ask_oauth_expiry`, `query_history`) and provides helpers like `set_user_ask_oauth_tokens()` and `check_and_log_query()`.

- **`main.py`**  
  Handles `/login` and `/login/callback` for Google OAuth, stores tokens after successful auth, imports `knowledge_slackbot` so `/ask` is registered, and starts Slack event handling.

- **`util/slackbots/_slackbot.py`**  
  Defines the shared Slack Bolt `app` object and mounts `/slack/events` (or Socket Mode), which the chatbot command handler runs on.

---

## Workflow

### 1. **Authenticate**
User runs `/ask` and, if no valid token exists, receives a login link (`/login`).  
Google OAuth callback stores access/refresh tokens + expiry in the user record so future `/ask` calls can run without re-auth each time.

### 2. **Ask**
User sends `/ask <question>` in Slack.  
Handler validates question text, resolves Slack email, ensures a user record exists, and enforces a limit of **10 queries per 24 hours**.

### 3. **Answer**
Bot fetches/refreshes access token, calls Discovery Engine `answer`, and extracts answer text + citations.  
If the answer is skipped/weak, it falls back to Discovery Engine `search` for source links, then posts a formatted in-channel response with sources (or an ephemeral error/no-answer message).