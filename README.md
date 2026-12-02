<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:21262d&height=260&section=header&text=Automated-Static-Site&fontSize=58&animation=fadeIn&fontColor=58a6ff&fontAlignY=38&desc=Zero-Touch%20CI%2FCD%20Static%20Site%20Pipeline%20with%20GitHub%20Actions%20%26%20Pages&descAlignY=56&descAlign=50&descColor=8b949e" width="100%" />

[![Deploy Static Site](https://github.com/SubashSK777/Automated-Static-Site/actions/workflows/deploy.yml/badge.svg)](https://github.com/SubashSK777/Automated-Static-Site/actions/workflows/deploy.yml)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Site-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://subashsk777.github.io/Automated-Static-Site/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![HTML5](https://img.shields.io/badge/HTML5-Static%20Web-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![OIDC](https://img.shields.io/badge/Security-OIDC%20Least%20Privilege-2EA44F?style=for-the-badge&logo=shield&logoColor=white)](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)

<br/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=58A6FF&center=true&vCenter=true&width=720&lines=Push+to+main+%E2%86%92+Verify+%E2%86%92+Package+%E2%86%92+Live+on+GitHub+Pages;Automated+CI+gate+validates+index.html+before+deployment;Secretless+OIDC+token+authentication+with+least+privilege;Zero+manual+FTP%2C+SSH+keys%2C+or+server+maintenance;Live+deployment+status+via+github-pages+environment" alt="Typing SVG" />
</p>

**[🌐 View Live Deployment](https://subashsk777.github.io/Automated-Static-Site/) · [⚙️ Inspect Workflow](.github/workflows/deploy.yml) · [📄 View Source](index.html)**

</div>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Smilies/Star-Struck.png" alt="Star-Struck" width="28" height="28" /> Why Automated-Static-Site?

Manual static site deployments—uploading files over FTP, managing long-lived deploy keys, or pushing generated branches—are error-prone and hard to audit. One missing file or broken commit can take down a live site without warning.

Relying on manual deployment steps introduces avoidable risks:
- ❌ **Broken Releases** — Uploading missing or empty HTML files directly to production with no pre-flight validation.
- ❌ **Credential Sprawl** — Storing static SSH keys or personal access tokens when native OIDC workflows exist.
- ❌ **No Audit Trail** — Lack of repeatable workflow logs tying every live deployment back to a specific Git commit SHA.

**Automated-Static-Site** solves this with a clean, declarative **GitHub Actions CI/CD pipeline**: every push to `main` validates `index.html`, packages the site artifact, and deploys securely to **GitHub Pages** using scoped OIDC permissions.

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/High%20Voltage.png" width="28"/> Core Pipeline Features

- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="20"/> **Push-Triggered Automation** — Automatically executes the `Deploy Static Site` workflow on every commit pushed to `main`.
- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Magnifying%20Glass%20Tilted%20Right.png" width="20"/> **Pre-Deploy CI Sanity Gate** — Runs an explicit shell check (`[ ! -s index.html ]`) to fail fast if `index.html` is missing or empty before packaging.
- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Shield.png" width="20"/> **Least-Privilege Permissions & OIDC** — Scopes workflow permissions strictly to `contents: read`, `pages: write`, and `id-token: write`—zero static secrets required.
- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Package.png" width="20"/> **Immutable Pages Artifacts** — Uses `actions/upload-pages-artifact@v3` and `actions/deploy-pages@v4` instead of force-pushing a separate `gh-pages` branch.
- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Link.png" width="20"/> **Environment Tracking (`github-pages`)** — Publishes deployment metadata and exposes the live `page_url` directly inside GitHub's Deployments UI.
- <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="20"/> **Minimalist Responsive Frontend** — Serves **Vanguard Studios** (`index.html`), a clean, dependency-free HTML5/CSS static page.

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gear.png" width="28"/> CI/CD Pipeline Architecture

```
Developer pushes commit to `main`
               │
               ▼
┌──────────────────────────────────────────────────────────┐
│  1. Checkout Code (actions/checkout@v4)                  │
│     • Fetches repository contents at pushed commit SHA   │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│  2. CI Verification Gate                                 │
│     • Checks `[ ! -s index.html ]`                       │
│     • Fails fast if missing or 0 bytes                   │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│  3. Package Pages Artifact                               │
│     • actions/configure-pages@v5                         │
│     • actions/upload-pages-artifact@v3 (path: '.')       │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│  4. Deploy to GitHub Pages (actions/deploy-pages@v4)     │
│     • Authenticates via `id-token: write` (OIDC)         │
│     • Updates `github-pages` environment & live URL      │
└──────────────────────────────────────────────────────────┘
```

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Bar%20Chart.png" width="28"/> Deployment Model Comparison

<table width="100%">
<tr>
<th width="50%" align="center">❌ Manual / Legacy `gh-pages` Branch</th>
<th width="50%" align="center">✅ Automated-Static-Site Pipeline</th>
</tr>
<tr>
<td>

- Manual uploads or local deploy scripts
- Pollutes Git history with auto-committed build artifacts
- Often relies on broad write tokens or SSH deploy keys
- No automated validation before files go live

</td>
<td>

- Fully automated on `git push origin main`
- Keeps Git history clean via GitHub Pages Artifacts API
- Scoped `GITHUB_TOKEN` (`contents: read`, `pages: write`, `id-token: write`)
- CI gate verifies `index.html` integrity on every run

</td>
</tr>
</table>

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/File%20Folder.png" width="28"/> Project Structure

```
Automated-Static-Site/
│
├── .github/
│   └── workflows/
│       └── deploy.yml   # ⚙️ GitHub Actions CI check & GitHub Pages deployment pipeline
│
├── index.html           # 🌐 Vanguard Studios minimalist static web page
└── README.md
```

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="28"/> Quickstart & Local Preview

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Clipboard.png" width="22"/> Prerequisites
- **Git** and any local static file server (e.g., **Python 3**) for local preview
- **GitHub Pages** enabled with **Source: GitHub Actions** in repository settings

---

### Preview Locally

```bash
# 1. Clone the repository
git clone https://github.com/SubashSK777/Automated-Static-Site.git
cd Automated-Static-Site

# 2. Serve locally on port 8080
python -m http.server 8080
```
Open `http://localhost:8080` in your browser to preview the site before pushing.

---

### Trigger an Automated Deployment

```bash
# Make a change to index.html, then commit & push to main
git add index.html
git commit -m "Update site content"
git push origin main
```
GitHub Actions immediately runs `Deploy Static Site` and publishes updates to:
**`https://subashsk777.github.io/Automated-Static-Site/`**

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Memo.png" width="28"/> Workflow Breakdown (`.github/workflows/deploy.yml`)

| Stage | Action / Command | Purpose |
| :--- | :--- | :--- |
| **Trigger** | `on: push: branches: ["main"]` | Runs pipeline automatically on every push to `main` |
| **Permissions** | `contents: read`, `pages: write`, `id-token: write` | Enforces least privilege and enables OIDC attestation |
| **Checkout** | `actions/checkout@v4` | Clones the repository at the triggering commit |
| **CI Check** | `[ ! -s index.html ]` | Fails the pipeline if `index.html` is absent or empty |
| **Configure** | `actions/configure-pages@v5` | Resolves GitHub Pages site metadata and base settings |
| **Artifact** | `actions/upload-pages-artifact@v3` | Packages the root directory as a Pages-compatible tarball |
| **Deploy** | `actions/deploy-pages@v4` | Publishes the artifact to the `github-pages` environment |

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="28"/> DevOps Interview Talking Points

- **Why `id-token: write` in a static site workflow?** GitHub Pages' modern deployment actions use OpenID Connect (OIDC) tokens to verify artifact provenance and authorize deployment to the `github-pages` environment without storing long-lived secrets.
- **Why use `actions/upload-pages-artifact` instead of pushing to a `gh-pages` branch?** Artifact-based deployment decouples build output from source control, avoids merge conflicts, and enables deployment protection rules on the `github-pages` environment.
- **Why include a CI verification step for a single HTML file?** Even a minimal pipeline benefits from a fail-fast quality gate (`-s` checks both existence and non-zero file size) so broken commits never overwrite a live production artifact.

<br/>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Handshake.png" width="28"/> Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<br/>

<div align="center">

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Shield.png" width="50" alt="Shield"/>

### Built for Automated CI/CD Delivery & Secretless Cloud Deployments

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:21262d&height=100&section=footer" width="100%"/>

</div>
