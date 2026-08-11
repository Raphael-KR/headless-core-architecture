# HCA

## Headless Core Architecture

English | [한국어](README.ko.md)

A pattern for building agent-operable applications around one headless core, with the CLI as the primary operational interface and APIs and GUIs as thin adapters.

This is an idea file. It is designed to be copied into an AI coding agent such as OpenAI Codex, ChatGPT, Claude Code, or another coding agent.

Its purpose is to communicate the pattern. Your agent should adapt the exact services, authorization model, audit policy, CLI grammar, and interface boundaries to your application.

## Why HCA?

HCA turns an application from **a product that people can operate only through screens** into **a product that people and AI can operate through the same safe core**.

AI agents such as Codex or Claude Code no longer need to click through a fragile GUI or modify a database directly. They invoke product capabilities through the same CLI available to human operators, while the core consistently enforces authorization, validation, business rules, and audit recording.

HCA therefore provides a foundation for extending Codex or Claude Code from **tools that write code** into **tools that safely operate a product within the boundaries that the product allows**.

| Conventional application | HCA application |
|---|---|
| Operational capabilities are trapped in the GUI | Operational capabilities are exposed through the core and CLI |
| Agents click through screens | Agents invoke stable commands |
| CLI, API, and GUI behavior can drift | Every interface uses the same core |
| The model must remember safety rules | The core enforces authorization and safety rules |
| Failures are difficult to reproduce | The same commands reproduce and verify behavior |
| Each write path has different audit behavior | Every consequential write follows the same audit path |

With HCA, an application can provide:

- AI operation that is less sensitive to GUI changes;
- reproducible commands shared by people and agents;
- separate read-only and operational agent permissions;
- reliable automation through `--json`, exit codes, and structured errors;
- safer writes through dry-run behavior, explicit intent, and audit records;
- less coupling to any one agent, GUI, or automation product.

> HCA is not about giving AI more authority. It is about letting AI use only the capabilities that the product explicitly allows, inside one consistent policy and audit path.

## The problem

Many applications accumulate business logic in several places:

- route handlers;
- frontend components;
- background jobs;
- admin dashboards;
- one-off scripts;
- AI-agent automation.

The surfaces drift. A validation rule exists in the GUI but not the API. A maintenance script bypasses authorization. An agent has to click through a browser because the operation has no stable machine interface. Failures become difficult to reproduce and writes become difficult to audit.

HCA takes a different approach.

Put business rules, authorization, validation, data access boundaries, external-service boundaries, and audit behavior in one headless core. Let the CLI and API call that core directly. Let the GUI call the API. Give agents a stable CLI instead of making browser automation the normal operational path.

## The core idea

```text
One operation
→ one core service
→ multiple thin interfaces
```

The CLI does not wrap the GUI, and the GUI does not wrap the CLI. They share behavior because they ultimately invoke the same core.

## Five principles

1. **One headless core**
   Business rules and authoritative validation live in the core, not in interface handlers.

2. **CLI first for operations**
   Add a core service and a CLI command before adding an operational GUI control.

3. **Machine-readable contracts**
   Commands provide stable `--json` output, structured errors, and documented exit codes.

4. **Explicit risk gates**
   Writes support preview or dry-run behavior. Destructive or bulk operations require explicit confirmation in addition to authorization.

5. **Auditable writes**
   The core records who acted, what changed, when it changed, and the relevant target or correlation identity.

## Architecture

```mermaid
flowchart LR
    OP["Human operator"] --> CLI["CLI"]
    AG["AI agent"] --> CLI
    CLI --> CORE["Headless core"]
    API["Thin API adapter"] --> CORE
    GUI["Web GUI"] --> API
    BA["Browser-agent surface"] --> API
    CORE --> REPO["Repositories"]
    CORE --> GATE["External gateways"]
    CORE --> AUDIT["Audit log"]
```

### 1. Headless core

The core is a library. It does not know about terminals, HTTP status codes, DOM elements, or screen layout.

