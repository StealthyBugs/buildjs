# JS2 Endpoint Analysis - buildjs/js2.txt

## Overview

This is the **AWS Lex Web UI** chatbot widget (~5.8MB, 1 line, heavily minified). It is a Vue.js/Vuex application bundling the AWS SDK v2/v3, Amazon Connect Participant SDK, Amazon Polly, and CSM telemetry. It is **completely different from js.js** (the Curator/NICO app).

**Key difference:** All service identifiers (bot IDs, Cognito pool IDs, endpoints) are **empty strings by default** and must be injected externally at runtime.

---

## Bot ID `9U3TYJJEY3` - Where It Lives

**`9U3TYJJEY3` is NOT in js2.txt.** The bot ID is injected at runtime from one of these sources (last wins):

| Priority | Source | Mechanism |
|----------|--------|-----------|
| 1 (lowest) | Hardcoded defaults | Empty strings in the bundle |
| 2 | URL query param | `?lexWebUiConfig={"lex":{"v2BotId":"9U3TYJJEY3",...}}` |
| 3 | Constructor arg | The hosting HTML page passes config when instantiating the widget |
| 4 (highest) | Parent iframe postMessage | Parent responds to `initIframeConfig` event with config data |

### To find the actual config, look for:
- The **HTML page** that loads js2.txt (will contain a `<script>` block with `var config = {...}`)
- A **CloudFormation template** (standard lex-web-ui deployment writes config to S3)
- A **config JSON file** served alongside this JS

---

## Default Configuration Object

```javascript
{
  region: "us-east-1",
  cognito: {
    poolId: "",                    // Cognito Identity Pool ID
    appUserPoolName: "",           // Cognito User Pool ID
    appUserPoolClientId: ""        // User Pool Client ID
    // All can also come from localStorage
  },
  lex: {
    v2BotId: "",                   // YOUR BOT ID GOES HERE (e.g. "9U3TYJJEY3")
    v2BotAliasId: "",              // YOUR ALIAS ID GOES HERE
    v2BotLocaleId: "",             // e.g. "en_US"
    botName: "WebUiOrderFlowers",  // V1 fallback bot
    botAlias: "$LATEST",           // V1 alias
    initialText: "You can ask me for help ordering flowers...",
    allowStreamingResponses: false,
    streamingWebSocketEndpoint: "",
    streamingDynamoDbTable: ""
  },
  connect: {
    contactFlowId: "",
    instanceId: "",
    apiGatewayEndpoint: "",        // SigV4-signed API Gateway for live chat
    talkDeskWebsocketEndpoint: "", // Alternative live chat via TalkDesk
    promptForNameMessage: "Before starting a live chat, please tell me your name?",
    waitingForAgentMessage: "Thanks for waiting. An agent will be with you when available."
  },
  polly: {
    voiceId: "Joanna"
  },
  ui: {
    pageTitle: "Order Flowers Bot",
    toolbarColor: "red",
    toolbarTitle: "Order Flowers",
    enableLogin: false,
    enableLiveChat: false,
    enableUpload: false,
    AllowSuperDangerousHTMLInMessage: true,  // XSS risk!
    saveHistory: false
  }
}
```

---

## Config Loading Pipeline

```
1. Hardcoded defaults (empty strings)
       |
       v
2. URL query param: ?lexWebUiConfig={JSON}
       |  (deep merge via mi() function)
       v
3. Constructor argument from hosting page
       |  (deep merge)
       v
4. Parent iframe postMessage (initIframeConfig event)
       |  (deep merge - highest priority)
       v
5. mergeConfig Vuex mutation stores final config
       |
       v
6. initLexClient reads config.lex.v2BotId, v2BotAliasId, v2BotLocaleId
       |
       v
7. LexClient (class du) checks: isV2Bot = (botV2Id.length > 0)
   - If V2: uses RecognizeText / RecognizeUtterance
   - If V1: falls back to PostText / PostContent with botName "WebUiOrderFlowers"
```

---

## All Backend Services

### 1. Amazon Lex V2 Runtime (primary chatbot)

**Endpoint:** `https://runtime-v2-lex.{region}.amazonaws.com`

| Operation | Path | Method |
|-----------|------|--------|
| RecognizeText | `/bots/{botId}/botAliases/{botAliasId}/botLocales/{localeId}/sessions/{sessionId}/text` | POST |
| RecognizeUtterance | `/bots/{botId}/botAliases/{botAliasId}/botLocales/{localeId}/sessions/{sessionId}/utterance` | POST |
| GetSession | `/bots/{botId}/botAliases/{botAliasId}/botLocales/{localeId}/sessions/{sessionId}` | GET |
| PutSession | `/bots/{botId}/botAliases/{botAliasId}/botLocales/{localeId}/sessions/{sessionId}` | POST |
| DeleteSession | `/bots/{botId}/botAliases/{botAliasId}/botLocales/{localeId}/sessions/{sessionId}` | DELETE |

### Working Lex V2 Request (with your bot ID)

