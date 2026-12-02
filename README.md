# Linux SSH Login Investigation

Investigating SSH authentication logs to find repeated failed logins, check for successful logins afterward, and build an evidence-based timeline, using only `grep`, `awk`, `sort`, `uniq`.

> **Data notice:** `data/auth_sample.log` is **simulated**, generated for this project. All IPs are RFC 5737 documentation addresses; usernames and hostname are fictional. No real systems or people are involved.

## Repository structure
```
linux-ssh-investigation/
├── README.md
├── data/
│   └── auth_sample.log        # simulated, sanitized OpenSSH auth log
├── screenshots/               # add your terminal screenshots here
└── report/
    ├── incident_report.md     # full report + recommendations
    ├── timeline.md            # timeline table
    ├── failed_password.txt    # output of grep 'Failed password'
    ├── accepted_logins.txt    # output of grep 'Accepted '
    ├── top_source_ips.txt     # failures per source IP
    └── ip_detail.txt          # first/last/count/users per IP
```

## Commands used
```bash
# 1. Inspect without modifying
head -n 20 data/auth_sample.log

# 2. Failed SSH attempts
grep 'Failed password' data/auth_sample.log

# 3. Failures per source IP (field $(NF-3) = IP in "from <IP> port <N> ssh2")
grep 'Failed password' data/auth_sample.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr

# 4. Successful logins
grep 'Accepted ' data/auth_sample.log

# 5. Failures per minute for one IP (time-window check)
grep 'Failed password' data/auth_sample.log | grep ' 203.0.113.45 ' | awk '{print $1,$2,substr($3,1,5)}' | uniq -c

# 6. Follow one IP / account end to end
grep ' 198.51.100.23 ' data/auth_sample.log
```
Always validate the `awk` field position against the original lines; formats can differ.

## Top source summary
| Failures | Source IP | Accounts |
|---:|---|---|
| 48 | 203.0.113.45 | 8 usernames (admin, oracle, pi, postgres, root, test, ubuntu, user) |
| 22 | 198.51.100.23 | deploy |
| 3 | 192.0.2.10 | alice |
| 2 | 203.0.113.99 | guest |
| 2 | 198.51.100.200 | guest |

## Key findings (short)
- **203.0.113.45:** 48 failures in ~6 min across 8 usernames, no success → *potential brute-force pattern*, no compromise seen.
- **198.51.100.23:** 22 failures on `deploy` in ~3.7 min, then an **Accepted password** 9 s later → *potential brute-force with successful login*; verify.
- **192.0.2.10 (alice):** 3 failures then success within 26 s → likely typo.
- Others: low-volume noise.

Full detail: [`report/incident_report.md`](report/incident_report.md) · Timeline: [`report/timeline.md`](report/timeline.md)

## Recommendations
MFA, key-based SSH auth (disable passwords), no root login, restrict SSH exposure (firewall/VPN), fail2ban / `MaxAuthTries`, alert on repeated failures and on success after a failure burst.

## Limitations
Simulated data, single host, no GeoIP/threat intel, no post-login evidence. See the report.