It typically contains:

- service functions such as `members.list()`, `members.create()`, or `content.publish()`;
- input and output schemas;
- actor-based authorization;
- domain and application rules;
- audit recording for writes;
- repository interfaces for databases or files;
- gateway interfaces for email, payments, maps, identity providers, or AI APIs;
- explicit result and error objects.

The core should not call `process.exit()`, construct HTTP responses, or format terminal tables.

### 2. CLI

The CLI is the primary operational interface for humans, scripts, and trusted agents.

Its job is limited to:

```text
parse arguments
→ construct actor and input
→ call the core
→ format output
→ return an exit code
```

Example command grammar:

```bash
app members list --status active --json
app members get <id> --json
app members create --name "Example User"
app members update <id> --set status=inactive --dry-run
app content publish <id> --confirm
app backup create --out ./backup
app audit tail --limit 50 --json
```

### 3. API and GUI

The API imports the core and remains a thin transport adapter:

```text
authenticate request
→ construct actor and input
→ call the core
→ serialize result
```

The GUI calls the API. It may provide client-side checks for usability, but authoritative validation and authorization remain in the core.

Every operational capability exposed in the GUI should correspond to a core service. Purely visual interactions do not need CLI equivalents, but state-changing or administrative behavior should not exist only in frontend code.

## CLI contract

### Output

- Human-readable tables may be the interactive default.
- `--json` returns a documented, stable schema.
- Errors go to stderr as structured objects when JSON output is requested.
- Error objects should include a stable code, a safe message, and a corrective hint when appropriate.

Example:

```json
{
  "error": {
    "code": "CONFIRMATION_REQUIRED",
    "message": "Publishing requires explicit confirmation.",
    "hint": "Review the preview, then run again with --confirm."
  }
}
```

Suggested exit-code baseline:

| Code | Meaning |
|---:|---|
| `0` | Success |
| `1` | Application or domain failure |
| `2` | Invalid command usage |
| `3` | Authorization denied |
| `4` | Confirmation required |

Applications may extend this table, but they should document and test the result.

### Risk gates

- Write commands should support `--dry-run` or an equivalent preview whenever practical.
- Destructive, bulk, publication, or payment operations should not execute without explicit intent.
- `--confirm` records operator intent; it does not replace authentication or authorization.
- Bulk commands should have bounded defaults and require an explicit `--all` or equivalent expansion.
- Retries must be idempotent or carry an idempotency key when duplicate effects are possible.

## Trust boundary

The important boundary is not simply core versus interface. It is also trusted server or operator execution versus untrusted client execution.

- Authorization is enforced in the server-side core.
- Agent credentials start read-only and expand by explicit operation allowlists.
- Sensitive fields are masked by default in agent-facing output.
- Unmasking remains a separately authorized human operation.
- Browser-agent tools are aliases for deliberately public API capabilities, not a path to private operational commands.
- Client-side confirmation dialogs and tool descriptions are not security authorities.

## Repository and gateway boundaries

Repositories isolate persistence operations from application services. Gateways isolate external side effects.

```text
core service
├── repository: database or file persistence
└── gateway: email, payment, identity, maps, or AI provider
```

These abstractions reduce coupling and make tests easier. They do not make a database or provider migration free: transaction semantics, consistency, identifiers, latency, and failure behavior still require explicit compatibility work.

## Suggested project structure

```text
my-app/
├── packages/
│   ├── core/
│   │   └── src/
│   │       ├── services/
│   │       ├── schemas/
│   │       ├── repositories/
│   │       ├── gateways/
│   │       ├── auth/
│   │       └── audit/
│   ├── cli/
│   │   └── src/commands/
│   ├── api/
│   │   └── src/routes/
│   └── web/
├── tests/
│   ├── core/
│   ├── cli-contract/
│   └── adapter-parity/
└── AGENTS.md
```

The exact package layout is optional. The dependency direction is not:

