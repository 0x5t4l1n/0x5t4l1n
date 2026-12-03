<p align="center">
  <img src="./assets/alpineflow.svg" width="100%" alt="Animated alpine landscape"/>
</p>

<h1 align="center">Stalin S · 0x5t4l1n</h1>

<p align="center">
  Security Researcher · AI Engineer · Open-source contributor<br/>
  <a href="https://github.com/OWASP">@OWASP</a> · <a href="https://github.com/ideaboxai">@ideaboxai</a>
</p>

<p align="center">
  <a href="https://w4nn4d13.in"><img src="https://img.shields.io/badge/Website-w4nn4d13.in-4ECDC4?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/stalin-s-a310882a0/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://medium.com/@stali.n"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" /></a>
</p>
<p align="center">
  <a href="https://chat.w4nn4d13.tech"><img src="https://img.shields.io/badge/IRC-0x5t4l1n-7289da?style=for-the-badge&logo=wechat&logoColor=white" /></a>
  <a href="https://aur.archlinux.org/account/5t4l1n"><img src="https://img.shields.io/badge/AUR-5t4l1n-1793d1?style=for-the-badge&logo=arch-linux&logoColor=white" /></a>
  <a href="https://gitlab.archlinux.org/5t4l1n"><img src="https://img.shields.io/badge/GitLab-5t4l1n-orange?style=for-the-badge&logo=gitlab&logoColor=white" /></a>
  <a href="https://forge.fedoraproject.org/5t4l1n"><img src="https://img.shields.io/badge/Fedora_Forge-5t4l1n-51A2DA?style=for-the-badge&logo=fedora&logoColor=white" /></a>
</p>

---

## 🔐 CVEs

