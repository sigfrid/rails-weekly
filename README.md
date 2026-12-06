# rails-weekly-templates
Templates for assessing the app against Rails Weekly




### Create COPILOT_GITHUB_TOKEN (Fine-Grained PAT)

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