```text
CLI ─┐
     ├→ core → repositories and gateways
API ─┘

GUI → API
```

The core must not depend on the CLI, API, or GUI.

## Build order

### 1. Prove one vertical slice

Implement a small read and write flow through the core and CLI, for example:

```text
members.list
members.get
members.create
```

### 2. Add operational safety

Add actor authorization, structured errors, dry-run behavior, confirmation gates, idempotency where needed, and append-only audit evidence.

### 3. Document the agent contract

Put command grammar, JSON schemas, exit codes, forbidden operations, and confirmation rules in `AGENTS.md` or another repository-owned instruction file.

### 4. Add the API adapter

Expose the same core services over HTTP. Test that route handlers contain transport logic, not duplicated business rules.

### 5. Add the GUI

Build the human experience on the API. Keep operational logic in the core.

### 6. Package repeated operations

Turn stable CLI compositions into scripts, agent skills, or scheduled workflows. Keep all writes inside the same core authorization and audit path.

## Verification gates

An HCA implementation should be able to test:

- core services without a terminal, HTTP server, or browser;
- CLI JSON output against schemas;
- stable exit codes for positive and negative cases;
- authorization parity across CLI and API;
- adapter parity for the same operation;
- absence of business logic in route and command handlers;
- dry-run producing no persistent changes;
- confirmation never bypassing authorization;
- audit records for successful and rejected writes;
- sensitive-field masking in agent-facing results.

## Self-check

- [ ] Is every operational GUI capability backed by a core service?
- [ ] Can trusted agents operate the application without GUI automation?
- [ ] Is business logic absent from CLI commands and API handlers?
- [ ] Do commands support stable JSON output and documented exit codes?
- [ ] Do dangerous writes preview before execution and require explicit intent?
- [ ] Is authorization enforced in the core for every interface?
- [ ] Are agent permissions read-only by default and operation-scoped?
- [ ] Is sensitive output masked by default?
- [ ] Are writes auditable and correlated to an actor?
- [ ] Are browser-agent capabilities restricted to deliberately public APIs?

## Relationship to other patterns

HCA combines established ideas rather than claiming that every component is new.

- **Hexagonal Architecture / Ports and Adapters** informs the repository and gateway boundaries.
- **Clean Architecture** informs dependency direction and interface independence.
- **Headless systems** inform the separation between capabilities and presentation.
- **CLI-first operations** provide a reproducible machine interface for agents and humans.

HCA's focus is the practical combination of these ideas for agent-operable applications: one authoritative core, a stable CLI contract, thin adapters, explicit risk gates, and auditable actor-based operations.

## Relationship to DCA and EGLE

- **Data Contract Architecture (DCA)** defines cross-system meaning, ownership, source/read/write authority, and contract evolution.
- **HCA** implements application behavior behind one headless core and exposes it through stable interfaces.
- **[EGLE](https://github.com/Raphael-KR/egle)** stabilizes behavior with evals, compiles settled work into deterministic code, and routes the remaining ambiguity to the cheapest model that still passes.

Together:

```text
DCA: define the contract
→ HCA: enforce it in one core
→ EGLE: preserve quality and reduce repeated model work
```

## When not to use HCA

HCA may be unnecessary when:

- the product is a static site with no operational behavior;
- the interface is a short-lived prototype and its domain is still changing rapidly;
- the application has no credible need for automation, scripting, or multiple interfaces;
- the cost of maintaining a stable CLI contract exceeds the value of agent operation.

Even then, keeping authoritative rules out of frontend components remains useful.

## Note

HCA is an architecture pattern, not a complete security model or framework implementation.

The exact authorization system, audit retention, transaction boundaries, privacy requirements, CLI library, web stack, and deployment model depend on the application. High-risk domains require their own threat model, compliance review, and operational controls.

The pattern is the important part:

> Put capabilities in one headless core. Give agents and humans a stable CLI. Keep APIs and GUIs thin. Gate and audit every consequential write.
