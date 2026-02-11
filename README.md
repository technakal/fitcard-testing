# Fitcard API Testing

Postman collections and environments for testing the [Fitcard](https://github.com/technakal/fitcard) API.

## Setup

1. **Import into Postman**
   - Open Postman → Import → Upload Files
   - Select:
     - `Fitcard API.postman_collection.json`
     - `Fitcard API - Local.postman_environment.json`
     - `Fitcard API - Production.postman_environment.json`

2. **Select environment**
   - Choose "Fitcard API - Local" from the environment dropdown
   - Update `base_url` if your API runs on a different port

3. **Get authenticated**
   - Run **Authentication > Signup** or **Login** (auto-saves JWT to environment)
   - Run **API Keys > Create API Key** (auto-saves key to environment)

## Collection Structure

### Authentication
- **Signup** - Create account (auto-verifies in dev)
- **Login** - Get JWT token
- **Get Current User** - Verify auth

### API Keys
- **Create API Key** - Generate key (returns raw key once)
- **List API Keys** - List active keys
- **Revoke API Key** - Revoke a key

### Workouts
- **List Workouts** - List all workout configs
- **Get Workout by ID** - Get single workout (set `workout_id` from List response)
- **Create Workout (JWT)** - Create with Bearer token
- **Create Workout (API Key)** - Create with X-API-Key header
- **Create Workout with Combo** - Example with combo move

### Automerge Sync
- **Get Sync Message** - Returns valid sync message for testing
- **Sync Domain Document (Workouts/Decks/History)** - Sync CRDT documents
- **Poll Sync Status** - Check sync completion (no message)
- **Legacy Sync** - Single-document sync

## Environment Variables

| Variable | Description |
|----------|-------------|
| `base_url` | API base URL |
| `jwt_token` | JWT Bearer token (auto-set by Login/Signup) |
| `api_key` | API key (auto-set by Create API Key) |
| `api_key_id` | Key UUID |
| `user_email` | Test user email |
| `workout_id` | For Get Workout by ID (copy from List) |
| `sync_message` | For full sync testing (copy from Get Sync Message) |
| `sync_doc_type` | Doc type for Get Sync Message (workouts, decks, history, account) |

## Workflow

1. Signup/Login → JWT auto-saved
2. Create API Key → key auto-saved (save the raw key somewhere—it's only shown once)
3. List Workouts → copy an `id` to `workout_id` for Get Workout by ID
4. Get Sync Message → copy `syncMessage` to `sync_message` for full sync testing
