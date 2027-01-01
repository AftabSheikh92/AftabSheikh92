<a id="top"></a>

<div align="center">

<!-- HERO BANNER (Dark / Light Adaptive — Clickable to launch 3D WebGL Command Center) -->
<a href="https://aftabsheikh92.github.io/AftabSheikh92/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img src="./assets/banner.svg" alt="Aftab Sheikh — Autonomous Developer Dashboard Banner" width="100%" />
  </picture>
</a>

<br />

<!-- DYNAMIC TYPING SUBTITLE -->
<a href="https://github.com/AftabSheikh92">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=760&height=34&lines=Building+SANU+%E2%80%94+voice-first+AI+for+structured+notes+%26+reminders;B.Tech+CSE+(AI+%26+ML)+%C2%B7+C%2B%2B+Algorithms+%26+Python+Automation;Autonomous+GitHub+Issue-Ops+terminal+%26+cross-repo+changelog;Zero-dependency+Python+telemetry+%C2%B7+Zero+fabricated+metrics" alt="Typing Subtitle" width="100%" />
</a>

<br />

<!-- Profile links -->
<a href="https://aftabsheikh92.github.io/welcome/">
  <img src="https://img.shields.io/badge/🎙️_AI_VOICE_WELCOME_EXPERIENCE_%E2%86%97-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE&labelColor=09090B&color=06B6D4" alt="Launch Interactive AI Voice Welcome Experience" />
</a><br /><br />
<a href="https://aftabsheikh92.github.io/AftabSheikh92/"><img src="./assets/nav/hud.svg" width="32%" alt="3D Dashboard" /></a><a href="https://github.com/AftabSheikh92/AftabSheikh92/issues/new?template=telemetry_ping.md"><img src="./assets/nav/ping.svg" width="32%" alt="Send ping" /></a><a href="https://github.com/AftabSheikh92/AftabSheikh92/issues/new?template=guestbook_sign.md"><img src="./assets/nav/guest.svg" width="32%" alt="Guestbook" /></a><br />
<a href="https://aftabsheikh92.github.io/"><img src="./assets/nav/portfolio.svg" width="32%" alt="Portfolio" /></a><a href="https://aftabsheikh92.github.io/Aftab-Sheikh-CV.pdf"><img src="./assets/nav/cv.svg" width="32%" alt="Résumé" /></a><a href="https://www.linkedin.com/in/aftab-sheikh-15408535b/"><img src="./assets/nav/linkedin.svg" width="32%" alt="LinkedIn" /></a>

<details>
<summary>Explore this profile</summary>

<p align="center">
  <a href="#-flagship">Systems</a> &nbsp;·&nbsp;
  <a href="#-interactive-ops">Issue-Ops</a> &nbsp;·&nbsp;
  <a href="#-telemetry">Stats</a> &nbsp;·&nbsp;
  <a href="#-activity">Activity</a> &nbsp;·&nbsp;
  <a href="#-algorithms">DSA</a> &nbsp;·&nbsp;
  <a href="#-logs">Logs</a> &nbsp;·&nbsp;
  <a href="#-stack">Stack</a> &nbsp;·&nbsp;
  <a href="#-credentials">Credentials</a> &nbsp;·&nbsp;
  <a href="#-usage">Usage</a>
</p>
</details>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

<!-- GITDIAGRAM:START -->
## 🏗️ Architecture

