# Blanket Run

Live demo: https://blanket-run-s1n0yn.amplify.app

Blanket Run helps a volunteer group turn a pile of donated blankets and jackets into useful deliveries. Collection points list what they have, nearby shelters post what they need, and volunteers claim a pickup and deliver it. The hard part is keeping stock accurate when two volunteers try to claim the same bundle, or when a shelter changes or cancels a request mid-route. Blanket Run solves this with an atomic database write, so a bundle can only ever be claimed once.

Built for the WeMakeDevs x AWS winter hackathon (17 to 20 December 2026), problem statement "Blanket Run".

## Who it is for

| Role | What they do |
|---|---|
| **Donors** | Browse nearby collection points (or add a custom location), submit winter donations, and track status |
| **Volunteers** | View automatic donation-to-shelter matches, claim pickups safely, track `claimed → picked_up → delivered`, and view routes on a Leaflet map |
| **Shelters** | Post, edit, and cancel requests with urgency levels and live fulfillment tracking |

Quick access to the original `#bundles` and `#requests` screens is also preserved in the top navigation bar.

## Screenshots

| Home | Bundles | Shelter requests |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Bundles](docs/screenshots/bundles.png) | ![Requests](docs/screenshots/requests.png) |

## Features

- **Landing Page & Storytelling:** Hero section with live impact counters, 4-step *How It Works* flow, 4 storytelling cards, and role-specific registration cards
- **Role-Based Authentication:** Sign up and log in as Donor, Volunteer, or Shelter (`PBKDF2-SHA256` password hashing + HMAC-SHA256 JWT tokens)
- **Donor Dashboard:** City-filtered collection points, *Other Location* support, donation submission (`Blanket`, `Jacket`, `Sweater`, `Other`), and donation history
- **Shelter Dashboard:** Create/edit/cancel requests with urgency (`Low`, `Medium`, `High`), required-by date, and live `available / claimed / remaining` tracking
- **Volunteer Dashboard & Matching:** Automatic matching by item type, quantity, city, distance, and urgency, with atomic pickup claims (`HTTP 409` on duplicate claim), `picked_up` / `delivered` lifecycle, notifications, and an interactive **Leaflet + OpenStreetMap** route map
- **Expired Claim Release:** Scheduled AWS Lambda automatically releases unclaimed deliveries left in `claimed` state past the configured limit (`ClaimLimitSeconds`, default 3 hours)
- **Auto-Refresh:** Active views refresh every 5 seconds without interrupting typing or form edits

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>(phone or laptop)"]
    AMP["AWS Amplify Gen 3<br/>static site (HTML, CSS, JS)"]
    API["Amazon API Gateway<br/>HTTP API (CORS *)"]
    EB["Amazon EventBridge<br/>rate(15 minutes)"]

    LA["Lambda: auth.handler"]
    LC["Lambda: collection_points.handler"]
    LS["Lambda: shelters.handler"]
    LB["Lambda: bundles.handler"]
    LM["Lambda: matching.handler"]
    LR["Lambda: release_expired.handler"]

    TU[("DynamoDB<br/>UsersTable")]
    TC[("DynamoDB<br/>CollectionPointsTable")]
    TR[("DynamoDB<br/>RequestsTable")]
    TB[("DynamoDB<br/>BundlesTable")]

    U -- "1. loads app" --> AMP
    U -- "2. fetch JSON + JWT" --> API

    API -- "/auth/*" --> LA
    API -- "/collection-points" --> LC
    API -- "/requests" --> LS
    API -- "/bundles" --> LB
    API -- "/matches" --> LM
    EB -- "scheduled trigger" --> LR

    LA --> TU
    LC --> TC
    LS --> TR
    LS --> TB
    LB --> TB
    LM -. "read" .-> TR
    LM -. "read" .-> TB
    LR --> TB
