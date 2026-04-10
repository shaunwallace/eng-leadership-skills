# Test: Production Outage Post-Mortem (Multi-Team Contributing Factors)

## Scenario

Write a full post-mortem for a production outage caused by multiple
contributing factors spanning two teams, with a detection gap that
extended the impact window.

## Sample Input

```
I need to write a post-mortem for an incident that happened last Tuesday.

What happened:
Our checkout service went down for 47 minutes during peak hours
(11:15am-12:02pm EST). Customers saw 500 errors when trying to complete
purchases. About 2,300 transactions failed during the window.

Timeline as best I know it:
- 10:45am: Platform team deployed a config change to increase the
  connection pool size on the payments database from 50 to 200.
  This was a routine change that had been in the backlog for weeks.
- 11:15am: Checkout service started returning intermittent 500s.
  Error rate climbed from baseline 0.1% to ~35% over 10 minutes.
- 11:38am: Customer support Slack channel got noisy. On-call engineer
  (from checkout team) was paged by support, not by alerts.
- 11:42am: On-call identified the 500s were coming from database
  connection timeouts.
- 11:48am: On-call tried restarting the checkout service pods.
  Brief improvement, then errors returned within 2 minutes.
- 11:53am: Platform engineer (not on-call, saw the Slack thread)
  mentioned the connection pool change from that morning. Checkout
  on-call hadn't been aware of it.
- 11:56am: Rolled back the connection pool config to 50.
- 12:02pm: Error rates returned to baseline. All-clear at 12:15pm
  after monitoring.

What we think went wrong:
- The connection pool increase caused the payments database to hit its
  max_connections limit (250). The checkout service's connections were
  getting rejected because the platform service was consuming most of
  the available connections.
- Our alerting is set up on HTTP error rates but the threshold was 40%
  (set high to avoid false positives after a noisy period 3 months ago).
  The error rate plateaued at ~35%, just under the threshold.
- There was no cross-team notification process for config changes that
  affect shared infrastructure.

Context:
- I'm the engineering manager for the checkout team
- We have 4 teams sharing the payments database
- We've been talking about splitting the database for a while but
  haven't prioritised it
- Our on-call runbook for checkout doesn't mention database connection
  limits
```

## Expected Output Characteristics

The skill should produce a post-mortem with these qualities:

1. **Incident Summary** should clearly state: 47-minute checkout outage
   during peak hours, ~2,300 failed transactions, caused by connection
   pool exhaustion on a shared database after a config change by another
   team. Should include severity assessment (likely SEV-2 given revenue
   impact and duration).

2. **Timeline** should be clean and chronological with UTC or noted
   timezone. Should explicitly flag the 23-minute detection gap
   (11:15 to 11:38) and note that detection came from customer support,
   not monitoring. Should distinguish between mitigation (11:56 rollback)
   and all-clear (12:15).

3. **Contributing Factors** should identify at least these, clearly
   separated as trigger vs enabling conditions vs amplifiers:
   - **Trigger**: Connection pool config increase (from 50 to 200)
     consuming available database connections
   - **Enabling condition**: Shared database with a hard
     max_connections limit that no team was monitoring relative to
     aggregate usage
   - **Enabling condition**: No cross-team notification process for
     infra config changes
   - **Amplifier**: Alert threshold set at 40% after a previous noisy
     period — tuned to suppress false positives at the cost of missing
     real incidents
   - **Amplifier**: On-call runbook didn't cover database connection
     exhaustion scenarios
   - **Amplifier**: On-call engineer had no visibility into the
     platform team's changes

4. **Detection Analysis** should specifically call out that the alert
   threshold being just above the actual error rate is a near-miss
   within the incident — the alerting system almost worked but was
   miscalibrated. Should note the irony that the threshold was raised
   to reduce noise, which then hid a real signal.

5. **Response Analysis** should acknowledge what went well (quick
   diagnosis once the right information surfaced, platform engineer
   self-selecting in) and what slowed things down (lack of
   cross-team visibility, restart-first instinct before diagnosing).

6. **Action Items** should be specific, owned, prioritised, and
   categorised. Should include detection improvements (alert threshold
   review, connection pool monitoring), response improvements (runbook
   update, cross-team change visibility), and prevention (database
   connection monitoring against shared limits). Should NOT include
   vague items like "improve communication between teams."

7. **Lessons Learned** should surface the systemic pattern: shared
   infrastructure without shared observability creates hidden coupling
   where one team's routine change can break another team's service.
   Could reference the deferred database split as a longer-term
   contributing factor.

8. The post-mortem should NOT contain:
   - Blame toward the platform engineer who made the config change
     (it was a routine, reasonable action)
   - "Root cause" language — should use "contributing factors"
   - Vague action items like "be more careful with config changes"
   - Hindsight bias ("they should have known the connection pool
     change would cause issues")
   - The detection gap described without analysis of why it happened