Full write-ups live in [0x5t4l1n/CVE](https://github.com/0x5t4l1n/CVE).

### Discovered and reported

| CVE | Product | Issue | Severity |
|-----|---------|-------|----------|
| [CVE-2026-9506](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-9506.md) | Webkul Bagisto | Path traversal | High (8.7) |
| [CVE-2026-19412](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-19412.md) | CP Plus CP-XR-DE21-S router | Hardcoded credentials | High |
| [CVE-2026-29905](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-29905.md) | Kirby CMS | Persistent DoS via malformed image upload | Medium |
| [CVE-2026-41037](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-41037.md) | Quantum Networks router | Missing rate limiting | High (8.7) |
| [CVE-2026-41039](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-41039.md) | Quantum Networks router | Information disclosure | High (8.7) |
| [CVE-2026-42290](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-42290.md) | protobufjs | `pbts` command injection via unsanitized file paths | High |
| [CVE-2026-45152](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-45152.md) | uniget | Command injection via unsafe `tool.Check` execution | High |
| [CVE-2026-55061](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-55061.md) | uniget CLI | Command injection via the `EDITOR` environment variable | Moderate |
| [CVE-2026-55062](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-55062.md) | uniget CLI | Path traversal via hook filename | Moderate |
| [CVE-2026-59924](https://github.com/0x5t4l1n/CVE/blob/main/reported/CVE-2026-59924.md) | Mistune | Arbitrary file read via path traversal | Medium (5.9) |

### Fixed by me

| CVE | Product | Issue | Severity |
|-----|---------|-------|----------|
| [CVE-2026-32138](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-32138.md) | Nexulean website | API key exposure | High |
| [CVE-2026-41575](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-41575.md) | IP Reputation Checker | DOM-based XSS | Moderate |
| [CVE-2026-41900](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-41900.md) | OpenLearnX | RCE via sandbox escape | High |
| [CVE-2026-44720](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-44720.md) | OpenLearnX | Authentication bypass, JWT signature verification disabled | Moderate |
| [CVE-2026-48097](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-48097.md) | NexTOR IP Changer | PATH injection leading to arbitrary command execution | High |
| [CVE-2026-48098](https://github.com/0x5t4l1n/CVE/blob/main/patches/CVE-2026-48098.md) | NexTOR IP Changer | Unsafe use of `sudo` and `shell=True` | High |

---

## 🚀 Merged pull requests in major projects

Merged upstream into well-known projects and organizations, ordered by project size.

| Project | Stars | Merged PR | What changed |
|---------|------:|-----------|--------------|
| [**Kestra**](https://github.com/kestra-io/kestra) | 30k | [#21418](https://github.com/kestra-io/kestra/pull/21418) | Stop pagination resetting to page 1 in embed mode |
| [**Bagisto**](https://github.com/bagisto/bagisto) | 28k | [#11463](https://github.com/bagisto/bagisto/pull/11463) | Show a notice with a link when no tax rates exist on the Tax Category form |
| [**osquery**](https://github.com/osquery/osquery) | 23k | [#9193](https://github.com/osquery/osquery/pull/9193) | Test server now acknowledges carve block requests |
| [**OpenTelemetry Collector Contrib**](https://github.com/open-telemetry/opentelemetry-collector-contrib) (CNCF) | 5k | [#51955](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51955) | `dockerstats` receiver: keep `=` in container env var values |
| [**Subsurface**](https://github.com/subsurface/subsurface) | 3k | [#5036](https://github.com/subsurface/subsurface/pull/5036) | Remember dive list column order between sessions |
| [**Beanie**](https://github.com/BeanieODM/beanie) | 2.7k | [#1345](https://github.com/BeanieODM/beanie/pull/1345) | `Not` accepts `bool` in expression type hints like the other logical operators |
| [**OWASP pytm**](https://github.com/OWASP/pytm) | 1.2k | [#370](https://github.com/OWASP/pytm/pull/370) | Describe controls and explain model properties |
| [**tox-dev/platformdirs**](https://github.com/tox-dev/platformdirs) | 1k | [#643](https://github.com/tox-dev/platformdirs/pull/643) | Pin relative isolation roots in the testing helpers |
| [**tox-dev/filelock**](https://github.com/tox-dev/filelock) | 1k | [#878](https://github.com/tox-dev/filelock/pull/878) | Skip `mkdir` on a nested acquire |
| [**OWASP cve-lite-cli**](https://github.com/OWASP/cve-lite-cli) | 800 | [#1351](https://github.com/OWASP/cve-lite-cli/pull/1351) | Test coverage for prereleases in wildcard and union ranges |
| [**AMD ROCm**](https://github.com/ROCm/rocm-systems) | 580 | [#13671](https://github.com/ROCm/rocm-systems/pull/13671) | `rocm-smi-lib`: keep valid CU occupancy on mixed-GPU hosts |
| [**Uber**](https://github.com/uber/grafana-dash-gen) `grafana-dash-gen` | 530 | [#146](https://github.com/uber/grafana-dash-gen/pull/146) · [#147](https://github.com/uber/grafana-dash-gen/pull/147) · [#148](https://github.com/uber/grafana-dash-gen/pull/148) | Default time range in alert `onQuery`, chained graph targets, `ExternalLink` options |
| [**Uber**](https://github.com/uber/geojson2h3) `geojson2h3` | 250 | [#53](https://github.com/uber/geojson2h3/pull/53) | Honor `ensureOutput` for FeatureCollections |
| [**Kubernetes SIGs**](https://github.com/kubernetes-sigs/inference-perf) `inference-perf` | 280 | [#692](https://github.com/kubernetes-sigs/inference-perf/pull/692) | Return after each `yield from` branch in `get_data` |
| [**jDocMunch MCP**](https://github.com/jgravelle/jdocmunch-mcp) | 200 | [#212](https://github.com/jgravelle/jdocmunch-mcp/pull/212) | Harden `is_secret_file` with common credential files the denylist missed |
| [**mloda**](https://github.com/mloda-ai/mloda) | 100 | [#1143](https://github.com/mloda-ai/mloda/pull/1143) | Stop `get_required_join_uuids` creating ghost keys on lookup |
| [**kmscon/libtsm**](https://github.com/kmscon/libtsm) | 35 | [#72](https://github.com/kmscon/libtsm/pull/72) | Add missing NULL checks and `SHL_EXPORT`, fix an out-of-bounds read |
| [**Salesforce**](https://github.com/salesforce/evalon) `evalon` | — | [#17](https://github.com/salesforce/evalon/pull/17) | Rename `tool_trace` to `tool_interactions` in the Python example |

Every merged PR: [`is:pr author:0x5t4l1n is:merged`](https://github.com/search?q=is%3Apr+author%3A0x5t4l1n+is%3Amerged+-user%3A0x5t4l1n&type=pullrequests)

---

## 🛠️ What I work on

- **Security research:** CVE discovery, bug bounty, threat modeling ([HackerOne](https://hackerone.com/) · [Bugcrowd](https://www.bugcrowd.com/))
- **AI engineering:** LLM agents, MCP tooling, evaluation
- **Linux packaging:** Arch (AUR), Fedora, Nix

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=0x5t4l1n&theme=merko&include_all_commits=true&count_private=true" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=0x5t4l1n&theme=merko" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=0x5t4l1n&theme=merko&layout=compact" />
</p>

---

<p align="center">
  <a href="https://buymeacoffee.com/stalin143"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" /></a>
  <a href="https://paypal.me/stalinS143"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" /></a>
</p>
