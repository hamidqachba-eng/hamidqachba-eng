# Hamid Qachba

**I build AI agents, then attack them to find what breaks.**

I work on AI agent security: what an agent can be tricked into doing, and which checks in the code still hold when the model is hijacked. I came to it by building agents myself, for WhatsApp booking, review replies and operations. When I red-teamed my own booking agent I found holes, fixed them, and turned the lessons into the public tools below.

## Start here

| Project | What it shows |
|---|---|
| [Agent attack lab](https://github.com/hamidqachba-eng/security-lab/tree/main/09-agent-attack-lab) | 8 attacks on a tool-using agent, mapped to OWASP. All 8 work undefended, none with the defences on. Runs offline in one command |
| [n8n agent scanner](https://github.com/hamidqachba-eng/security-lab/tree/main/04-n8n-workflow-scanner) | Static checks for what a stranger can make an n8n agent do, with reports in English and Arabic |
| [agent-operator](https://github.com/hamidqachba-eng/agent-operator) | An agent built with limits first: hard spend cap, role-scoped tools, draft pull requests only |
| [Tenant leak check](https://github.com/hamidqachba-eng/security-lab/tree/main/06-tenant-leak-check) | Can one Supabase user read another's rows? Tested against real Postgres |

Everything else is in [security-lab](https://github.com/hamidqachba-eng/security-lab).

## How I work

- **Tests that can fail.** I check that an attack works before I claim a defence stops it.
- **Limits in writing.** Every README says what the tool does not cover.
- **Least privilege.** Tools are read-only by default, and risky actions wait for a person.

## Skills

- **Agents:** Claude API, tool design, n8n, evals, guardrails
- **Security:** prompt injection, excessive agency, access control and IDOR, Row Level Security, OWASP agentic and LLM risks
- **Engineering:** Python, Node.js, PostgreSQL and Supabase, Docker, GitHub Actions, Twilio and WhatsApp, Stripe

**Practising now:** PortSwigger Web Security Academy (LLM attacks), OWASP Juice Shop, Hack The Box.

## Contact

Based in Italy, open to remote work in AI agent security and AI engineering: [hamidqachba@gmail.com](mailto:hamidqachba@gmail.com) · [DEV](https://dev.to/hamidqachba)
