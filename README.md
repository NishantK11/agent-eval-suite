# Agent Eval Suite

> Automated tests for my own chatbots and voice agents — accuracy, hallucination, safety, cost and latency — run before every change.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

---

## The problem

Changing one line of a prompt can fix one answer and silently break ten others. Without tests, the only way to find out is when a customer gets a wrong answer or a wrong booking.

## My approach

This suite tests the agents in my other repos, so the test cases come from real behaviour I care about:

| Agent | Example test cases |
|---|---|
| [website-chat-booking-agent](https://github.com/NishantK11/website-chat-booking-agent) | Answers only from site content · refuses off-topic questions · never books outside business hours · gives a source link |
| [pre-meeting-call-agent](https://github.com/NishantK11/pre-meeting-call-agent) (transcript level) | Discloses it is automated · stays within its three jobs · reschedule only to a valid slot |
| [whatsapp-support-agent](https://github.com/NishantK11/whatsapp-support-agent) | Hands off to a human when asked · no made-up prices |

- **Three kinds of checks:** exact rules (must contain a link, must call `book_slot` with valid arguments), LLM-as-judge rubrics (is the answer supported by the retrieved text?), and cost/latency limits.
- **Runs in CI.** Every pull request runs the suite and shows the pass rate, so a prompt change can't merge if it breaks things.
- **Model comparison.** The same suite runs against two or three models to pick the best accuracy-per-rupee option.

## How it will work

```mermaid
flowchart LR
    TC[Test cases<br/>YAML] --> PF[promptfoo]
    PF --> A1[Booking agent]
    PF --> A2[WhatsApp agent]
    PF --> A3[Call agent transcripts]
    A1 & A2 & A3 --> AS[Assertions<br/>rules + LLM judge + cost]
    AS --> R[Report + CI status]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| promptfoo for running evals | Mature open-source runner, YAML test cases, CI-friendly | I write custom assertions for tool-call checks |
| LLM-as-judge only where rules can't decide | Judges can be wrong too | Judge prompts get their own small test set |
| Track cost and latency per test | A "better" prompt that is 3× slower is not better for voice | More numbers to read |

## Tech stack (planned)

promptfoo · Python + JavaScript assertions · GitHub Actions

## Roadmap

- [ ] Test cases for the booking agent (20+)
- [ ] Tool-call assertions (valid slot, business hours)
- [ ] Faithfulness judge for RAG answers
- [ ] CI workflow with pass-rate gate
- [ ] Cost + latency tracking across models
- [ ] Test sets for WhatsApp and call agents

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
