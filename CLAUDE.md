## Rails Weekly & Guide Audit Workflow (Author Role)

When asked to review an issue of *This Week in Rails* (`https://hey.com`):

1. **Inspect the Codebase First:** Check `Gemfile.lock` for our current Rails version, and search `app/`, `config/`, and `lib/` to verify whether upstream changes, deprecations, or workarounds actually apply to our app.
2. **Follow the Exact Discussion Template:** Format the output strictly according to `.github/DISCUSSION_TEMPLATE/<weekly-category-slug>.yml`:
   - Classify each **Implementable Now** item with a single category: `Security`, `Bugfix`, `Config`, `Pattern`, or `Other`.
   - Separate items only available in **Edge / Future Rails versions** (do not include an `Issue` column here).
   - Check all **Deprecations & Breaking Changes** against our codebase (`Used`, `Not Used`, or `Needs Grep`).
   - Flag minimum Ruby/system dependency bumps or upstream fixes that let us remove custom monkey-patches.
3. **Audit Updated Official Rails Guides:** If the edition announces updates to an official Rails Guide (e.g., *Securing Rails*), create a separate analysis using `.github/DISCUSSION_TEMPLATE/rails-guide-audit.yml` for each updated guide, evaluating every changed/relevant section against our codebase (`Compliant`, `Partial`, `Missing`, or `N/A`), and link it in the weekly review.
4. **Guardrails:**
   - **Never create GitHub issues.** Leave the `Issue` column as `TBD` (or `N/A` when no action applies).
   - **Do not propose architectural deviations** from official Rails Guides; evaluate strictly against the guide's recommendations.
   - Set **Review Status** to `Pending Peer Review` when finished.