```mermaid
flowchart TD

subgraph group_profile_experience["Profile experience"]
  node_profile_and_3d_telemetry_page["Profile and 3D telemetry page<br/>[index.html]"]
end

subgraph group_telemetry_generation["Telemetry generation"]
  node_telemetry_collector_and_readme_generator["Telemetry collector and README generator<br/>[update_readme.py]"]
  node_cached_statistics[("Cached statistics")]
end

subgraph group_issue_ops["Issue-Ops"]
  node_issue_submission_handler["Issue submission handler"]
  node_interaction_statistics[("Interaction statistics")]
end

node_profile_visitor(("Profile visitor"))
node_github_issues_and_actions{{"GitHub Issues and Actions"}}
node_github_and_leetcode_apis{{"GitHub and LeetCode APIs"}}

node_profile_visitor -->|"explores profile"| node_profile_and_3d_telemetry_page
node_profile_visitor -->|"opens interaction issue"| node_github_issues_and_actions
node_profile_and_3d_telemetry_page -->|"reads telemetry data"| node_cached_statistics
node_github_issues_and_actions -->|"runs issue handler"| node_issue_submission_handler
node_issue_submission_handler -->|"updates interaction statistics"| node_interaction_statistics
node_issue_submission_handler -->|"reads statistics"| node_cached_statistics
node_telemetry_collector_and_readme_generator -->|"fetches profile telemetry"| node_github_and_leetcode_apis
node_telemetry_collector_and_readme_generator -->|"writes generated statistics"| node_cached_statistics
node_telemetry_collector_and_readme_generator -->|"updates profile artifacts"| node_profile_and_3d_telemetry_page

click node_profile_and_3d_telemetry_page "https://github.com/AftabSheikh92/AftabSheikh92/blob/main/docs/index.html"
click node_telemetry_collector_and_readme_generator "https://github.com/AftabSheikh92/AftabSheikh92/blob/main/scripts/update_readme.py"
click node_issue_submission_handler "https://github.com/AftabSheikh92/AftabSheikh92/blob/main/scripts/handle_issue_ops.py"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_profile_and_3d_telemetry_page toneBlue
class node_telemetry_collector_and_readme_generator,node_cached_statistics toneAmber
class node_issue_submission_handler,node_interaction_statistics,node_github_and_leetcode_apis toneMint
class node_profile_visitor,node_github_issues_and_actions toneIndigo
```

