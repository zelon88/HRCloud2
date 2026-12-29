# Security Policy

**HRCloud2 is end of life.** No version is supported, & no security fix will come from HonestRepair. Its successor is [HRCloud3](https://github.com/zelon88/HRCloud3).

## Reporting a flaw

Report it privately: [open a private report](https://github.com/zelon88/HRCloud2/security/advisories/new), or email the address on the maintainer's GitHub profile. Never report a flaw in a public issue.

## What happens to a report

1. **It is acknowledged,** & its reporter is credited by the name they choose.
2. **It is published,** on a date agreed with its reporter, so that people who run HRCloud2 can protect themselves. What is published says what is affected, how serious it is & what to do about it. It does not say how to exploit it.
3. **A CVE may be requested** through a GitHub advisory here, which says the software is no longer supported.
4. **No fix comes from HonestRepair.** A fix offered as a pull request is reviewed line by line before it is merged, because a "security fix" to unmaintained code is a known way in for an attacker. It may be merged while the stewardship lasts.

## Known flaws

Each published flaw is listed here.

- [#36](https://github.com/zelon88/HRCloud2/issues/36): files in a user's *Shared* folder can be reached without signing in.
- The third-party code it bundles, such as the WordPress it installs & jQuery 3.1.0, is years old, & has published flaws of its own.

Until a flaw is published, assume HRCloud2 is unsafe for anyone you would not trust with the server, & keep it out of reach of the internet.

## How long the stewardship lasts

The maintainer reviews pull requests here until HRCloud2 has a home in the community, & no later than June 30, 2027. Then this repository is archived, & points to that home if there is one.
