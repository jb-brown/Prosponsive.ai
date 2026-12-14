# Prosponsive

**AI that works while you don't.**

Prosponsive is a personal autonomous agent platform: a desktop app that lets
knowledge workers delegate recurring and multi-step work to AI agents that run
tools in the background, in parallel, with files and credentials staying on the
user's own machine.

## The Business Problem

Most AI tools are synchronous. You type, then wait, then approve each step, so
the person ends up as the orchestrator, babysitting the AI instead of getting
work done. At the same time, professionals in privacy-sensitive fields are
reluctant to route client documents and credentials through cloud services.

## What Prosponsive Does

- **Reclaims time from the coordination layer.** Async tools, parallel agents,
  auto-approval rules, and scheduled prompts let users post a task, walk away,
  and return to finished results. Recurring work such as morning briefings,
  client digests, and monitoring runs on its own.
- **Protects data, credentials, and continuity.** The agent runtime, tool
  execution, and storage all run locally. Credentials never reach an AI
  provider, and if one model provider goes down, Prosponsive fails over to the
  next. It supports 7+ AI providers.
- **Delivers real tool integration, not just conversation.** n8n-powered
  workflows orchestrate multiple systems in a single agent call, such as reading
  a ticket, looking up the customer, checking billing, and drafting a response.
  The catalog covers 2,533 tools across 216 products, including Salesforce,
  NetSuite, Workday, and ServiceNow.

## Who It's For

| Audience | Value |
| --- | --- |
| Developers and power users | Parallel agents, async tools, credential isolation, and automatic failover |
| Consultants and independent professionals | Scheduled briefings, research digests, proposal drafting, invoice follow-up, and competitor monitoring |
| Privacy-conscious professionals (legal, finance, HR, healthcare) | Data sovereignty by design, with sensitive work kept off cloud servers |
| IT and security decision makers | Auditable agent actions, auto-approval rules, and local execution |

## About This Repository

This repository holds the source for the marketing and documentation site at
[prosponsive.ai](https://prosponsive.ai), served by GitHub Pages from `main`.

The site is static HTML, CSS, and JavaScript, organized by section:

| Path | Contents |
| --- | --- |
| `index.html` | Home page |
| `for/` | Audience pages (developers, consultants, privacy, teams) |
| `how-it-works/` | Product overview |
| `integrations/` | Integration catalog |
| `guides/` | User guides, security whitepaper, and n8n guides |
| `docs/specs/` | Internal specs |
| `releases/` | Release notes |
| `download/` | Download page |
| `security/`, `privacy/`, `terms/`, `legal/`, `sms-consent/` | Security, legal, and SMS consent pages |

A `Dockerfile` and `docker-compose.yml` (nginx) are included for local preview.
