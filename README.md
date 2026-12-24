# Hi, I'm Ron 👋

Application Security Engineer with a strong background in Java backend development.
I moved from building backend systems, including for a cyber-deception platform,
into application security, where I also served as Security Champion for
development teams.

What I care about: making security findings useful for the people who have to fix them.

### Current project

**[fix-first](https://github.com/ronkatz72/fix-first)**: a command-line tool and GitHub Action
that merges SARIF results from security scanners (Semgrep, CodeQL, Checkmarx One, Trivy,
OSV-Scanner, Grype, Checkov, Gitleaks), merges duplicate reports across tools, and ranks the
findings by real-world exploitation, using CISA KEV and EPSS. Findings are labelled with
their OWASP Top 10:2025 category. Releases are signed and reproducible: anyone can rebuild
them from the tag and get the same jar. Java 21, runs in CI.

See it live in **[fix-first-vulnerable-demo](https://github.com/ronkatz72/fix-first-vulnerable-demo)**:
deliberately vulnerable code scanned on every push, with fix-first's ranked findings shown
as GitHub code scanning alerts.

[**kev-lookback**](https://github.com/ronkatz72/kev-lookback): a small Python analysis of how well EPSS flagged CVEs before CISA added them to the KEV catalog, and how much work each score threshold would have created. Work in progress.

Based in the Netherlands · [LinkedIn](https://www.linkedin.com/in/ron-katz-bab144401)
