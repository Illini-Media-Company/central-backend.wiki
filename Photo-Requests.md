## Relevant files:
- `/db/photo_request.py`
- `/util/slackbots/photo_request.py`
- `/views/photo_request.py`
- `/templates/photo-req/photo_req_form.html`
- `/templates/photo-req/photo_req_sheet.html`
- `util/helpers/ap_datetime.py`, `util/helpers/email_to_slackid.py`
- `constants.py` (Slack tokens & channel IDs)

---

## Functionality

The photo request system tracks the full lifecycle of a request — **submission → claim → completion** — and mirrors status in Slack and on a web dashboard.

- **`db/photo_request.py`**  
  Defines the `PhotoRequest` datastore model and CRUD operations. Stores submitter info, memo/details, destination, event data, courtesy flag, dates, Slack metadata, claimer info, Drive link, timestamps, and `status` (`submitted|claimed|completed`).

- **`util/slackbots/photo_request.py`**  
  Builds Block Kit messages, posts to the correct Slack channel, ensures a **Claim** button exists, DMs confirmations, parses Drive links from DM replies, and updates Slack posts when status changes.

- **`views/photo_request.py`**  
  Flask routes for the form, dashboard, and API endpoints to submit/claim/complete/delete/modify requests. All routes use `@login_required`.

- **`templates/photo-req/*`**  
  Render the form and dashboard table. Client-side JS handles validation, API calls, loading states, and confirmation alerts.

---

## Workflow

### 1. **Submit**
Form sends JSON → `add_photo_request()` saves the entity → submitter receives a DM copy → request is posted to Slack (with Claim button).  

### 2. **Claim**
Photographer clicks **Claim** in Slack (or uses the API).  
`claim_photo_request()` stores claimer info + timestamp → Slack messages (channel + submitter DM) update to “Claimed.”  
Claimer receives a DM with instructions to reply with a Google Drive folder link.

### 3. **Complete**
Photographer replies in the **DM thread** with a Drive link (or uses the API).  
`complete_photo_request()` stores the link + completion time → Slack messages update to “Completed.”  
Submitter is notified; DI/Illio requests omit the Drive link in that DM.

### Sequence Diagram
Note that this is a simplified diagram. Photographers can also claim and complete from the frontend, though the most common way to do so is through Slack. The sequence flow is nearly identical. This diagram also does not include the "delete" functionality.

<img width="50%" height="auto" alt="Photo Requests-2025-11-12-043805" src="https://github.com/user-attachments/assets/82c745fb-503a-4af5-8fc5-6203b93b9de6" />

