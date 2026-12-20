# bunnyera-community

Official community and collaboration platform for the BunnyEra ecosystem: Discourse site configuration, the `momo` AI assistant plugin, the BunnyEra neon soft-tech theme, and multi-model routing config.

## Repository Role

`bunnyera-community` = BunnyEra AI community, collaboration, and ecosystem sharing platform.

BunnyEra Community is not only a traditional forum. It is planned as an AI-powered community platform where users, developers, and AI agents can share agents, workflows, prompts, plugins, themes, tutorials, product feedback, automation ideas, community support, and ecosystem projects.

## Core Areas

| Area | Purpose |
| --- | --- |
| Community Discussions | Product updates, questions, support, announcements, user discussions |
| AI Agent Sharing | Agent definitions, roles, capabilities, usage examples |
| Workflow Sharing | Automation, ecommerce, internal operations, AI company workflows |
| Prompt Sharing | Prompt templates for ecommerce, marketing, development, support, operations |
| Plugin Marketplace | Future BunnyEra plugins, extensions, integrations, add-ons |
| Theme Sharing | UI themes, dashboard themes, console themes, community visual styles |
| Tutorials | Public-facing guides, learning materials, community onboarding |

## Project Structure

```txt
bunnyera-community/
├─ agents/                 Agent-sharing documentation
├─ community-guidelines/   Community rules and moderation principles
├─ config/                 Runtime config (model pool and routing)
├─ controllers/            Discourse plugin controllers
├─ docs/                   Public documentation and onboarding guides
├─ marketplace/            Community marketplace planning
├─ models/                 Model assets and notes
├─ plugins/                Discourse plugin: bunnyera-agent-bot
├─ prompts/                Prompt template library
├─ services/               AgentCore client service
├─ themes/                 Discourse theme: bunnyera-theme
├─ workflows/              Workflow-sharing documentation
├─ .gitignore
├─ LICENSE
└─ README.md
```

## Components

### AI assistant plugin: `bunnyera-agent-bot`

Replies to community posts through AgentCore. Flow:

```txt
post_created event
  -> BunnyEraAgentBot::BotController.process_post
  -> AgentCoreClient.query(text)
  -> reply posted as Discourse system user (momo / BunnyEra AI)
```

- Skips posts authored by admins or moderators, and is gated by the site setting `bunnyera_agentbot_enabled`.
- Model selection and fallback order come from `config/bunnyera-model-pool.yaml`.
- API keys are read from environment variables named in `key_env`; no credentials are stored in this repository.

### Theme: `bunnyera-theme`

Dark neon soft-tech Discourse theme.

| Token | Value |
| --- | --- |
| `--be-color-primary` | `#00E5FF` |
| `--be-color-bg` | `#050814` |
| `--be-color-surface` | `#0A0F1F` |
| `--be-color-accent` | `#F7CFEA` |
| `--be-color-text` | `#FFFFFF` |
| `--be-radius-lg` | `16px` |

Includes `common.scss` (design tokens), `desktop.scss` / `mobile.scss` (layout), `home.html` (hero widget with community entry and chat entry), plus `logo-spec.md` and `favicon-spec.md` for asset production.

### Model pool: `config/bunnyera-model-pool.yaml`

| Model | Type | Provider | Key env | Tags |
| --- | --- | --- | --- | --- |
| `stepfun-step-3_5-flash` | llm | stepfun | `STEPFUN_API_KEY` | chat, general |
| `cerebras-inference` | llm | cerebras | `CEREBRAS_API_KEY` | long, summary |
| `free-qwq-32b` | llm | free-qwq | `FREE_QWQ_API_KEY` | code, tech |
| `flux-1-dev` | image | local (localhost:5000) | - | image, mascot, banner |

Routing keys: `chat_default`, `tech_answer`, `image_default`.

## Local Deployment

The site runs on Discourse via Docker. Hostname, developer email and SMTP settings are deployment-time values supplied in the local container configuration (`containers/app.yml`); no credentials or host-specific secrets belong in this repository.

```txt
1. git clone https://github.com/discourse/discourse_docker
2. cp samples/standalone.yml containers/app.yml   # then edit it
3. set DISCOURSE_HOSTNAME and DISCOURSE_DEVELOPER_EMAILS
4. configure SMTP (address, port, user, password) in the same file
5. ./launcher bootstrap app && ./launcher start app
```

Then install `themes/bunnyera-theme` and `plugins/bunnyera-agent-bot` into the container.

## Scope

Belongs here: community platform planning, AI collaboration design, agent / workflow / prompt / plugin / theme sharing documentation, community rules, public FAQ, developer and user onboarding guides, marketplace planning.

Does not belong here: API keys, `.env` files, passwords, private tokens, customer private data, payment information, identity documents, private tutorials, original mascot and logo source assets.

| Content type | Location |
| --- | --- |
| Public brand assets | `bunnyera-resources` |
| Official documentation | `bunnyera-docs` |
| Professional templates | private repository (not linked) |
| Internal tutorials | private repository (not linked) |
| Public ecosystem code | `bunnyera-ai`, `bunnyera-agents`, `.github`, `ai.github.io` |

## Known Issues

| # | Issue | Impact |
| --- | --- | --- |
| 1 | Plugin layout does not follow Discourse conventions: `plugin.rb` lives at `plugins/bunnyera-agent-bot/plugin.rb` while `require_relative` resolves to `services/` and `controllers/` at the repository root, and `config/settings.yml` defining `bunnyera_agentbot_enabled` is missing | Plugin cannot be bootstrapped as-is |
| 2 | `AgentCoreClient.query` uses only the first entry of `routing.chat_default`: no fallback chain, timeout, or rescue; `BotController` does not guard exceptions inside the `post_created` callback | A provider outage can raise inside the post-creation flow |
| 3 | `themes/bunnyera-theme` referenced an empty `logo.png` and a missing `favicon.png` | Broken theme assets; the dangling references were removed from `settings.yml` |
| 4 | `models/README.md` is still a generated stub and does not describe the actual model assets | Documentation gap |

## Status

Initial BunnyEra AI community platform structure is being organized.

## License

MIT, see [LICENSE](LICENSE).
