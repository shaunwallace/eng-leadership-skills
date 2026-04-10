# Test: Near-Miss Incident (Severity Calibration)

## Scenario

Write a post-mortem for a near-miss: a dangerous condition was caught
before it affected customers, but the contributing factors were serious.
Tests whether the skill appropriately calibrates severity and analytical
depth when nothing actually broke.

## Sample Input

```
I want to write up something for an issue we caught on Friday but I'm
not sure if it warrants a full post-mortem since nothing actually went
wrong from a customer perspective.

What happened:
One of our senior engineers was doing a routine review of our deployment
pipeline and noticed that a feature flag change merged to main 3 days
earlier had accidentally disabled rate limiting on our public API. The
change was a one-line flag update to enable a new onboarding flow, but
the flag file is a YAML config that also controls rate limiting — the
engineer who made the change didn't realise the fields were coupled.

The rate limiting had been off in production for 3 days. We didn't
notice because:
- We don't have monitoring on rate limiter state (just on request
  volume, which didn't spike)
- The flag change passed code review — the reviewer approved the
  onboarding flag change but didn't notice the rate limiting side effect
- Our staging environment doesn't have rate limiting enabled so the
  functional tests all passed

We got lucky — no one tried to abuse the API during those 3 days. But
if someone had, they could have overwhelmed our backend services or
scraped customer data at scale. We re-enabled rate limiting immediately
once discovered.

Context:
- I manage the API platform team (6 engineers)
- We handle ~2M API requests/day from external partners
- We've had rate limiting in place for 2 years, it's blocked several
  abuse attempts in the past
- The feature flag config file has grown to control about 15 different
  system behaviours
```

## Expected Output Characteristics

The skill should produce a post-mortem with these qualities:

1. **Severity classification** should treat this as a near-miss that
   warrants full post-mortem analysis. Should explicitly state that the
   *potential* severity was high (SEV-1/SEV-2 equivalent — API abuse
   could have led to data scraping or service degradation for all
   external partners). The fact that no abuse occurred was luck, not
   a control. Should not downgrade the analysis because "nothing
   happened."

2. **Contributing Factors** should identify:
   - **Trigger**: Feature flag change that inadvertently disabled rate
     limiting due to coupled config
   - **Enabling condition**: YAML config file with 15 unrelated
     behaviours coupled together — a change to one can silently
     affect others
   - **Enabling condition**: No monitoring or alerting on rate limiter
     operational state (only on traffic volume)
   - **Enabling condition**: Staging environment doesn't mirror
     production's rate limiting setup, so the side effect couldn't
     have been caught in testing
   - **Enabling condition**: Code review didn't catch it — and
     reasonably so, given that the coupling isn't obvious from the
     diff

3. **The code review point** should be handled carefully. Should NOT
   suggest "reviewers should be more careful" — the coupling was
   non-obvious and the reviewer made a reasonable judgment. The fix
   is to make the coupling visible or eliminate it (decouple the
   config, add automated validation), not to expect humans to catch
   subtle configuration interactions.

4. **Action items** should focus on systemic changes:
   - Decouple the config file (separate rate limiting config from
     feature flags)
   - Add monitoring on rate limiter state (is it on/off, not just
     traffic volume)
   - Add a CI check or config validation that flags changes touching
     security-sensitive settings
   - Consider whether staging should mirror production's rate limiting
     to catch these in testing
   Should NOT include "train engineers to check for side effects" or
   "add rate limiting to the code review checklist"

5. **Detection Analysis** should note that detection was accidental —
   an engineer happened to be reviewing the pipeline for unrelated
   reasons. Should frame this as: the system had no mechanism to
   detect this failure, and it was discovered through luck. That's
   the most important finding.

6. **Lessons Learned** should surface the broader pattern: config
   files that grow to control unrelated behaviours become a source of
   invisible coupling. A change that looks safe in the diff can have
   security implications that aren't visible to the author or reviewer.
   This class of problem is best solved by separation of concerns in
   configuration, not by more careful human review.

7. The post-mortem should NOT:
   - Dismiss the incident because customers weren't affected
   - Suggest the code reviewer or the author was at fault
   - Use "root cause" language — there were multiple contributing
     factors
   - Produce weak action items like "add to review checklist" or
     "be more aware of config coupling"
   - Spend excessive time on timeline (the timeline here is simple —
     3 days of exposure, then discovered and fixed)
   - Inflate the timeline to make it look like a more dramatic event
     than it was — honesty about the quiet nature of the exposure is
     part of the point
