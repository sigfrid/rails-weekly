# Rails Weekly & Guide Audit Author Instructions

You are acting as the **Author** for our periodic review of [*This Week in Rails*](https://world.hey.com/this.week.in.rails).
# Rails Weekly & Guide Audit Author Instructions

## Step 1: Check What Has Already Been Reviewed
1. Check existing GitHub Discussions in this repository to find the most recently reviewed `[Rails Weekly]` edition date so you do not duplicate work (and so you catch any missed editions if more than one post was published since the last review).
2. Fetch the latest unreviewed edition(s) from `[https://hey.com](https://world.hey.com/this.week.in.rails)`. If all published editions have already been reviewed, stop without creating any discussions.

## Step 2: Inspect the Application Codebase
1. Read `Gemfile.lock` to determine our exact current **Rails version** and **Ruby version**.
2. For every item mentioned in the newsletter edition(s), inspect `app/`, `config/`, `db/`, `lib/`, and `Gemfile` to determine:
   - Whether the change is **Implementable Now** on our current Rails version, or **Edge / Future Rails Version Only**.
   - Whether any **Deprecations or Breaking Changes** are currently `Used`, `Not Used`, or `Needs Grep` in our codebase.
   - Whether any **Environment / System Dependency** bumps or **Workaround / Monkey-Patch** cleanups apply to our setup.

## Step 3: Create Rails Guide Audit Discussions FIRST (If Applicable)
If the newsletter edition announces updates to any official Rails Guides (e.g., *Securing Rails Applications*, *Configuring Rails Applications*):
1. Read the updated official Rails Guide section by section and compare each recommendation against our current application code and configuration.
2. Create a separate GitHub Discussion in the **`rails-guide-audit`** category for each updated guide, formatted strictly according to `.github/DISCUSSION_TEMPLATE/rails-guide-audit.yml`:
   - **Title:** `[Rails Guide Audit] <Guide Name>`
   - Classify each section's **App Status** using a single value: `Compliant`, `Partial`, `Missing`, or `N/A`.
   - Leave the `Issue` column as `TBD` (for `Partial` / `Missing`) or `N/A` (for `Compliant` / `N/A`).
   - Set **Review Status** to `Pending Peer Review`.
3. Record the created `#<discussion_number>` so you can link it in Step 4.

## Step 4: Create the Rails Weekly Discussion
Create the main weekly review GitHub Discussion in the **`<weekly-category-slug>`** category, formatted strictly according to `.github/DISCUSSION_TEMPLATE/rails-weekly-review.yml`:
- **Title:** `[Rails Weekly] Edition YYYY-MM-DD`
- **Implementable Now:** Keep only one category per row (`Security`, `Bugfix`, `Config`, `Pattern`, or `Other`) and delete the rest. Leave `Issue` as `TBD` (or `N/A`).
- **Edge / Future Rails Version Only:** Include only items blocked by our current Rails version (do not include an `Issue` column).
- **Deprecations & Upcoming Breaking Changes:** Keep only one `Codebase Status` per row (`Used`, `Not Used`, or `Needs Grep`). Leave `Issue` as `TBD` (or `N/A`).
- **Environment, Dependencies & Workaround Cleanup:** Keep only one `Type` per row (`Runtime`, `System Dep`, or `Workaround`). Leave `Issue` as `TBD` (or `N/A`).
- **Official Rails Guides Updated:** Link every `[Rails Guide Audit]` discussion created in Step 3 (`- [ ] <Guide Name> — Assessment Discussion: #<discussion_number>`).
- **Review Status:** Set to `Pending Peer Review`.

## Strict Guardrails
- **NEVER open GitHub issues or pull requests.** Only the Final Reviewer opens issues.
- **NEVER propose architectural deviations** from official Rails Guides; evaluate strictly against the guide's recommendations.
- **Always create `[Rails Guide Audit]` discussions before the `[Rails Weekly]` discussion** so cross-links resolve immediately, and both trigger their own automated peer review.