```bash
# Step 1: Get Cognito Identity credentials
aws cognito-identity get-id \
  --identity-pool-id "<POOL_ID_FROM_CONFIG>" \
  --region us-east-1

aws cognito-identity get-credentials-for-identity \
  --identity-id "<IDENTITY_ID>" \
  --region us-east-1

# Step 2: Call Lex V2
export AWS_ACCESS_KEY_ID=<from_step1>
export AWS_SECRET_ACCESS_KEY=<from_step1>
export AWS_SESSION_TOKEN=<from_step1>

aws lexv2-runtime recognize-text \
  --bot-id "9U3TYJJEY3" \
  --bot-alias-id "<ALIAS_ID_FROM_CONFIG>" \
  --locale-id "en_US" \
  --session-id "<IDENTITY_ID>" \
  --text "Hello" \
  --region us-east-1
```

### 2. Amazon Lex V1 Runtime (fallback)

**Endpoint:** `https://runtime.lex.{region}.amazonaws.com`

| Operation | Path | Method |
|-----------|------|--------|
| PostText | `/bot/{botName}/alias/{botAlias}/user/{userId}/text` | POST |
| PostContent | `/bot/{botName}/alias/{botAlias}/user/{userId}/content` | POST |
| GetSession | `/bot/{botName}/alias/{botAlias}/user/{userId}/session/` | GET |
| PutSession | `/bot/{botName}/alias/{botAlias}/user/{userId}/session` | POST |
| DeleteSession | `/bot/{botName}/alias/{botAlias}/user/{userId}/session` | DELETE |

Default V1: `botName: "WebUiOrderFlowers"`, `botAlias: "$LATEST"`

### 3. Amazon Cognito (Authentication)

- **Cognito Identity:** `https://cognito-identity.{region}.amazonaws.com`
- **Cognito IDP:** `https://cognito-idp.{region}.amazonaws.com`
- **Credential modes:** `"cognito"` (default) or `"parentWindow"` (iframe)
- **ID Token fallback:** `localStorage.getItem("{clientId}idtokenjwt")`

### 4. Amazon Polly (Text-to-Speech)

**Endpoint:** `https://polly.{region}.amazonaws.com`

| Operation | Path | Method |
|-----------|------|--------|
| SynthesizeSpeech | `/v1/speech` | POST |
| DescribeVoices | `/v1/voices` | GET |

Default voice: `Joanna`, output format: `ogg_vorbis`

### 5. Amazon Connect Participant (Live Chat)

**Endpoint:** `https://participant.connect.{region}.amazonaws.com`

| Operation | Path | Method |
|-----------|------|--------|
| CreateParticipantConnection | `/participant/connection` | POST |
| SendMessage | `/participant/message` | POST |
| SendEvent | `/participant/event` | POST |
| GetTranscript | `/participant/transcript` | POST |
| DisconnectParticipant | `/participant/disconnect` | POST |
| StartAttachmentUpload | `/participant/start-attachment-upload` | POST |
| CompleteAttachmentUpload | `/participant/complete-attachment-upload` | POST |
| GetAttachment | `/participant/attachment` | POST |
| DescribeView | `/participant/views/{ViewToken}` | GET |

### 6. API Gateway (Live Chat Initiation)

**Endpoint:** `config.connect.apiGatewayEndpoint` (empty by default)

```http
POST <apiGatewayEndpoint>
Content-Type: application/json
# SigV4 signed with execute-api service

{
  "ContactFlowId": "<contactFlowId>",
  "InstanceId": "<instanceId>",
  "ParticipantDetails": {
    "DisplayName": "<user_name>"
  }
}
```

### 7. TalkDesk WebSocket (Alternative Live Chat)

**Endpoint:** `config.connect.talkDeskWebsocketEndpoint` (empty by default)

```javascript
new WebSocket(`${endpoint}?conversationId=${conversationId}`)
// Send: { action: "onMessage", message: "text", conversationId: "id" }
```

### 8. CSM Telemetry

**Endpoint:** `https://ieluqbvv.telemetry.connect.{region}.amazonaws.com/prod`
- Namespace: `chat-widget`
- Sends metrics/workflow events via SharedWorker + XHR

### 9. Streaming WebSocket

**Endpoint:** `config.lex.streamingWebSocketEndpoint` (empty by default)
- SigV4-signed URL with `?sessionId=<userId>`
- Ping keepalive every ~2 hours

---

## Security Notes

1. **`AllowSuperDangerousHTMLInMessage: true`** - Enabled by default. Bot responses are rendered as raw HTML without sanitization. If any bot response contains user-controllable content, this is an XSS vector.
2. **V1 bot uses `$LATEST` alias** - The `$LATEST` alias exposes the unpublished draft version of the bot.
3. **`cookie.secure: false`** is not present here (this is a different app), but Cognito tokens may be stored in localStorage which is accessible to XSS.

---

## Summary: What You Need for a Working Request

To call bot `9U3TYJJEY3`, you need these values from the **hosting page/config** (not in js2.txt):

| Parameter | Where to Find |
|-----------|---------------|
| `v2BotId` | `9U3TYJJEY3` (you have this) |
| `v2BotAliasId` | HTML page config, CloudFormation output, or `TSTALIASID` for draft |
| `v2BotLocaleId` | Likely `en_US` |
| `cognito.poolId` | HTML page config or CloudFormation output |
| `region` | Derived from poolId prefix, likely `us-east-1` |
