---
name: abstraction-loop
description: Manual-only skill for helping AI make reliable progress through messy business rules, one proven step at a time. Use only when the user explicitly invokes `abstraction-loop` or `/abstraction-loop`, especially when a business flow has too many rules, exceptions, and hidden assumptions for the agent to safely change by intuition; do not auto-trigger from ordinary cleanup, simple refactors, or straightforward bugs.
---

# DeepLoop

DeepLoop is for extreme business complexity: the places where ordinary refactoring, naming cleanup, or quick bug fixing is not enough. It improves a codebase through repeated loops: understand, clarify the business logic and abstraction, choose an observation method, implement the clarified abstraction, verify through a debug loop, then reflect.

Use this skill only when manually invoked. The goal is not tidiness; the goal is to make complex business logic easier for humans and AI agents to understand by moving complexity behind high-leverage abstractions with complete names.

## Core Beliefs

- **Abstract for intent, not shape.** Read until the business intention is visible, then introduce abstractions that name that intention.
- **Explain before changing.** Before editing files, describe the current business logic, algorithmic strategy, and key abstractions without code syntax.
- **Clarification is a gate.** Do not implement until the abstraction name, boundary, owned rules, outside responsibilities, caller promise, observation method, debug loop, and test surface are explicit.
- **Observability precedes confidence.** Find a reasonable way to observe the behavior before relying on a refactor. A fast, sharp signal beats a broad, vague check.
- **Land the clarified abstraction.** Once a coherent abstraction is understood, implement it fully enough that the current loop leaves the codebase simpler.
- **One loop, one primary abstraction.** Land the clarified abstraction across the files and call sites it needs, but do not expand into incidental cleanup or a second abstraction.
- **Complexity belongs inside abstractions.** Callers should not remember ordering rules, hidden invariants, edge-case branches, or configuration rituals.
- **Boundaries come from concepts.** Do not trust current files, classes, services, or helpers as natural boundaries. Find the concept first; let structure follow.
- **Complete names beat short names.** Prefer precise English names over compressed names. If a name becomes long because the concept is subtle, keep it complete and add a short semantic comment.
- **Refactoring must pay rent.** Each abstraction should reduce caller knowledge, concentrate change, or make tests more direct.

## Refactoring Loop

Complete these five steps before starting another loop.

### 1. Understand

Read the relevant code, tests, domain docs, and ADRs if they exist. Identify:

- Named business concepts already present in the codebase.
- Unnamed concepts implied by repeated branches, parameter bundles, lifecycle states, validation rules, or duplicated call sequences.
- Rules, invariants, ordering constraints, and error modes callers currently need to remember.
- Existing public paths that can characterize behavior in tests.

Good candidates include condition clusters that represent one decision, parameter groups that represent one domain concept, mandatory call sequences, duplicated logic, shallow helpers, and pure functions that make tests easy while leaving real behavior scattered at call sites.

### 2. Clarify the business logic and abstraction

Before writing or editing code, send a concise ordinary-language explanation. Do not use code snippets, pseudocode, type names as a substitute for meaning, or implementation jargon.

Cover:

- **Current business logic** - what the system is trying to decide, calculate, validate, transform, or coordinate.
- **Algorithmic strategy** - the plain sequence of decisions, grouping, ordering, filtering, retries, fallbacks, or state transitions currently used.
- **Key abstractions involved** - the domain concepts, policies, decisions, states, plans, results, or adapters that matter.
- **Refactor target** - the abstraction that will be landed in this loop.

Then pass the abstraction clarification gate. Make these explicit before editing:

- **Proposed abstraction name** - the complete English name for the concept being landed.
- **Inside the boundary** - the rules, invariants, lifecycle, state transitions, error modes, and decisions the abstraction owns.
- **Outside the boundary** - caller choices, transport, persistence, UI, unrelated policies, and adapters that should remain outside.
- **Caller promise** - what callers should be able to rely on without knowing the internals.
- **Knowledge removed** - what callers no longer need to remember after this abstraction exists.
- **Observation method** - the best available way to see whether the behavior is correct: focused test, characterization test, CLI harness, HTTP/curl script, UI automation, replayed trace, targeted temporary log, metric, or debugger/REPL probe.
- **Debug loop** - the exact repeatable loop used to validate the change: setup, trigger, observation, expected signal, and cleanup.
- **Test surface** - the behavior that will prove the boundary is right.
- **This loop will not** - the nearby cleanup, second abstraction, or unrelated behavior that will stay out of scope.

