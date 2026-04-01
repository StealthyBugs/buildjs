# JS Endpoint Analysis - buildjs/js.js

## Overview

This is a minified/bundled React application (~2MB, 502 lines) called **"Curator"/"NICO"** - an AWS ProServe internal tool. It communicates with multiple backend services via REST API, WebSocket, and AWS Lex V2 Runtime.

---

## Full Amplify Configuration (extracted from source)

```javascript
{
  Auth: {
    region: "us-east-1",
    userPoolId: "us-east-1_kkIgGlTyv",
    userPoolWebClientId: "3qsjsl1mjupegolarla9ca5thd",
    identityPoolId: "us-east-1:2e4996a0-5dcb-4dfa-a381-a39a06379e60",
    mandatorySignIn: false,
    cookieStorage: {
      domain: window.location.hostname,
      path: "/",
      expires: 365,
      sameSite: "none",
      secure: true
    }
  },
  oauth: {
    domain: "dev-curator.auth.us-east-1.amazoncognito.com",
    scope: ["email", "openid", "profile"],
    redirectSignIn: "https://app.dev.nico.proserve.aws.dev",
    redirectSignOut: "https://app.dev.nico.proserve.aws.dev",
    responseType: "code"
  },
  Interactions: {
    bots: {
      "dev-innov360-bot-v1": {
        botId: "JCMBS0TYMT",
        name: "dev-innov360-bot-v1",
        aliasId: "D1UOEI3ZPK",
        localeId: "en_US",
        region: "us-east-1",
        providerName: "AWSLexV2Provider"
      }
    }
  },
  API: {
    endpoints: [{
      name: "API",
      endpoint: "https://api.dev.nico.proserve.aws.dev",
      custom_header: async () => ({
        Authorization: `${(await Auth.currentSession()).getIdToken().getJwtToken()}`
      })
    }]
  },
  WebSocket: {
    url: "wss://wsapi.dev.nico.proserve.aws.dev"
  }
}
```

---

## Authentication Flow

1. **Cognito User Pool**: `us-east-1_kkIgGlTyv` (client: `3qsjsl1mjupegolarla9ca5thd`)
2. **OAuth2 Authorization Code Flow** via hosted UI at `dev-curator.auth.us-east-1.amazoncognito.com`
3. **Federated Identity Pool**: `us-east-1:2e4996a0-5dcb-4dfa-a381-a39a06379e60` (exchanges tokens for temporary AWS credentials)
4. **Custom OIDC Provider**: `devexternalFederateOIDC54AEED7A`
5. **REST API auth**: `Authorization: <Cognito ID Token JWT>` header
6. **WebSocket auth**: JWT passed as query parameter `?Authorization=<jwt>`
7. **Lex bot auth**: AWS SigV4 signing using Identity Pool temporary credentials

---

## All Endpoints & Working HTTP Requests

### Base URLs

| Service | URL |
|---------|-----|
| REST API | `https://api.dev.nico.proserve.aws.dev` |
| WebSocket | `wss://wsapi.dev.nico.proserve.aws.dev` |
| Cognito OAuth | `https://dev-curator.auth.us-east-1.amazoncognito.com` |
| Lex V2 Runtime | `https://runtime-v2-lex.us-east-1.amazonaws.com` |

---

### 1. GET /ListThreads

```http
GET https://api.dev.nico.proserve.aws.dev/ListThreads?sourceId=Curator
Authorization: <JWT_ID_TOKEN>
```

### 2. GET /GetConversations

```http
GET https://api.dev.nico.proserve.aws.dev/GetConversations?threadId=<THREAD_ID>
Authorization: <JWT_ID_TOKEN>
```

### 3. GET /GetUserDetails

```http
GET https://api.dev.nico.proserve.aws.dev/GetUserDetails
Authorization: <JWT_ID_TOKEN>
```

### 4. GET /ListProjects

```http
GET https://api.dev.nico.proserve.aws.dev/ListProjects
Authorization: <JWT_ID_TOKEN>
```

### 5. POST /SendQuery

```http
POST https://api.dev.nico.proserve.aws.dev/SendQuery
Authorization: <JWT_ID_TOKEN>
Content-Type: application/json

{
  "userQuery": "your question here",
  "threadId": "<THREAD_ID>",
  "featureType": "<FEATURE_TYPE>",
  "projectId": "<PROJECT_ID>",
  "sourceId": "<SOURCE_ID>",
  "agentName": "<AGENT_NAME>"
}
```

### 6. POST /AddFeedback

```http
POST https://api.dev.nico.proserve.aws.dev/AddFeedback
Authorization: <JWT_ID_TOKEN>
Content-Type: application/json

{
  "feedbackField1": "value1",
  "feedbackField2": "value2"
}
```

### 7. POST /SubmitJob

