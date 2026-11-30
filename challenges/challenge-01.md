# Challenge 01: Connect to Cosmos DB and Foundry

**[Home](../Readme.md)** - [Next Challenge](challenge-02.md)

> All materials, including the prompts ([`prompt.txt`](https://github.com/rebremer/agentic-ai-bootcamp-cosmosdb/blob/main/resources/prompt.txt)) and the constitution ([`copilot-instructions.md`](https://github.com/rebremer/agentic-ai-bootcamp-cosmosdb/blob/main/resources/copilot-instructions.md)), are also available at [GitHub - rebremer/agentic-ai-bootcamp-cosmosdb](https://github.com/rebremer/agentic-ai-bootcamp-cosmosdb).

## Goal

Set up VS Code with GitHub Copilot, agree on the guardrails in the constitution and verify that you can reach your own Cosmos DB account and Foundry model endpoint with your Entra identity.

## Prompts

Complete 00a yourself, then paste the remaining prompts from [prompt.txt](../resources/prompt.txt) into Copilot one at a time. Replace dashboard placeholders before sending.

### Prepare VS Code (00a-00d)

```text
00a. Create new folder bootcamp-cosmosdb, open folder in Visual Studio Code and open GHCP chat
```

```text
00b. Create new folder .github and download the constitution from https://raw.githubusercontent.com/rebremer/agentic-ai-bootcamp-cosmosdb/HEAD/resources/copilot-instructions.md. Save it as .github/copilot-instructions.md in the workspace.
```

```text
00c. Install the extension "Live Server" (Ritwick Dey, ritwickdey.LiveServer) via the Extensions view, or run code --install-extension ritwickdey.LiveServer.
```

```text
00d. Fill in the values from your lab dashboard. They are used in all remaining steps:
COSMOS_ENDPOINT = "https://cosmosdb-<<hash during bootcamp>>-<<your number>>.documents.azure.com:443/"
COSMOS_DATABASE = "cosmosbc"
FOUNDRY_ENDPOINT = "https://foundry-<<hash during bootcamp>>-<<your number>>.services.ai.azure.com"
```

Use the full `CosmosEndpoint` and `FoundryEndpoint` URLs from your dashboard, not account names. `FOUNDRY_ENDPOINT` is the base URL without a trailing slash or `/openai` suffix. Reuse these endpoints and `COSMOS_DATABASE` in all remaining challenges.

### Agree and sign in (01-02)

```text
01. Read the constitution in folder .github. Discuss its main choices and trade-offs with me. Don't deploy anything yet.
```

Accept the [constitution](../resources/copilot-instructions.md) before building anything. Use only your hackathon identity; provide a TAP only when sign-in requires it.

```text
02. Prompt for the user account and the TAP key. In the remaining of the hackathon, these accounts will be used to authenticate to Azure and the Foundry and Cosmos DB endpoints. Don't output other users in the chat.
```

### Check connectivity (03-04)

```text
03. Check for connectivity to Cosmos DB endpoint <COSMOS_ENDPOINT from 00d> and db name "<COSMOS_DATABASE from 00d>". List all containers in database.
```

```text
04. Check for connectivity to Foundry endpoint <FOUNDRY_ENDPOINT from 00d> by asking what is the capital of France using model "gpt-4.1-mini". Use the Entra token with audience https://cognitiveservices.azure.com
```

On 401/403, retry at most once, then stop and ask. Do not switch identities.

## Success criteria

* The constitution is installed and accepted, and Live Server is installed.
* Copilot lists the containers `chats`, `products` and `test` in your database.
* Copilot gets the answer Paris from `gpt-4.1-mini` through your Foundry endpoint.
* Only the hackathon identity was used; no credentials were exposed or committed.

## Learning resources

* [Azure Cosmos DB role-based access control](https://learn.microsoft.com/en-us/azure/cosmos-db/role-based-access-control)
* [Azure OpenAI in Foundry Models with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/managed-identity)