Proceed to code only after this gate is clear. If any item is fuzzy, keep reading or ask a targeted question. If the user corrects the explanation, update the understanding before editing. If one coherent abstraction spans several files or call sites, land that whole abstraction in this loop.

Use this mini-template when the work is complex:

```md
Current behavior:
Algorithmic strategy:
Proposed abstraction:
Inside boundary:
Outside boundary:
Caller promise:
Knowledge removed:
Observation method:
Debug loop:
Test surface:
This loop will not:
```

### 3. Implement the abstraction

Make the clarified abstraction real in code. Do not start this step until the abstraction clarification gate has been completed. This can be a small edit or a broader landing if the concept is already understood clearly enough. Keep the implementation centered on one primary abstraction; record adjacent opportunities for a later loop instead of folding them into this one.

Deepen the abstraction by moving rules behind it:

- Pull related data into a named value, type, object, or module when the data has shared invariants.
- Replace repeated branch clusters with a named decision, policy, plan, or result type.
- Move lifecycle ordering into a module that exposes the business action, not the mechanical sequence.
- Keep IO adapters at the edge after the business concept has been named.
- Delete or inline shallow pass-through helpers when they do not concentrate knowledge.

Define the abstraction boundary before moving code. State what belongs inside because it shares one concept, invariant, lifecycle, or reason to change. State what must stay outside because it is a caller choice, transport concern, persistence detail, UI detail, or unrelated policy. A good boundary hides rules while exposing intent; a bad boundary forces callers to keep understanding the internals.

Use complete semantic English names. Prefer `EligibleSubscriptionRenewalWindow`, `CalculateInvoiceLineItemsForUsagePeriod`, or `RejectedOrderFulfillmentDecision` over vague names like `Window`, `processItems`, or `result`. Do not shorten a precise name only because it is long or sentence-like. Use comments only for semantics that do not fit in the name:

```ts
// Represents an order that has passed payment authorization but has not yet reserved inventory.
type PaymentAuthorizedOrderAwaitingInventoryReservation = ...
```

Avoid generic `Manager`, `Helper`, `Util`, `Handler`, or `Service` abstractions unless those words already carry precise local meaning. Avoid moving code into a new file without reducing what callers must know. Avoid one-adapter interfaces unless the seam is already needed for testing, external IO, or a near-term second implementation.

After editing, re-read call sites. The change succeeded only if callers now know less while expressing more intent.

### 4. Verify with the debug loop

Run the debug loop before and after the change when practical. The loop should be repeatable by the agent and should observe the behavior promised by the abstraction. Prefer, in order: focused tests, characterization tests, a small harness or CLI fixture, HTTP/curl against the relevant path, UI automation, replayed traces, debugger/REPL probes, then targeted temporary logs. Use logs as probes with clear prefixes and remove them before finishing.

If behavior is risky and untested, add characterization tests through the existing public path before reshaping internals. Prefer testing the abstraction's interface over testing private helper fragments.

Tests should clarify the abstraction boundary. Exercise the abstraction through the behavior it promises to callers, not through its internal steps. Cover the rules, invariants, lifecycle, and error modes that belong inside the boundary. Keep caller choices, transport, persistence, UI, and unrelated policies outside the test surface unless they are adapters needed to drive the behavior.

Iterate on the loop if the signal is too weak: make it faster, narrower, more deterministic, or closer to the abstraction boundary. Do not treat a vague pass as proof. Also check that no unrelated user changes were reverted, call sites are simpler and more semantic, hidden ordering or branching knowledge was removed from callers, and dead shallow modules were deleted when the new abstraction made them unnecessary.

### 5. Reflect

Before ending the turn or starting another loop, reflect briefly:

- Did the abstraction hide real complexity or merely move code?
- What caller knowledge disappeared?
- Which complete names clarified intent, and which names still feel fuzzy?
- What tests now characterize the business behavior better?
- What observation method and debug loop proved the behavior?
- What did this loop intentionally not change?
- What is the next abstraction candidate, if another loop is warranted?

## Final Response

Summarize the plain-language understanding, the abstraction introduced or deepened, the complexity now hidden behind it, the complete names chosen, the observation method and debug loop used, the verification performed, and the reflection on whether the loop simplified the code.