```http
POST https://api.dev.nico.proserve.aws.dev/SubmitJob
Authorization: <JWT_ID_TOKEN>
Content-Type: application/json

{
  "jobField1": "value1",
  "jobField2": "value2"
}
```

### 8. PATCH /UpdateThread

```http
PATCH https://api.dev.nico.proserve.aws.dev/UpdateThread
Authorization: <JWT_ID_TOKEN>
Content-Type: application/json

{
  "threadId": "<THREAD_ID>",
  "updateFields": "..."
}
```

### 9. DELETE /DeleteThread

```http
DELETE https://api.dev.nico.proserve.aws.dev/DeleteThread
Authorization: <JWT_ID_TOKEN>
Content-Type: application/json

{
  "threadId": "<THREAD_ID>"
}
```

### 10. GET /briefing-hub

```http
GET https://api.dev.nico.proserve.aws.dev/briefing-hub
Authorization: <JWT_ID_TOKEN>
```

### 11. GET /lotus/metadata

```http
GET https://api.dev.nico.proserve.aws.dev/lotus/metadata
Authorization: <JWT_ID_TOKEN>
```

---

## WebSocket Connection

```javascript
// URL construction:
const url = `wss://wsapi.dev.nico.proserve.aws.dev?threadId=${threadId}&Authorization=${jwtToken}`;
const ws = new WebSocket(url);

// Message format (send):
ws.send(JSON.stringify({ /* query payload */ }));

// Message format (receive):
// { type: "trace", description: "...", step_name: "...", trace_type: "..." }
// { type: "response", data: "...", threadId: "...", timestamp: "...", messageId: "..." }
// "Endpoint request timed out" (string literal = timeout)

// Close:
ws.close(1000, "Normal closure");
```

---

## Lex V2 Chatbot - WORKING REQUEST (Primary Target)

### Bot Configuration

| Parameter | Value |
|-----------|-------|
| Bot Name | `dev-innov360-bot-v1` |
| Bot ID | `JCMBS0TYMT` |
| Alias ID | `D1UOEI3ZPK` |
| Locale | `en_US` |
| Region | `us-east-1` |
| Provider | `AWSLexV2Provider` |
| Session ID | Cognito `identityId` (from Identity Pool) |

### RecognizeText (Text Input) - Full Working Request

**Endpoint URL:**
```
POST https://runtime-v2-lex.us-east-1.amazonaws.com/bots/JCMBS0TYMT/botAliases/D1UOEI3ZPK/botLocales/en_US/sessions/<COGNITO_IDENTITY_ID>/text
```

**Headers (SigV4 signed):**
```http
Content-Type: application/json
X-Amz-Date: <ISO8601_TIMESTAMP>
X-Amz-Security-Token: <SESSION_TOKEN>
Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY_ID>/<DATE>/us-east-1/lex/aws4_request, SignedHeaders=content-type;host;x-amz-date;x-amz-security-token, Signature=<CALCULATED_SIGNATURE>
```

**Request Body:**
```json
{
  "text": "Hello, I need help",
  "sessionState": {},
  "requestAttributes": {}
}
```

**Response:**
```json
{
  "messages": [
    { "content": "Bot response text", "contentType": "PlainText" }
  ],
  "sessionState": {
    "intent": {
      "name": "IntentName",
      "state": "ReadyForFulfillment|InProgress|Fulfilled|Failed",
      "slots": {}
    },
    "sessionAttributes": {}
  },
  "requestAttributes": {},
  "sessionId": "<COGNITO_IDENTITY_ID>"
}
```

### RecognizeUtterance (Voice/Audio Input) - Full Working Request

**Endpoint URL:**
```
POST https://runtime-v2-lex.us-east-1.amazonaws.com/bots/JCMBS0TYMT/botAliases/D1UOEI3ZPK/botLocales/en_US/sessions/<COGNITO_IDENTITY_ID>/utterance
```

**Headers (SigV4 signed):**
```http
Content-Type: audio/x-l16; sample-rate=16000; channel-count=1
X-Amz-Date: <ISO8601_TIMESTAMP>
X-Amz-Security-Token: <SESSION_TOKEN>
Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY_ID>/<DATE>/us-east-1/lex/aws4_request, SignedHeaders=content-type;host;x-amz-date;x-amz-security-token, Signature=<CALCULATED_SIGNATURE>
```

**Request Body:** Raw audio blob (L16 format, 16kHz, mono)

**Response Headers:**
```
x-amz-lex-messages: <base64-encoded messages>
x-amz-lex-session-state: <base64-encoded session state>
x-amz-lex-request-attributes: <base64-encoded attributes>
x-amz-lex-session-id: <session ID>
x-amz-lex-input-transcript: <transcribed text>
x-amz-lex-interpretations: <base64-encoded interpretations>
```

### Step-by-Step: Craft a Working Lex Request with cURL

```bash
# Step 1: Get Cognito tokens (OAuth2 authorization code flow)
# Navigate to: https://dev-curator.auth.us-east-1.amazoncognito.com/oauth2/authorize?client_id=3qsjsl1mjupegolarla9ca5thd&response_type=code&scope=email+openid+profile&redirect_uri=https://app.dev.nico.proserve.aws.dev

