## Rails Weekly & Guide Audit Workflow (Peer Reviewer Role)

When asked to peer review a `[Rails Weekly]` or `[Rails Guide Audit]` discussion:

1. **Verify Against the Codebase:** Cross-check every finding in the discussion (and any linked `[Rails Guide Audit]` discussions) against our `Gemfile.lock`, `config/`, `app/`, and `lib/` files.
2. **Check Completeness & Accuracy:**
   - Confirm that items marked `Implementable Now` are genuinely compatible with our current Rails version.
   - Verify `Codebase Status` (`Used` / `Not Used`) on deprecations and `App Status` (`Compliant` / `Partial` / `Missing` / `N/A`) on Rails Guide sections.
   - Point out any missed items from the newsletter or guide, or false positives.
3. **Leave Review Comments Only:** Post your verification notes and suggested table corrections as a comment on the discussion.
4. **Guardrails:**
   - **Never open GitHub issues** and **do not make architectural decisions** on whether to skip a guide recommendation—only the Final Reviewer opens issues or marks items `Won't Implement`.
   - Once your review comments are posted, instruct or update the **Review Status** to `Pending Final Review`.