```

1. The browser loads the static site from AWS Amplify Gen 3 over HTTPS.
2. The frontend calls the API Gateway HTTP API using `fetch`.
3. API Gateway routes each endpoint to its dedicated Python 3.14 Lambda function.
4. Each Lambda reads and writes only the DynamoDB tables granted by its scoped IAM policy.
5. Amazon EventBridge invokes `release_expired.handler` every 15 minutes to free stale claims.

The entire backend is defined as infrastructure-as-code in `backend/template.yaml` (AWS SAM / CloudFormation).

## How double claims are prevented

Two volunteers can tap **Claim** on the same bundle at the same moment. A normal "read the status, then write it" approach would let both succeed. Instead, the claim is one DynamoDB `update_item` call with a `ConditionExpression`. DynamoDB checks the condition and writes the change as a single atomic step:

```python
table.update_item(
    Key={"id": bundle_id},
    UpdateExpression="SET #s = :new, claimedBy = :name, claimedAt = :now",
    ConditionExpression="#s = :old",            # only if still "available"
    ExpressionAttributeNames={"#s": "status"},
    ExpressionAttributeValues={":new": "claimed", ":old": "available", ":name": name, ":now": now},
    ReturnValues="ALL_NEW",
)
```

If the bundle is no longer `available`, DynamoDB raises `ConditionalCheckFailedException` and the API returns **HTTP 409** with the message `"Sorry, this bundle is not available"`. The first volunteer wins, and the second sees the message and a refreshed list.

`POST /bundles/{id}/pickup` and `POST /bundles/{id}/deliver` use the same conditional-write pattern (`claimedBy = :name`), so only the volunteer who claimed a bundle can mark it picked up or delivered. Cancelling a request uses `attribute_exists(id)` and returns `404` if it is already gone, while warning volunteers whose claimed bundles were linked to that request.

## API

Base URL: the `ApiUrl` output of the deployed stack (`https://o6zymtdp5m.execute-api.ap-south-1.amazonaws.com`). All responses are JSON.

| Method and path | Purpose | Errors |
|---|---|---|
| `GET /bundles` | List bundles | none |
| `POST /bundles` | Add a bundle `{point, item, qty, ...}` | 400 invalid input |
| `POST /bundles/{id}/claim` | Claim `{name}`, optional `{requestId, shelter, volunteerId}` | 400 no name, **409** not available |
| `POST /bundles/{id}/pickup` | Mark picked up `{name}` | 400 no name, **409** not claimed or wrong volunteer |
| `POST /bundles/{id}/deliver` | Mark delivered `{name}` | 400 no name, **409** not claimed/picked_up or wrong volunteer |
| `GET /requests` | List shelter requests | none |
| `POST /requests` | Add/update a request `{shelter, item, qty, urgency?, requiredBy?, location?}` | 400 invalid input |
| `DELETE /requests/{id}` | Cancel a request (warns linked claimed bundles) | 404 already gone |
| `POST /auth/signup` | Register Donor, Volunteer, or Shelter | 400 validation, 409 duplicate email |
| `POST /auth/login` | Log in and receive JWT token | 401 invalid credentials |
| `GET /auth/me` | Fetch current user profile | 401 unauthorized |
| `POST /auth/profile` | Update user profile | 401 unauthorized |
| `GET /collection-points` | List collection points (optional `?city=`) | none |
| `POST /collection-points` | Add a collection point | 400 invalid input |
| `GET /matches` | Ranked donation-to-shelter matches (urgency, qty, city, distance) | none |

## Project structure

```text
blanket-run/
  backend/
    template.yaml          AWS SAM template (API, 6 Lambdas, 4 DynamoDB tables, EventBridge)
    samconfig.toml         deploy settings (stack blanket-run, region ap-south-1)
    src/
      common.py            shared helpers and validation
      auth.py              /auth/* signup, login, profile, JWT
      collection_points.py /collection-points handler
      shelters.py          /requests handler + claim warnings
      bundles.py           /bundles handler + atomic claim/pickup/deliver
      matching.py          /matches ranking engine
      release_expired.py   scheduled stale-claim release
  frontend/
    index.html             page shell, Leaflet, Lucide icons, scripts
    style.css              NGO community relief design system
    config.js              backend API Gateway URL
    app.js                 router, auto-refresh, legacy #bundles & #requests
    js/
      api.js               API client, session, matching, notifications
      landing.js           navbar, hero, how-it-works, storytelling, footer
      auth.js              signup, login, profile, dashboard shell
      donor.js             Donor dashboard & collection points
      shelter.js           Shelter dashboard & request management
      volunteer.js         Volunteer matching, pickups, & Leaflet map
    public/images/         local NGO photography assets
  docs/screenshots/        images used in this README
```