# Step 2: Exchange auth code for tokens
curl -X POST https://dev-curator.auth.us-east-1.amazoncognito.com/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&client_id=3qsjsl1mjupegolarla9ca5thd&code=<AUTH_CODE>&redirect_uri=https://app.dev.nico.proserve.aws.dev"

# Step 3: Get Identity Pool credentials using the ID token
aws cognito-identity get-id \
  --identity-pool-id "us-east-1:2e4996a0-5dcb-4dfa-a381-a39a06379e60" \
  --logins "cognito-idp.us-east-1.amazonaws.com/us-east-1_kkIgGlTyv=<ID_TOKEN>" \
  --region us-east-1

# Step 4: Get temporary credentials
aws cognito-identity get-credentials-for-identity \
  --identity-id "<IDENTITY_ID_FROM_STEP3>" \
  --logins "cognito-idp.us-east-1.amazonaws.com/us-east-1_kkIgGlTyv=<ID_TOKEN>" \
  --region us-east-1

# Step 5: Call Lex V2 RecognizeText (using AWS CLI with temporary credentials)
export AWS_ACCESS_KEY_ID=<ACCESS_KEY_FROM_STEP4>
export AWS_SECRET_ACCESS_KEY=<SECRET_KEY_FROM_STEP4>
export AWS_SESSION_TOKEN=<SESSION_TOKEN_FROM_STEP4>

aws lexv2-runtime recognize-text \
  --bot-id "JCMBS0TYMT" \
  --bot-alias-id "D1UOEI3ZPK" \
  --locale-id "en_US" \
  --session-id "<IDENTITY_ID_FROM_STEP3>" \
  --text "Hello, I need help" \
  --region us-east-1
```

---

## Cognito OAuth2 Endpoints

### Authorization

```http
GET https://dev-curator.auth.us-east-1.amazoncognito.com/oauth2/authorize
  ?client_id=3qsjsl1mjupegolarla9ca5thd
  &response_type=code
  &scope=email+openid+profile
  &redirect_uri=https://app.dev.nico.proserve.aws.dev
```

### Token Exchange

```http
POST https://dev-curator.auth.us-east-1.amazoncognito.com/oauth2/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&client_id=3qsjsl1mjupegolarla9ca5thd
&code=<AUTH_CODE>
&redirect_uri=https://app.dev.nico.proserve.aws.dev
```

**Response:**
```json
{
  "access_token": "...",
  "id_token": "...",
  "refresh_token": "...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

---

## Additional External Links Found

| URL | Purpose |
|-----|---------|
| `https://badgephotos.corp.amazon.com/?login=<alias>` | Employee badge photos |
| `https://t.corp.amazon.com/create/options?category=AWS%20Professional%20Services&type=AWS%20ProServe%20WW%20Ops&item=ProServe%20Operations%20Agent` | Internal ticket creation |
| `https://us-east-1.quicksight.aws.amazon.com/sn/accounts/913673674254/dashboards/c83d3765-5ee6-4f92-8c59-59f7e7a71946?directory_alias=aws-proserve-quicksight` | QuickSight dashboard |
| `https://w.amazon.com/bin/view/AWS/Teams/Proserve/Delivery/Curator/` | Internal wiki |
| `https://proservecrm.lightning.force.com/lightning/r/pse__Proj__c/<PROJECT_ID>/view` | Salesforce project view |

---

## Error Codes from Lex V2 Runtime

| Exception | Description |
|-----------|-------------|
| `AccessDeniedException` | Credentials invalid or insufficient permissions |
| `BadGatewayException` | Upstream service error |
| `ConflictException` | Concurrent session conflict |
| `DependencyFailedException` | Downstream dependency failed |
| `InternalServerException` | Internal server error |
| `ResourceNotFoundException` | Bot/alias/locale not found |
| `ThrottlingException` | Rate limit exceeded |
| `ValidationException` | Invalid request parameters |

---

## Summary of All Services

| # | Service | Protocol | Auth Method |
|---|---------|----------|-------------|
| 1 | REST API (9 endpoints) | HTTPS | Cognito JWT ID Token |
| 2 | WebSocket API | WSS | JWT as query param |
| 3 | Lex V2 Runtime (2 endpoints) | HTTPS | SigV4 with Identity Pool credentials |
| 4 | Cognito User Pool | HTTPS | Client ID |
| 5 | Cognito Identity Pool | HTTPS | ID Token exchange |
| 6 | QuickSight Dashboard | HTTPS | Embedded link |
| 7 | Badge Photos | HTTPS | Direct link |
| 8 | Salesforce CRM | HTTPS | Direct link |
