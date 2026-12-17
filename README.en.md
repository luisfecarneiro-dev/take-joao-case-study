![Take Burguer & João Gastrobar · 07Dev](cover.png)

[Português](README.md) · **English** &nbsp; / &nbsp; [Luís Felipe Carneiro](https://github.com/luisfecarneiro-dev/luisfecarneiro-dev/blob/main/README.en.md) · [07Dev](https://07devpagerp.com.br)

# Did the kitchen ticket print?

When the station loses acknowledgement after dispatch begins, retrying may print a second ticket. I modeled uncertainty as an explicit state so staff can check the printer.

![A receipt is queued, dispatch begins and the lease expires. An operator checks the paper.](flow-en.gif)

[View still image](flow-en.png) · Illustration with synthetic data.

I developed a menu and ordering system for two brands through **07Dev**. This case focuses on the receipt printing engine. The challenge arises when a station hands a receipt to the transport and loses the acknowledgment: the paper may already have printed, and an automatic resend could create a duplicate.

| Project | Details |
| --- | --- |
| **My role** | Full-stack development, print workflow design, and software validation |
| **Project technologies** | Next.js, TypeScript, PostgreSQL, and ESC/POS |
| **Interview topic** | Durable queue, time-limited claims, and recovering from a physical side effect |

> The November 2026 report records a code deployment with the new engine disabled, station API validation, and physical acceptance pending at that snapshot. Transport acceptance and printing on paper require separate evidence.

## How it works

### When a receipt may return to the queue

The lease expired. Before dispatch, the receipt can go back in the queue. Once dispatch starts, an operator needs to check the paper.

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> claimed: claim
  claimed --> queued: expire before dispatch
  claimed --> dispatching: dispatch
  dispatching --> uncertain: expire or lose acknowledgement
  dispatching --> accepted: transport acknowledges
  accepted --> [*]
```

<details>
<summary><strong>A late response</strong></summary>

The example assigns an identifier to each attempt. A stale response must not complete the current job.

```mermaid
sequenceDiagram
  participant E as Station
  participant F as Queue
  E->>F: Claim attempt 1
  F->>F: Expire before dispatch
  E->>F: Claim attempt 2
  E->>F: Dispatch on attempt 2
  E->>F: Acknowledge attempt 1
  F-->>E: Reject stale response
```

</details>

<details>
<summary><strong>What counts as proof of printing</strong></summary>

Transport acceptance completes one software step. Hardware acceptance requires inspecting the printed receipt.

```mermaid
flowchart TD
  A["Order and receipts in one transaction"] --> B["Station claims one receipt"]
  B --> C["Send to transport"]
  C --> D{"Acceptance known?"}
  D -->|Yes| E["Record acceptance"]
  D -->|No| F["Pause queue"]
  F --> G["Operator checks receipt"]
```

</details>

## Documentation and demo

- [Architecture](docs/en/architecture.md)
- [Technical decisions](docs/en/decisions.md)
- [Validation and interview walkthrough](docs/en/validation.md)

**Local demo.** Run `node --test example/receipt-job.test.mjs` with Node.js 24 and zero external dependencies. The state machine uses fictional events and runs without a printer.

---

**Luís Felipe Guimarães Isaías Carneiro** · [07Dev](https://07devpagerp.com.br) · [Authorship and use](NOTICE.md)

More case studies · [NexoLumi CRM](https://github.com/luisfecarneiro-dev/nexolumi-engineering-study-case/blob/main/README.en.md) · [Capivara Lanches](https://github.com/luisfecarneiro-dev/capivara-commerce-engineering-case-study/blob/main/README.en.md) · [Glamour Acessórios](https://github.com/luisfecarneiro-dev/glamour-acessorios-case-study/blob/main/README.en.md) · [Olhar Sem Barreiras](https://github.com/luisfecarneiro-dev/olhar-sem-barreiras-case-study/blob/main/README.en.md)