## Run it locally

You only need Python and a browser. The local site talks to the real backend on AWS, so no AWS account is needed to work on the screens.

```powershell
cd frontend
python -m http.server 8000
```

Open http://localhost:8000.

Open the site from `localhost` (not `file://`, which triggers CORS `"Failed to fetch"`).

## Deploy your own copy

**Requirements:** an AWS account, AWS CLI v2 (`>= 2.43` for `amplifygen3`), AWS SAM CLI, and Python.

### 1. Backend (API Gateway, Lambda, DynamoDB, EventBridge)

```powershell
cd backend
sam build
sam deploy --guided     # first time only; later just: sam deploy
```

Choose region `ap-south-1` (or your own) and accept the defaults. Copy the `ApiUrl` value from the stack outputs.

### 2. Point the frontend at your API

Edit `frontend/config.js`:

```javascript
const API = "https://YOUR-API-ID.execute-api.YOUR-REGION.amazonaws.com";
```

### 3. Frontend (AWS Amplify Gen 3)

Zip the *contents* of `frontend/` and deploy to Amplify:

```powershell
Compress-Archive -Path frontend\* -DestinationPath $HOME\Desktop\blanket-run-site.zip -Force
aws amplifygen3 deploy --app blanket-run --env production --prebuilt $HOME\Desktop\blanket-run-site.zip --region ap-south-1
```

(You can also upload the zip directly in the **AWS Amplify Console** under *Deploy with .zip*.) Pushing to GitHub does not automatically update the Amplify site because it uses manual zip deployment.

## AWS services used, and why

| Service | Why |
|---|---|
| **AWS Amplify Gen 3** | Hosts the static web app over HTTPS with instant zip deployments |
| **Amazon API Gateway (HTTP API)** | Public REST-style entry point with CORS, routing requests to Lambda |
| **AWS Lambda** | Runs 6 serverless Python 3.14 functions (auth, bundles, shelters, collection points, matching, expiry) only when called |
| **Amazon DynamoDB** | On-demand storage (`UsersTable`, `CollectionPointsTable`, `RequestsTable`, `BundlesTable`) with atomic conditional writes preventing double claims |
| **Amazon EventBridge** | Triggers `release_expired.handler` every 15 minutes to release stale claims |
| **AWS SAM / CloudFormation** | Defines the entire backend as code for repeatable deployments |
| **AWS IAM** | Scopes each Lambda function to only the DynamoDB tables it needs |

Everything is serverless and pay-per-use, costing virtually nothing while idle.

## Known limitations

- `auth.py` uses a default fallback `AUTH_SECRET` if the environment variable is not configured; set a strong secret for real production deployments.
- `GET` endpoints use full DynamoDB `scan` calls (appropriate at hackathon/community scale, not designed for very large datasets).
- `shelters.py` currently adds `requestWarning` to `claimed` bundles (not `picked_up`).
- Bundles cannot be deleted from the UI.
- Leaflet map markers appear only for bundles/requests with saved GPS `lat`/`lng` coordinates (other records fall back to Google Maps address links).

## AI tools used

Parts of this project were built, tested, and documented with assistance from AI coding tools (disclosed per hackathon rules):

- **Claude** (Anthropic)
- **ChatGPT** (OpenAI)
- **Antigravity** (Google DeepMind) — deployment, end-to-end verification, and documentation

The team reviewed, tested, and deployed all code.

## Credits and licences

| Component | Licence |
|---|---|
| Python `boto3` and `botocore` (provided by AWS Lambda runtime) | Apache 2.0 |
| AWS SAM CLI | Apache 2.0 |
| [Leaflet](https://leafletjs.com/) & [OpenStreetMap](https://www.openstreetmap.org/) tiles | BSD-2-Clause / ODbL |
| [Lucide Icons](https://lucide.dev/) | ISC |
| Google Fonts (`Source Sans 3`, `Source Serif 4`) | OFL 1.1 |
| Google Maps search/directions links (plain URLs, no API key) | n/a |

## Team

Built by Bhavya and Rajyavardhan.
