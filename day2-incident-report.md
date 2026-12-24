# Incident Report: Possible Successful Brute Force on `admin`

> **Practice exercise.** All data below is made up for learning. It is not from a real system.

**Analyst:** Aneeqa
**Event date in scenario:** 28/12/2026
**Verdict:** Suspicious, escalate immediately

## Summary

25 failed logins on the `admin` account were followed by a successful login from the same IP address.

## Evidence

| Time | Event ID | Result | Account | Source IP |
|---|---|---|---|---|
| 02:47:13 to 02:48:10 | 4625 | 25 failures | admin | 203.0.113.45 |
| 02:48:15 | 4624 | 1 success | admin | 203.0.113.45 |

Sample failed event: Logon Type 3 (network), Sub Status `0xC000006A` (wrong password).

## Analysis

- Many failures in about one minute suggest automated password guessing.
- A success right afterwards suggests the password may have been guessed.
- The time (about 2:47 AM) is not proof on its own. It must be compared with the user's normal hours.

## Recommended actions

1. Escalate to a senior analyst.
2. Disable or reset the `admin` account and end its active sessions.
3. Block 203.0.113.45 on the firewall.

## Next checks

- What did `admin` do after 02:48:15?
- Did the same IP try other accounts or machines?
- Has `admin` ever logged in from this IP before?

## What I learned

How to read Event IDs 4624 and 4625, Logon Types and Sub Status codes, and how to decide whether an alert needs escalation.
