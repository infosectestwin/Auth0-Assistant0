# Assistant0: An AI Personal Assistant Secured with Auth0

### 🚀 Hackathon Submission: Assistant0

**Project Description:**
Assistant0 is a security-first AI personal assistant that bridges the gap between intelligent automation and user privacy. Unlike traditional AI agents that require users to share their sensitive API credentials or grant excessive permissions, Assistant0 leverages **Auth0 Token Vault** and **Auth0 FGA (Fine-Grained Authorization)**. This ensures that the AI can act on the user's behalf (e.g., summarizing Gmail, managing Calendars, or making purchases) without ever seeing or storing the user's secrets. It is a "Zero Trust" personal secretary designed for the modern, digital-first professional.

**Key Functionalities:**
*   **Secure Tool Calling:** Summarize emails and manage schedules via Gmail and Google Calendar without exposing access tokens to the LLM.
*   **Privacy-Aware RAG:** Upload and query personal documents with permissions managed by Auth0 FGA—ensuring data isolation between users.
*   **Human-in-the-Loop Purchases:** A shopping agent that identifies products and prices but requires explicit user approval via MFA (Mobile Push) before finalizing any transaction.
*   **Multi-Platform Support:** Available in TypeScript (LangChain, LlamaIndex, Vercel AI) and Python (LangGraph) versions.

---

### 👨‍⚖️ Instructions for Judges

To test this project, you will need to set up a local environment as it relies on specific Auth0 configurations (Token Vault and FGA) to demonstrate its security features.

**1. Prerequisites:**
*   **Docker Desktop** (to run the PostgreSQL/pgvector database).
*   **Node.js (v18+)** and **npm**.
*   An **Auth0 Tenant** with the **GenAI / Token Vault** features enabled.

**2. Setup Steps:**
1.  **Clone & Install:**
    ```bash
    git clone [your-repo-link]
    cd ts-langchain # Recommended version for judging
    npm install
    ```
2.  **Environment Variables:**
    Copy `.env.example` to `.env.local` and fill in your:
    *   `OPENAI_API_KEY`
    *   `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`
    *   `FGA_STORE_ID`, `FGA_CLIENT_ID`, `FGA_CLIENT_SECRET`
3.  **Initialize Services:**
    ```bash
    docker-compose up -d     # Starts the database
    npm run db:migrate       # Sets up Document tables
    npm run fga:init         # Sets up Authorization rules
    ```
4.  **Launch:**
    ```bash
    npm run all:dev
    ```
5.  **Access:**
    Visit `http://localhost:3000`, log in via Auth0, and begin interacting with the assistant.

---

Assistant0 an AI personal assistant that consolidates your digital life by dynamically accessing multiple tools to help you stay organized and efficient.

Available Versions:

- [LangGraph.js](https://github.com/auth0-samples/auth0-assistant0/tree/main/ts-langchain)
- [LangGraph Python](https://github.com/auth0-samples/auth0-assistant0/tree/main/py-langchain)
- [Vercel AI](https://github.com/auth0-samples/auth0-assistant0/tree/main/ts-vercel-ai)
- [LlamaIndex.TS](https://github.com/auth0-samples/auth0-assistant0/tree/main/ts-llamaindex)
- [LlamaIndex Python](https://github.com/auth0-samples/auth0-assistant0/tree/main/py-llamaindex)

Here’s some of the features that are implemented:

1. **Gmail Integration:** The assistant can scan your inbox to generate concise summaries. It can highlight urgent emails, categorizes conversations by importance, and even suggests drafts for quick replies.
2. **Calendar Management:** By interfacing with your calendar, it can remind you of upcoming meetings, check for scheduling conflicts, and even propose the best time slots for new appointments based on your availability.
3. **User Information Retrieval:** The assistant can retrieve information about the user from their authentication profile, including their name, email, and other relevant details.
4. **Online Shopping with Human-in-the-Loop Authorizations:** The assistant can make purchases on your behalf (using a fake API for demo purposes), with the ability to ask for human confirmation before finalizing transactions.
5. **Document Upload and Retrieval:** The assistant can upload PDF and text documents to the database and retrieve them for context during chat. The docs can be shared with other users.
6. **List GitHub repositories and events:** The assistant can retrieve a list of your GitHub repositories and their events, providing quick access to your projects and their status.
7. **Slack Notifications [coming soon]:** For team communications, the assistant can monitor Slack channels. It identifies key messages and creates action items, ensuring you never miss an important update from your colleagues.
8. **Google Drive Access [coming soon]:** Whether you need immediate access to the latest project document or a file related to a current task, the assistant retrieves pertinent documents from Google Drive on demand. It can create document summaries and even create documents based on your instructions.

With tool-calling capabilities, the possibilities are endless. In this conceptual scenario, the AI agent embodies a digital personal secretary—one that not only processes information but also proactively collates data from connected services to provide comprehensive task management. This level of integration not only enhances efficiency but also ushers in a new era of intelligent automation, where digital assistants serve as reliable, all-in-one solutions that tailor themselves to your personal and professional needs.

![A streaming conversation between the user and the AI](./public/images/home-page.png)

## Security Challenges with Tool Calling AI Agents

Building such an assistant is not too difficult. Thanks to frameworks like [LangChain](https://www.langchain.com/), [LlamaIndex](https://www.llamaindex.ai/), and [Vercel AI](https://vercel.com/ai), you can get started quickly. The difficult part is doing it securely so that you can protect the user's data and credentials.

Many current solutions involve storing credentials and secrets in the AI agent application’s environment or letting the agent impersonate the user. This is not a good idea, as it can lead to security vulnerabilities and excessive scope and access for the AI agent.

## Tool Calling with the Help of Auth0

This is where Auth0 comes to the rescue. As the leading identity provider (IdP) for modern applications, our upcoming product, [Auth for GenAI](https://a0.to/ai-content), provides standardized ways built on top of OAuth and OpenID Connect to call APIs of tools on behalf of the end user from your AI agent.

Auth0's [Token Vault](https://auth0.com/docs/secure/tokens/token-vault) feature helps broker a secure and controlled handshake between the AI agents and the services you want the agent to interact with on your behalf – in the form of scoped access tokens. This way, the agent and LLM do not have access to the credentials and can only call the tools with the permissions you have defined in Auth0. This also means your AI agent only needs to talk to Auth0 for authentication and not the tools directly, making integrations easier.

![Tool calling with Federated API token exchange](https://images.ctfassets.net/23aumh6u8s0i/1gY1jvDgZHSfRloc4qVumu/d44bb7102c1e858e5ac64dea324478fe/tool-calling-with-federated-api-token-exchange.jpg)

## Built with:

Languages: TypeScript, JavaScript, Python, SQL
Frontend: Next.js, React, Tailwind CSS
AI/Agent Frameworks: LangGraph, LangChain, LlamaIndex, Vercel AI SDK
Identity & Security: Auth0 (Auth for GenAI / Token Vault), Auth0 Next.js SDK, Auth0 AI SDK, Auth0 FGA (fine-grained authorization)
Database & Storage: PostgreSQL with pgvector, Drizzle ORM
APIs & Integrations: OpenAI API, Auth0 APIs, Gmail/Google Calendar via secure token exchange, optional SerpAPI
Infra/Dev Tools: Docker, Node.js/npm, drizzle-kit migrations, LangGraph CLI

## Bonus Blog Post

Building Assistant0 was less about "can we wire tools to an LLM?" and more about "can we do it without violating user trust?" The first prototype worked quickly, but it had a problem many agent demos share: too much privilege in one place. We had API access, useful outputs, and fast responses, but we also had a growing list of secrets in app configuration. That was the turning point.

We redesigned around Auth0 Token Vault so the assistant could request delegated access without ever handling raw third-party credentials. The biggest technical hurdle was changing our mental model from direct API calls to token exchange flows. It affected everything: how tools were initialized, how scopes were requested, how failures were surfaced, and how we debugged "works locally but not in tenant" edge cases. Instead of asking, "Do we have a token?" we had to ask, "Do we have the right token for this user, this tool, and this moment?"

Another challenge was combining Token Vault with document permissions. We did not want secure tool calls but insecure data sharing, so we paired Token Vault with Auth0 FGA and enforced ownership/viewer relationships for uploaded documents. That gave us consistent boundaries across both external APIs and internal RAG data.

Our proudest achievement is that security became part of the product behavior, not an afterthought. Gmail summaries, calendar actions, and document workflows now run through explicit, scoped authorization paths. The result is an assistant that still feels capable and helpful, but is built with zero-trust discipline from the ground up.

## Learn more

- [Tool Calling in AI Agents: Empowering Intelligent Automation Securely](https://auth0.com/blog/genai-tool-calling-intro/)
- [Build an AI Assistant with LangGraph, Vercel, and Next.js: Use Gmail as a Tool Securely](https://auth0.com/blog/genai-tool-calling-build-agent-that-calls-gmail-securely-with-langgraph-vercelai-nextjs/)
- [Auth for GenAI Docs](https://auth0.com/ai/docs)

## License

This project is open-sourced under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

This project is built by Zhao Yan and other contributors.
