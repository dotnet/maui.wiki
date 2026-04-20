Skills are modular capabilities you can use directly with Copilot. Just ask naturally!

---

## 🧪 Testing Skills

### write-ui-tests

Creates automated UI tests for GitHub issues. Iterates until tests actually **fail**, proving they catch the bug.

**Example prompts:**
```
write UI test for issue #12345
```
```
create a UI test that verifies Button click updates a Label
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

---

### verify-tests-fail-without-fix

Verifies that tests actually catch the bug — tests should FAIL without the fix, PASS with the fix. Auto-detects the test type (UI tests, device tests, unit tests).

**Example prompts:**
```
verify my tests fail without the fix on Android
```
```
run full verification on iOS
```

---

### run-device-tests

Builds and runs .NET MAUI device tests locally on simulator/emulator.

**Example prompts:**
```
run device tests for Controls on Android
```
```
run device tests for Core on iOS
```

---

### run-helix-tests

Submits and monitors .NET MAUI unit tests on Helix infrastructure.

**Example prompts:**
```
run XAML unit tests on Helix
```
```
run Core tests on Helix
```

---

### run-integration-tests

Builds, packs, and runs .NET MAUI integration tests locally. Validates templates, samples, and end-to-end scenarios.

**Example prompts:**
```
run integration tests
```
```
run template tests on iOS
```

---

### evaluate-pr-tests

Evaluates test quality, coverage, and appropriateness on PRs that add or modify tests.

**Example prompts:**
```
evaluate tests on PR #12345
```
```
are the tests on this PR sufficient?
```

---

## 🔍 PR Review Skills

### pr-review

End-to-end PR reviewer. Orchestrates 3 phases — Pre-Flight, Try-Fix (4 models), Report. The Gate phase runs separately before this skill via `Review-PR.ps1`.

**Example prompts:**
```
review PR #12345
```
```
work on PR #12345
```

See [PR Agent](PR-Agent) for the full pipeline documentation.

---

### code-review

Deep code review with 345 MAUI-specific review rules distilled from 142 high-discussion PRs. Independence-first assessment — forms opinion from code before reading PR description.

**Example prompts:**
```
review code for PR #12345
```
```
code review PR #12345
```

---

### try-fix

Attempts ONE alternative fix for a bug, tests it empirically, and reports results. Explores a DIFFERENT approach from the PR's existing fix.

**Example prompts:**
```
try an alternative fix for issue #12345
```

---

### pr-finalize

Finalizes a PR for merge by verifying title/description match the implementation and performing a light code review.

**Example prompts:**
```
finalize PR #12345 for merge
```

---

### find-reviewable-pr

Finds open PRs that are good candidates for review, prioritized by age, CI status, and review state.

**Example prompts:**
```
find PRs to review
```
```
what PRs need attention?
```

---

## 📚 Learning Skills

### learn-from-pr

Analyzes a completed PR to extract lessons learned from agent behavior — what failed, what worked, what to reinforce. Generates actionable recommendations for instruction files, skills, and documentation.

**Example prompts:**
```
what can we learn from PR #12345?
```
```
analyze PR #12345 for lessons
```

See [Learn From PR Agent](Learn-From-PR-Agent) for the agent that also **applies** the recommendations.

---

## 🔧 Infrastructure Skills

### issue-triage

Queries and triages open GitHub issues. Initializes a session, loads a batch, and presents issues one at a time for triage decisions.

**Example prompts:**
```
let's triage issues
```
```
grab me 10 issues to triage
```

---

### azdo-build-investigator

Investigates Azure DevOps CI failures — build errors, Helix test logs, and binlog analysis.

**Example prompts:**
```
investigate CI failure on PR #12345
```
```
why did the build fail?
```
