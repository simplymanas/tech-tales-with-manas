# Tech Tales with Manas
## Episode #02 — The Circuit Breaker Hero
**Publication date:** 8 December 2026  
**Series:** Tech Tales with Manas  
**Handle:** @simplymanas

---

## Comic brief

**Format:** Instagram portrait, 4:5, 1080 × 1350 px. Compose natively at this size; never crop the finished comic to force the aspect ratio. Keep all panels, lettering, header and footer inside generous safe margins.

**Character:** Mr. Techie is a fictional, ordinary software engineer wearing glasses and everyday casual clothes (plain shirt and jeans). He is at his desk with a laptop. He is not a superhero: no costume, cape, mask or superpowers. Do not model him on the creator or any real person. The “hero” is the circuit-breaker pattern.

### Six-panel story

1. **The struggling service.** Mr. Techie’s application calls an inventory service. The service slows down and begins failing, while incoming requests continue. Threads and connections start waiting.  
   Dialogue: “The inventory service is struggling… but we keep sending it more work!”

2. **The chain reaction.** Show callers queuing behind the unhealthy dependency. Waiting consumes resources and can spread the failure to otherwise healthy parts of the application.  
   Dialogue: “If we keep calling it, our service could fail too.”

3. **Meet the circuit breaker.** Show a small software component between the caller and the inventory service. It monitors outcomes and opens when a configured failure threshold is reached.  
   Dialogue: “Let’s give this dependency a circuit breaker.”

4. **CLOSED — normal operation.** Calls flow through to the dependency while outcomes are monitored. When the configured failure threshold is reached in the chosen window, the breaker trips open.  
   Label: “CLOSED: calls are allowed.”

5. **OPEN, then HALF-OPEN.** In OPEN, calls are rejected quickly or handled with a controlled fallback; the dependency is not invoked. After a configured wait, HALF-OPEN permits a limited number of trial calls. Successful trials close the breaker; failures reopen it.  
   Labels: “OPEN: fail fast” and “HALF-OPEN: test recovery carefully.”

6. **The takeaway.** Show the application remaining responsive while the dependency recovers. Include the state flow: `CLOSED → OPEN → HALF-OPEN → CLOSED`. Add: “A circuit breaker does not repair the service. It limits repeated calls and helps contain cascading failures.”  
   Dialogue: “Stop calling a service that needs time to recover.”

### Accuracy checks
- CLOSED is the normal state: requests pass through and outcomes are monitored.
- OPEN short-circuits calls without invoking the dependency.
- HALF-OPEN allows a limited number of trial calls to assess recovery.
- A successful test returns the breaker to CLOSED; continued failure returns it to OPEN.
- A timeout bounds waiting. A retry attempts an operation again. A circuit breaker suppresses calls to a dependency that is currently failing. They solve different problems.
- Thresholds, rolling windows, trial-call counts and reset delays are implementation/configuration choices; do not imply one universal setting.
- Do not claim a circuit breaker prevents every outage or fixes the failing service.

### Artwork layout rules
- Top header, in this order: **Tech Tales with Manas | Episode #02 | The Circuit Breaker Hero | 8 December 2026**
- Use short speech bubbles and labels readable on a phone.
- Keep Mr. Techie visually consistent in all panels: glasses and casual clothes.
- No superhero costume, cape, mask, powers or creator likeness.
- Bottom footer: **@simplymanas**
- Keep header and footer inside the safe area.

---

## Instagram caption

🚦 What happens when a service keeps failing, but everyone keeps calling it?

That’s how one struggling dependency can put pressure on an otherwise healthy application.

Meet the **Circuit Breaker** — a design pattern that helps contain the damage.

It has three states:

🔒 **CLOSED:** Calls flow normally while outcomes are monitored.  
⛔ **OPEN:** Calls are stopped for a while, giving the failing service room to recover.  
🧪 **HALF-OPEN:** A limited number of trial calls check whether the service is healthy again.

If the trial succeeds, the breaker closes. If it fails, the breaker opens again.

One important distinction:
A timeout limits how long we wait. A retry tries an operation again. A circuit breaker stops repeatedly calling a dependency that is already struggling.

It does not fix the service. It helps prevent one failure from becoming many.

**Protect the caller. Give the dependency room to recover.**

Tech Tales with Manas | Real-life technology, explained through comics.

@simplymanas

## Hashtags

#TechTalesWithManas #CircuitBreaker #Microservices #DistributedSystems #SystemDesign #SoftwareEngineering #BackendEngineering #Resilience #FaultTolerance #DesignPatterns #APIs #MrTechie #SimplyManas

---

## GitHub publishing notes

- **Markdown path:** `episodes/episode-002-the-circuit-breaker-hero.md`
- **Artwork path:** `assets/episode-002-the-circuit-breaker-hero.jpg`
- **Suggested commit:** `Add Tech Tales Episode 02 package`

This package is ready for the repository. No GitHub files or Instagram content have been created, changed or published during this preparation.
