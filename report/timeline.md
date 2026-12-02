# Event Timeline

Dataset: `data/auth_sample.log` (**simulated**, all IPs are RFC 5737 documentation addresses).
Syslog timestamps carry no year; the sample is treated as Nov 28-30. Times are host-local.

| # | Timestamp | Event type | Username(s) | Source IP | Interpretation |
|---|-----------|-----------|-------------|-----------|----------------|
| 1 | Nov 28 08:41:12-08:41:30 | 3x Failed password | alice | 192.0.2.10 | 3 failures in 18 s. Slow, single user, single source. Looks like a typing mistake. |
| 2 | Nov 28 08:41:38 | Accepted password | alice | 192.0.2.10 | Success 8 s after last failure, same user, same IP. Consistent with a user correcting a typo. **Benign (likely)**. |
| 3 | Nov 28 09:40 / 14:01 | Accepted publickey | bob | 192.0.2.77 | Normal key-based logins. Baseline. |
| 4 | Nov 28 10:47 / 22:12 | Accepted publickey | carol | 192.0.2.88 | Normal key-based logins. Baseline. |
| 5 | Nov 29 03:12:04 | First attempt (Invalid user) | admin | 203.0.113.45 | Start of burst against non-existent accounts. |
| 6 | Nov 29 03:12:04-03:17:59 | 48x Failed password | admin, oracle, pi, postgres, root, test, ubuntu, user | 203.0.113.45 | 48 failures in ~6 min (about 8 per minute, between 7 and 10 in every minute) across 8 usernames, 36 "Invalid user" lines. Username guessing at machine speed. **Potential brute-force pattern.** |
| 7 | Nov 29 03:18:08 | Disconnect: Too many authentication failures | root | 203.0.113.45 | SSH server cut the session. No Accepted line from this IP anywhere in the log. **No compromise visible.** |
| 8 | Nov 29 05:09 / 05:57 | 2x Failed password (invalid user) | guest | 203.0.113.99 | 2 attempts about 48 min apart. Too few to call a pattern; background scanning noise. |
| 9 | Nov 29 16:43 / 17:25 | 2x Failed password (invalid user) | guest | 198.51.100.200 | Same as above. Low volume. |
| 10 | Nov 30 01:30:15-01:33:54 | 22x Failed password | deploy | 198.51.100.23 | 22 failures in 3 min 39 s (about 5-6 per minute) against a single **valid** account. **Potential brute-force / password-guessing pattern.** |
| 11 | Nov 30 01:34:03 | Accepted password | deploy | 198.51.100.23 | Success 9 s after last failure, same account, same source IP. Timestamp, account and source all match the failure burst, so a successful guess is plausible. **High priority: verify.** |
| 12 | Nov 30 01:34:04-01:36:03 | Session opened / closed | deploy | 198.51.100.23 | 2 minute session. Check what ran (bash history, sudo logs, new files, new keys). |

## Failures in a defined time window

| Source IP | Window | Failures | Rate | Success afterwards? |
|-----------|--------|----------|------|---------------------|
| 203.0.113.45 | Nov 29 03:12:04-03:17:59 (about 6 min) | 48 | about 8/min | No |
| 198.51.100.23 | Nov 30 01:30:15-01:33:54 (about 3.7 min) | 22 | about 6/min | **Yes, 01:34:03** |
| 192.0.2.10 | Nov 28 08:41:12-08:41:30 (18 s) | 3 | 10/min | Yes, 08:41:38 (typo-like) |
| 203.0.113.99 | 48 min | 2 | negligible | No |
| 198.51.100.200 | 42 min | 2 | negligible | No |
