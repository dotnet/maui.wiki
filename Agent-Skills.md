Skills are modular capabilities you can use directly with Copilot. Just ask naturally!

---

## 🧪 Testing Skills

### write-ui-tests

Creates automated UI tests for GitHub issues.

**Example prompts:**
```
write UI test for issue #12345
```
```
create a UI test that verifies Button click updates a Label
```
```
write UI test for CollectionView item selection bug
```

---

### write-xaml-tests

Creates XAML unit tests for parsing, compilation, and source generation bugs.

**Example prompts:**
```
write XAML test for issue #12345
```
```
create test for x:Name resolution bug
```
```
write test for binding compilation issue
```

---

### verify-tests-fail-without-fix

Verifies that tests actually catch the bug (tests should FAIL without the fix).

**Example prompts:**
```
verify my tests fail without the fix on Android
```
```
run full verification on iOS - tests should fail without fix, pass with fix
```

---

### run-device-tests

Runs .NET MAUI device tests locally on simulator/emulator.

**Example prompts:**
```
run Button tests on iOS
```
```
run CollectionView device tests on Android
```
```
run Core device tests on MacCatalyst
```

---

## 🔧 Fix & Review Skills

### try-fix

Explores an alternative fix approach, tests it, and reports results.

**Example prompts:**
```
try a different fix for issue #12345
```
```
explore an alternative approach to the PR fix
```

*Note: Usually invoked by the PR agent, but can be used directly.*

---

### pr-finalize

Verifies PR title and description match the actual changes.

**Example prompts:**
```
finalize PR #12345
```
```
check if PR description is accurate
```
```
review the commit message for this PR
```

---

### pr-build-status

Gets CI build status, failures, and Helix test logs.

**Example prompts:**
```
check build status for PR #12345
```
```
why did PR #12345 fail?
```
```
get Helix logs for the failing tests
```

---

## 📋 Triage & Discovery Skills

### find-reviewable-pr

Finds PRs that need review, prioritized by importance.

**Example prompts:**
```
find PRs to review
```
```
show me milestoned PRs that need review
```
```
find Android PRs from partners
```
```
what community PRs are waiting for review?
```

---

### issue-triage

Helps triage open issues one at a time.

**Example prompts:**
```
help me triage issues
```
```
show me old Android issues that need attention
```
```
find issues without milestones
```

---

### learn-from-pr

Analyzes a PR to extract lessons learned (what worked, what didn't).

**Example prompts:**
```
what can we learn from PR #12345?
```
```
analyze why the agent struggled with PR #12345
```

*Note: For applying improvements automatically, use the learn-from-pr **agent** instead.*

---

## 📝 Automation Skills

### ai-summary-comment

Posts progress comments on PRs (usually used by agents automatically).

**Example prompts:**
```
post a summary comment on PR #12345
```
```
update the AI review comment
```

---

## Quick Reference

| Skill | What to Say |
|-------|-------------|
| write-ui-tests | `write UI test for issue #12345` |
| write-xaml-tests | `write XAML test for binding bug` |
| verify-tests-fail-without-fix | `verify my tests fail without the fix` |
| run-device-tests | `run Button tests on iOS` |
| try-fix | `try a different fix approach` |
| pr-finalize | `finalize PR #12345` |
| pr-build-status | `why did the PR build fail?` |
| find-reviewable-pr | `find PRs to review` |
| issue-triage | `help me triage issues` |
| learn-from-pr | `what can we learn from PR #12345?` |
| ai-summary-comment | `post summary comment on PR` |

---

## Skill Locations

All skills are in `.github/skills/` if you want to see the implementation details:

```
.github/skills/
├── skill-name/
│   ├── SKILL.md           # Full documentation
│   └── scripts/           # PowerShell scripts
```
