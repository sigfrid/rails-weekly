# Rails Weekly Review
Templates for assessing the app against Rails Weekly



## 🛤️ Rails Weekly & Official Guide Review Process

We run a structured, three-stage review process to evaluate every edition of [**This Week in Rails**](https://hey.com) and any updated **Official Rails Guides** against our application codebase.

### Roles & Separation of Duties

| Stage | Role | Responsibilities | Guardrails |
| :--- | :--- | :--- | :--- |
| **1. Gap Analysis** | **Author** *(Scheduled AI Task)* | • Checks for unreviewed *This Week in Rails* editions.<br>• Audits any updated Official Rails Guides first by opening separate `[Rails Guide Audit]` discussions.<br>• Opens the `[Rails Weekly]` discussion, links any guide audits, and sets status to **`Pending Peer Review`**. | • **Never opens GitHub issues or PRs.**<br>• **Never proposes architectural deviations** from official guides. |
| **2. Verification** | **Peer Reviewer** *(GitHub Actions + Copilot CLI)* | • Automatically triggers when a `[Rails Weekly]` or `[Rails Guide Audit]` discussion is created.<br>• Cross-checks every item and guide section against `Gemfile.lock`, `config/`, `app/`, and `lib/`.<br>• Posts **one standalone comment per reviewed item** and updates status to **`Pending Final Review`**. | • **Never opens GitHub issues or PRs.**<br>• **Never makes architectural decisions** to skip recommendations. |
| **3. Triage & Sign-off** | **Final Reviewer** *(Human Maintainer)* | • Reviews the gap analysis and Copilot's per-item verification comments.<br>• Opens GitHub issues for confirmed actionable items (`Implementable Now`, `Used` deprecations, environment bumps, or `Partial`/`Missing` guide items).<br>• Updates the `Issue` column with `#<issue_number>` (or `Won't Implement` with a brief reason) and sets status to **`Completed`**. | • Sole decision-maker for backlog issue creation and intentional deviations. |

---

### How It Works

```text
[Scheduled Claude Task]
   │
   ├── 1. Creates [Rails Guide Audit] discussion(s) (if any guides were updated)
   └── 2. Creates [Rails Weekly] discussion (Status: Pending Peer Review)
           │
           ▼  (GitHub Actions: discussion.created)
[Copilot CLI Peer Review]
   │
   ├── 1. Verifies every table row against the repo codebase
   ├── 2. Posts one comment per item for granular discussion
   └── 3. Updates status to: Pending Final Review
           │
           ▼
[Final Reviewer (Human)]
   │
   ├── 1. Opens GitHub issues for approved items
   ├── 2. Fills the `Issue` column (#123 or `Won't Implement`)
   └── 3. Updates status to: Completed
```

---

### Repository Files

* **Discussion Templates:**
  * `.github/DISCUSSION_TEMPLATE/<weekly-category-slug>.yml` — Template for `[Rails Weekly] Edition YYYY-MM-DD` reviews.
  * `.github/DISCUSSION_TEMPLATE/rails-guide-audit.yml` — Template for section-by-section `[Rails Guide Audit] <Guide Name>` assessments.
* **Agent Instructions:**
  * `.github/prompts/rails-weekly-author.md` — Instructions and guardrails for the scheduled Author task.
  * `.github/prompts/rails-weekly-peer-review.md` — Instructions and JSON output format for the automated Peer Reviewer.
* **Automation Workflow:**
  * `.github/workflows/copilot-peer-review.yml` — GitHub Actions workflow triggered on `discussion: [created]` to run Copilot CLI, post per-item comments, and advance the review status.

### Setup Requirements

1. **Discussion Categories:** Ensure both Discussion categories exist in repository settings and their URL slugs match the `.yml` filenames in `.github/DISCUSSION_TEMPLATE/`.
2. **Authentication Secret:** Add `COPILOT_GITHUB_TOKEN` (a Fine-Grained PAT with **Copilot Requests** permission) in **Settings → Secrets and variables → Actions** *(or enable `copilot-requests: write` with `GITHUB_TOKEN` on Organization repositories)*.




*Create COPILOT_GITHUB_TOKEN (Fine-Grained PAT)*

Follow these exact steps on GitHub (note that classic ghp_ tokens are not supported by Copilot CLI):
1. Go to GitHub Fine-grained Personal Access Tokens (or Profile → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token).
2. Resource owner: Must be set to your personal GitHub account (do not select an organization here, or GitHub will hide the Copilot permission).
3. Repository access: Select Public repositories or Only select repositories (pick your target repo).
4. Permissions: Expand Account permissions, click Add permissions, and set Copilot Requests to Read-only (or enabled). (No extra repository permissions are needed since secrets.GITHUB_TOKEN handles posting to Discussions.)
5. Click Generate token and copy the github_pat_... string.
6. Add it to your repository:
	• Go to your repository's Settings → Secrets and variables → Actions → New repository secret.
	• Name: COPILOT_GITHUB_TOKEN
	• Secret: Paste your github_pat_... token.
