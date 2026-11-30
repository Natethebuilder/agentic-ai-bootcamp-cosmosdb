# Agentic AI bootcamp: build a bike store website with GitHub Copilot

Build **Summit & Spoke**, an outdoor and bike store website with an AI gear expert, in Visual Studio Code with GitHub Copilot. You don't write the code yourself: you steer Copilot with two files.

![Example bike store website with winter vibe](resources/bikeshop_website_example_winter.png)

| File | Purpose |
|---|---|
| [`resources/copilot-instructions.md`](resources/copilot-instructions.md) | The **constitution**: guardrails Copilot follows in every chat (plain HTML/CSS/JS, no backend, protect credentials, one step at a time). |
| [`resources/prompt.txt`](resources/prompt.txt) | The **prompts**: numbered steps you paste into Copilot chat one at a time. |

## What you build

1. **Connect:** sign in with your hackathon account and reach your Cosmos DB account and Foundry model endpoint.
2. **Chat:** a mock chat, then a live chat with history stored in Cosmos DB.
3. **Product store:** vectorize `products.sample.json` into Cosmos DB and ask catalog questions with RAG.
4. **Polish:** make it look like a real outdoor and bike store, with a winter vibe.

## Prerequisites

- Visual Studio Code with GitHub Copilot (agent mode) and the Live Server extension (`ritwickdey.LiveServer`).
- The hackathon account and Temporary Access Pass from the organizers.
- The values from your lab dashboard (none are secrets), which you fill in at step 00d:

| Dashboard value | Used for |
|---|---|
| `CosmosEndpoint`, `CosmosDatabase` | `COSMOS_ENDPOINT` and `COSMOS_DATABASE`: chat history and products (containers `chats`, `products`, `test`) |
| `FoundryEndpoint` | `FOUNDRY_ENDPOINT`: model base URL, without a trailing slash or `/openai` suffix |

Models are `gpt-4.1-mini` and `text-embedding-3-small` (1536 dimensions). Access is Entra only, with no keys; RBAC can take a few minutes to propagate. See [`labautomation/`](labautomation/README.md) for how the environment is deployed.

## Challenges and solutions

| Challenge | Solution (spoiler warning) |
|---|---|
| [1 - Connect to Cosmos DB and Foundry](challenges/challenge-01.md) **<- Start here** | [Solution 1](walkthrough/solution-01.md) |
| [2 - Build the chat app](challenges/challenge-02.md) | [Solution 2](walkthrough/solution-02.md) |
| [3 - Build the product store with RAG](challenges/challenge-03.md) | [Solution 3](walkthrough/solution-03.md) |
| [4 - Make it look like a real store](challenges/challenge-04.md) | [Solution 4](walkthrough/solution-04.md) |

## How to run

1. Open this folder in VS Code and open Copilot chat.
2. Paste the prompts one by one and check each result before the next.
3. Open `chatapp/index.html` with Live Server (right-click, **Open with Live Server**).

## Good to know

- Everything runs locally in the browser; nothing is deployed to Azure.
- Access tokens are short-lived and kept in a git-ignored file (`chatapp/config.local.js`). Never commit credentials.
- Direct browser access to Azure services is fine for this bootcamp, but it is not a production architecture.