[Open in GitDiagram](https://gitdiagram.com/AftabSheikh92/AftabSheikh92)
<!-- GitDiagram source a861753f80eec90ef075db625bdee4a3fcb755e5acc2933d8a7af246bea73040 -->
<!-- GITDIAGRAM:END -->

## <a id="-flagship"></a>Flagship Systems — Visual Preview Grid

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/AftabSheikh92/sanu-ai-pendant">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-sanu-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-sanu-light.svg" />
          <img src="./assets/preview-sanu.svg" alt="SANU AI Pendant" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/AftabSheikh92/adhunt-india">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-adhunt-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-adhunt-light.svg" />
          <img src="./assets/preview-adhunt.svg" alt="AdHunt India" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/AftabSheikh92/leetcode-solutions">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-leetcode-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-leetcode-light.svg" />
          <img src="./assets/preview-leetcode.svg" alt="LeetCode Solutions" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/AftabSheikh92/aftabsheikh92.github.io">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-portfolio-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-portfolio-light.svg" />
          <img src="./assets/preview-portfolio.svg" alt="Portfolio and CV" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
</table>

<sub>Live demos: <a href="https://aftabsheikh92.github.io/sanu-ai-pendant/"><code>SANU AI Pendant ↗</code></a> &nbsp;·&nbsp; <a href="https://aftabsheikh92.github.io/"><code>Portfolio &amp; CV ↗</code></a> &nbsp;·&nbsp; <a href="https://github.com/AftabSheikh92/claude-code-templates"><code>claude-code-templates</code></a></sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-interactive-ops"></a>Interactive Issue-Ops Terminal &amp; Guestbook

Click either trigger below to open a pre-labeled GitHub Issue. **GitHub Actions** sanitizes the input safely in Python (env vars only, strict allowlist, zero shell interpolation), updates `data/stats.json` &amp; `docs/data/stats.json`, regenerates the SVGs, posts a confirmation comment, and closes the issue automatically.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/guestbook-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/guestbook-light.svg" />
  <img src="./assets/guestbook.svg" alt="Interactive Issue-Ops Terminal and Guestbook" width="100%" />
</picture>

<div align="center">
  <a href="https://github.com/AftabSheikh92/AftabSheikh92/issues/new?template=telemetry_ping.md"><strong>[ + Run Telemetry Ping ]</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/AftabSheikh92/AftabSheikh92/issues/new?template=guestbook_sign.md"><strong>[ + Sign Guestbook ]</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://aftabsheikh92.github.io/AftabSheikh92/"><strong>[ Launch 3D Command Center ↗ ]</strong></a>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-telemetry"></a>Live Codebase Telemetry

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/progress-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/progress-light.svg" />
  <img src="./assets/progress.svg" alt="Language Breakdown and Repository Telemetry" width="100%" />
</picture>

<br />

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=AftabSheikh92&show_icons=true&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=22D3EE&text_color=94A3B8&ring_color=818CF8&rank_icon=github" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=AftabSheikh92&show_icons=true&hide_border=true&bg_color=F8FAFC&title_color=0284C7&icon_color=0891B2&text_color=475569&ring_color=4F46E5&rank_icon=github" />
  <img src="https://github-readme-stats.vercel.app/api?username=AftabSheikh92&show_icons=true&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=22D3EE&text_color=94A3B8&ring_color=818CF8" alt="GitHub Stats" height="168" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=AftabSheikh92&hide_border=true&background=0D1117&ring=38BDF8&fire=22D3EE&currStreakLabel=818CF8&sideLabels=94A3B8&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=64748B" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=AftabSheikh92&hide_border=true&background=F8FAFC&ring=0284C7&fire=0891B2&currStreakLabel=4F46E5&sideLabels=475569&currStreakNum=0F172A&sideNums=0F172A&dates=64748B" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=AftabSheikh92&hide_border=true&background=0D1117&ring=38BDF8&fire=22D3EE&currStreakLabel=818CF8&sideLabels=94A3B8&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=64748B" alt="GitHub Streak" height="168" />
</picture>

</div>

<br />

<details>
<summary><strong>View Full Repository Telemetry Table (auto-synced)</strong></summary>

<br />

<!-- STATS:START -->
> **Verified Snapshot (`2027-01-01`):** `7` project repositories · `58` total commits · `316.5 KB` across `7` languages · `10` unique DSA problems (`7` Easy / `3` Medium / `0` Hard / `0` CF Basic)

| Repository | Primary | Commits | Stars | Forks | Last Push |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [`wifi-speed`](https://github.com/AftabSheikh92/wifi-speed) | `Swift` | 5 | 1 | 0 | `2026-12-31` |
| [`leetcode-solutions`](https://github.com/AftabSheikh92/leetcode-solutions) | `Python` | 23 | 0 | 0 | `2026-12-31` |
| [`adhunt-india`](https://github.com/AftabSheikh92/adhunt-india) | `JavaScript` | 9 | 0 | 0 | `2026-12-31` |
| [`aftabsheikh92.github.io`](https://github.com/AftabSheikh92/aftabsheikh92.github.io) | `HTML` | 7 | 0 | 0 | `2026-12-31` |
| [`sanu-ai-pendant`](https://github.com/AftabSheikh92/sanu-ai-pendant) | `HTML` | 6 | 0 | 0 | `2026-12-31` |
| [`github-readme-automation`](https://github.com/AftabSheikh92/github-readme-automation) | `Python` | 4 | 0 | 0 | `2026-12-31` |
| [`welcome`](https://github.com/AftabSheikh92/welcome) | `JavaScript` | 4 | 0 | 0 | `2026-12-31` |
<!-- STATS:END -->

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-activity"></a>14-Day Commit Velocity &amp; Coding Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/activity-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/activity-light.svg" />
  <img src="./assets/activity.svg" alt="14-Day Commit Velocity and Optional WakaTime Activity" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-algorithms"></a>LeetCode Solutions by Difficulty

<a href="https://github.com/AftabSheikh92/leetcode-solutions">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/leetcode-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/leetcode-light.svg" />
  <img src="./assets/leetcode.svg" alt="LeetCode solutions by difficulty: Easy, Medium and Hard" width="100%" />
</picture>
</a>

[LeetCode @Aftab92](https://leetcode.com/u/Aftab92/) · Checked every 15 minutes

**Browse solutions** · [Easy](https://github.com/AftabSheikh92/leetcode-solutions#easy) · [Medium](https://github.com/AftabSheikh92/leetcode-solutions#medium) · [Hard](https://github.com/AftabSheikh92/leetcode-solutions#hard) · [All solutions](https://github.com/AftabSheikh92/leetcode-solutions)

<details>
<summary>How the counts and solutions update</summary>

The chart counts each solved problem once. The repository keeps the latest accepted solution for each language, so a single problem can have several code files. Code uploads run separately from the chart refresh, so a new solve may appear here before its code reaches GitHub.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-logs"></a>Recent Cross-Repo Engineering Logs

<!-- LOGS:START -->
| Date | Repository | Commit | Summary |
| :---: | :--- | :---: | :--- |
| `2026-12-31` | [`sanu-ai-pendant`](https://github.com/AftabSheikh92/sanu-ai-pendant) | [`0bf60bf`](https://github.com/AftabSheikh92/sanu-ai-pendant/commit/0bf60bf88ae88a6ad9ca074c8ee902e5c28815b1) | docs: refresh GitDiagram |
| `2026-12-31` | [`sanu-ai-pendant`](https://github.com/AftabSheikh92/sanu-ai-pendant) | [`c7672aa`](https://github.com/AftabSheikh92/sanu-ai-pendant/commit/c7672aa678d658b4f4b56e3b99035b39be46fde5) | ci: refresh GitDiagram on code pushes |
| `2026-12-31` | [`adhunt-india`](https://github.com/AftabSheikh92/adhunt-india) | [`427ea9c`](https://github.com/AftabSheikh92/adhunt-india/commit/427ea9cf114f80560485c6787148c7b1d425bcf7) | docs: refresh GitDiagram |
| `2026-12-31` | [`adhunt-india`](https://github.com/AftabSheikh92/adhunt-india) | [`eaadf2e`](https://github.com/AftabSheikh92/adhunt-india/commit/eaadf2e66b77b8d42788a452b734a26538cc07c8) | ci: refresh GitDiagram on code pushes |
| `2026-12-31` | [`leetcode-solutions`](https://github.com/AftabSheikh92/leetcode-solutions) | [`de4b248`](https://github.com/AftabSheikh92/leetcode-solutions/commit/de4b248bd92274808388aaa157aabd7cfd2aaedc) | docs: refresh GitDiagram |
| `2026-12-31` | [`leetcode-solutions`](https://github.com/AftabSheikh92/leetcode-solutions) | [`3fe8a29`](https://github.com/AftabSheikh92/leetcode-solutions/commit/3fe8a29f7d645bcbb5ff2a4ef15f7ebf6b487c79) | Merge pull request #2 from AftabSheikh92/fix/preserve-readme-layout |
| `2026-12-31` | [`aftabsheikh92.github.io`](https://github.com/AftabSheikh92/aftabsheikh92.github.io) | [`e04c130`](https://github.com/AftabSheikh92/aftabsheikh92.github.io/commit/e04c1307da74a52e7217d9bf90ea96ea0df2b507) | docs: refresh GitDiagram |
| `2026-12-31` | [`aftabsheikh92.github.io`](https://github.com/AftabSheikh92/aftabsheikh92.github.io) | [`8b06ad3`](https://github.com/AftabSheikh92/aftabsheikh92.github.io/commit/8b06ad3e2a617e9c8717a13a3d798576a5dea756) | Merge pull request #1 from AftabSheikh92/feat/futuristic-portfolio |
<!-- LOGS:END -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-stack"></a>Tech Stack Matrix

<div align="center">

| Category | Technologies |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=cpp,py,js,html,css&theme=dark" alt="Languages" /> |
| **Frontend &amp; Deployment** | <img src="https://skillicons.dev/icons?i=vercel,threejs,tailwind&theme=dark" alt="Frontend and Deployment" /> |
| **Tooling &amp; Platforms** | <img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode,linux&theme=dark" alt="Tooling and Platforms" /> |

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-credentials"></a>Credentials &amp; Certifications

Select a category to view the documents.

<details>
<summary><strong>10th · Secondary school</strong> · 2 documents</summary>

- [Class 10 certificate](certificates/10th/certificate.jpeg)
- [Class 10 marksheet](certificates/10th/marksheet.jpeg)

</details>

<details>
<summary><strong>Diploma · Computer Engineering</strong> · 7 documents</summary>

- [Semester 1 · January 2023](certificates/diploma/semester-1.png)
- [Semester 2 · May 2023](certificates/diploma/semester-2.png)
- [Semester 3 · October 2023](certificates/diploma/semester-3.png)
- [Semester 4 · April 2024](certificates/diploma/semester-4.png)
- [Semester 5 · November 2024](certificates/diploma/semester-5.png)
- [Semester 6 · April 2025](certificates/diploma/semester-6.png)
- [Parul Institute · Certificate of Excellence](certificates/diploma/excellence.jpeg)

</details>

<details>
<summary><strong>B.Tech · Computer Science and Engineering (AI and Machine Learning)</strong> · 2 documents</summary>

- [Semester 1 · December 2025](certificates/btech/semester-1.pdf)
- [Semester 2 · May 2026](certificates/btech/semester-2.pdf)

</details>

<details>
<summary><strong>Other · Courses, workshops and hackathons</strong> · 7 documents</summary>

- [Red Hat System Administration I · RH124 attendance](certificates/other/rh124.jpeg)
- [Red Hat System Administration II · RH134 attendance](certificates/other/rh134.jpeg)
- [Cisco Networking Academy · Introduction to Data Science](certificates/other/data-science.pdf)
- [Cisco Networking Academy · Networking Basics](certificates/other/networking.pdf)
- [Parul University · Java LaunchPad 2026 workshop](certificates/other/java.pdf)
- [Red Hat Campus Connect · Participation](certificates/other/campus-connect.pdf)
- [Smart India Hackathon 2026 · Institute-level internal hackathon](certificates/other/sih.pdf)

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img src="./assets/divider.svg" alt="" width="100%" />
</picture>

## <a id="-usage"></a>Directory Tree &amp; Local Usage

```text
AftabSheikh92/
├── .github/
│   ├── ISSUE_TEMPLATE/             # bug_report, feature_request, telemetry_ping, guestbook_sign
│   ├── PULL_REQUEST_TEMPLATE.md    # Review & XML/link validation checklist
│   └── workflows/
│       ├── ci.yml                  # Strict SVG XML, JSON mirrors & local link checks
│       ├── interactive-hud.yml     # Safe Issue-Ops ping/guestbook updater
│       ├── pages.yml               # GitHub Pages deployment for docs/ 3D HUD
│       └── stats-update.yml        # Scheduled multi-platform API sync & SVG rebuild
├── assets/                         # 33 dark/light adaptive animated SVGs (banner, preview cards, activity, guestbook, leetcode...)
├── certificates/                   # Academic & technical certifications
├── data/stats.json                 # Canonical telemetry + Issue-Ops interaction buffer
├── docs/
│   ├── index.html                  # Zero-build Three.js + GLSL 3D Command Center
│   └── data/stats.json             # Mirrored snapshot for GitHub Pages
├── scripts/
│   ├── handle_issue_ops.py         # Strictly sanitized Issue-Ops state updater
│   └── update_readme.py            # Zero-dependency stdlib multi-platform generator
├── CONTRIBUTING.md
├── LICENSE                         # MIT License
└── README.md
```

```bash
# Sync live GitHub (+ optional LeetCode/Codeforces/WakaTime) & rebuild all SVGs
python3 scripts/update_readme.py

# Regenerate SVGs offline from cached data/stats.json
python3 scripts/update_readme.py --offline

# Validate strict XML across all SVGs, JSON mirrors, and docs/index.html
python3 scripts/update_readme.py --validate-only

# Preview the Three.js 3D Command Center locally
python3 -m http.server 8080 --directory docs
```

## <a id="-contributing"></a>Contributing &amp; License

See [CONTRIBUTING.md](./CONTRIBUTING.md) and the [PR template](./.github/PULL_REQUEST_TEMPLATE.md). Released under the **[MIT License](./LICENSE)** &copy; 2026 Aftab Sheikh.

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img src="./assets/footer.svg" alt="" width="100%" />
  </picture>
  <br />
<!-- TELEMETRY BADGES -->
<a href="https://github.com/AftabSheikh92?tab=repositories"><img src="https://img.shields.io/badge/Repos-4-111c2c?style=flat&labelColor=111c2c&color=204861" alt="Public Repositories" /></a>
<a href="https://github.com/AftabSheikh92/AftabSheikh92/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/AftabSheikh92/AftabSheikh92/ci.yml?style=flat&label=Build&labelColor=111c2c&color=204861" alt="CI Status" /></a>
<a href="https://github.com/AftabSheikh92/AftabSheikh92/commits/main"><img src="https://img.shields.io/github/last-commit/AftabSheikh92/AftabSheikh92?style=flat&label=Updated&labelColor=111c2c&color=204861" alt="Last Sync" /></a>
<a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-111c2c?style=flat&labelColor=111c2c&color=204861" alt="MIT License" /></a>
<a href="https://github.com/AftabSheikh92"><img src="https://komarev.com/ghpvc/?username=AftabSheikh92&style=flat&label=Views&color=204861&abbreviated=true" alt="Profile Views" /></a>

  <br />
  <a href="#top"><strong>↑ BACK TO TOP</strong></a>
</div>
