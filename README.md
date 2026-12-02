# Linux SSH Login Investigation

I wanted to practice what a SOC analyst actually does with auth logs: find repeated failed SSH logins, see whether any of them were followed by a successful login, and tell the story in a timeline. This repo is my write-up, using only `grep`, `awk`, `sort` and `uniq`.

**About the data:** the log in `data/auth_sample.log` is **simulated**. I used a generated sample so I could practise safely, and all IPs are from the reserved documentation ranges (192.0.2.x, 198.51.100.x, 203.0.113.x). Nothing here comes from a real system.

**About AI help:** I used an AI assistant to help draft the sample log and the first version of the report. I ran the commands myself, checked the output against the raw log lines, and edited the findings.

## What's in the repo
```
data/auth_sample.log      simulated OpenSSH auth log (131 lines)
report/incident_report.md full write-up and recommendations
report/timeline.md        timeline table
report/*.txt              saved output of the commands below
screenshots/              my terminal runs
```

## Commands I used
```bash
head -n 20 data/auth_sample.log                      # look at the format first, don't modify anything
grep 'Failed password' data/auth_sample.log          # all failed password attempts (77)
grep 'Accepted ' data/auth_sample.log                # all successful logins (6)

# failures per source IP
grep 'Failed password' data/auth_sample.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr

# failures per minute for one IP (to check how fast the attempts were)
grep 'Failed password' data/auth_sample.log | grep ' 203.0.113.45 ' | awk '{print $1,$2,substr($3,1,5)}' | uniq -c
```
One thing I double-checked: `$(NF-3)` only gives the IP when the line ends with `from <IP> port <N> ssh2`. I verified that on the "invalid user" lines too before trusting the counts.

## What I found
| Failures | Source IP | Accounts tried | What I think it is |
|---:|---|---|---|
| 48 | 203.0.113.45 | 8 usernames (admin, root, oracle...) | Automated guessing, about 8 attempts a minute for ~6 minutes. No successful login from this IP. |
| 22 | 198.51.100.23 | deploy | Repeated guessing on one real account, then **a successful login 9 seconds after the last failure.** Needs to be checked. |
| 3 | 192.0.2.10 | alice | Probably a typo. Success came right after. |
| 2 + 2 | two other IPs | guest | Too few attempts to call a pattern. |

The case that worries me most is `deploy`: the account, the source IP and the timing all line up, so a successful password guess is plausible. The log alone can't prove it, though, so in the report I treat it as "verify this first" rather than "confirmed breach". I only use the term *potential brute-force pattern* where the rate and context support it.

## Recommendations (short version)
Disable password logins and use SSH keys, add MFA where passwords must stay, turn off root login, limit who can reach SSH (firewall/VPN), rate-limit or auto-ban repeated failures (fail2ban, `MaxAuthTries`), and alert when a success follows a burst of failures.

## Limitations
Simulated data, one host, no year in the timestamps, no GeoIP or threat-intel lookups, and no post-login evidence (shell history, sudo logs), so I can't confirm what happened after the `deploy` login.

## What I'd do next
Repeat this on logs from my own Linux VM and compare how real traffic looks against the sample.

Full details: [report/incident_report.md](report/incident_report.md) and [report/timeline.md](report/timeline.md)
