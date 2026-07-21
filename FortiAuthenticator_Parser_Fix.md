# FortiAuthenticator Parser — Source IP Mapping Fix

Platform: FortiSIEM
Date: 2026-06-24


## Background

The FortiAuthenticator parser extracts fields from raw syslog events and maps them into normalized FortiSIEM attributes. Two of the relevant raw fields are:

- **`nas`** — the IP of the internal device/server that handled the request (NAS, RADIUS/LDAP relay, etc.). Usually a **private** IP, since it's internal infrastructure.
- **`userip`** — the IP of the actual end user who initiated the action. Often a **public** IP, since the person may be authenticating remotely over the internet.

Both can appear in the same event — `nas` describes *what internal device processed it*, `userip` describes *who actually did it*. It's normal for one to be private and the other public; they're two different actors in the same transaction.

## The Problem

The parser originally mapped `nas` directly into the `srcIpAddr` attribute for every event, unconditionally:

```
nas → srcIpAddr
```

This is correct for most events, but it meant that whenever `userip` was also present, it was being silently discarded — `srcIpAddr` always reflected the internal device, never the actual source/client IP.

## The Fix

The parser now checks every event for a populated `userip` value:

| Condition | `srcIpAddr` | `preNATDestIpAddr` |
|---|---|---|
| `userip` has a real IP value | set from `userip` | set from `nas` (if `nas` also has a value) |
| `userip` is empty or missing | set from `nas` (unchanged behavior) | not set |

This applies across **all event types**, not just authentication events — the decision is based purely on whether `userip` is populated, regardless of message wording or event category.

## Issues Found and Resolved During Development

1. **Empty-value write error.** An intermediate version attempted to write an empty string into `srcIpAddr` whenever `nas` was blank, which FortiSIEM rejected as an invalid attribute write (`Failed to execute node: setEventAttribute`). Fixed by adding existence checks so the parser never writes an attribute from a value that isn't actually present.
2. **Overly narrow initial scope.** An early version of the rule only applied the `userip` → `srcIpAddr` swap when the event message contained a specific authentication-related phrase. Testing against a larger sample of real events showed this missed valid cases. The rule was generalized to apply based solely on the presence of a `userip` value, independent of message content.

## Testing Performed

- Verified behavior against a small set of representative test events covering: authentication failures, admin configuration changes, and administrative logout events.
- Ran a full simulation of the parsing logic against a production export of **6,222 raw log events spanning 19 distinct event types**, confirming:
  - No event format recognition failures.
  - No attribute-write errors.
  - Correct field mapping in all cases where `userip` was present vs. absent.
- Spot-checked individual events across multiple event categories to manually confirm the expected mapping in each case.

## Outcome

`srcIpAddr` now consistently reflects the real source of the action when that information is available (`userip`), while preserving the internal device IP (`nas`) in `preNATDestIpAddr` rather than discarding it. When no `userip` is present, behavior is unchanged from the original parser.
