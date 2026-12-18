# Website monitoring

The morning SITE-OPS REPORT is the main daily check. GitHub runs the five-minute uptime schedule irregularly and may delay or skip checks.

| Workflow | Schedule | What it reports |
| --- | --- | --- |
| Uptime check | Every five minutes as scheduled | Retries failed homepage checks after 30 seconds. Two failures open a DOWN issue. If all six sites fail twice, one MONITOR issue covers the run. |
| Sitemap link check | Mondays at 6:30 a.m. Central | Checks URLs in each sitemap, including child sitemaps. Opens an issue when it finds problems. |
| SSL and security headers | Mondays at 7:00 a.m. Central | Checks certificate expiry and response headers. Opens an issue for certificates with fewer than 21 days left or a missing header. |

Each run summary includes the runner IP and both status codes. Failed probes include curl errors and response headers when available. A successful check closes the site's DOWN issue. All six sites must return 200 to close a MONITOR issue.

To test alerts, run Uptime check manually with `simulate_failure` enabled. This replaces the SilverPlanner URL with `https://does-not-exist.invalid/` for that run. Run it again with the option off to check recovery.

Lighthouse scores in [lighthouse/latest.json](lighthouse/latest.json) come only from the Monday Chrome audit on Scott's computer.
