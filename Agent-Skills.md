Skills are modular capabilities you can use directly with Copilot. Just ask naturally!

---

## 🧪 Testing Skills

### write-ui-tests

Creates automated UI tests for GitHub issues. Creates a HostApp page + NUnit test and iterates until tests actually **fail**, proving they catch the bug.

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

Builds, packs, and runs .NET MAUI integration tests locally.

**Example prompts:**
```
run integration tests
```

---

### evaluate-pr-tests

Evaluates test quality, coverage, and appropriateness on PRs that add or modify tests. Also available as a gh-aw workflow triggered by the `/evaluate-tests` slash command.

**Example prompts:**
```
evaluate tests on PR #12345
```

---

## 🔍 PR Review Skills

### pr-review

End-to-end PR reviewer. Orchestrates 3 phases — Pre-Flight, Try-Fix (4 models sequentially), Report. Used by [`Review-PR.ps1`](https://github.com/dotnet/maui/blob/main/.github/scripts/Review-PR.ps1) in the automated pipeline. See [PR Agent](PR-Agent) for full documentation.

**Example prompts:**
```
review PR #12345
```

---

### code-review

Standalone deep code review with 345 MAUI-specific review rules distilled from 142 high-discussion PRs. Independence-first — forms opinion from code before reading PR description. **Not currently part of the automated PR pipeline** — used for manual standalone reviews.

**Example prompts:**
```
code review PR #12345
```

---

### try-fix

Attempts ONE alternative fix for a bug, tests it empirically, and reports results. Used by `pr-review` to explore independent approaches across multiple models.

**Example prompts:**
```
try an alternative fix for issue #12345
```

---

### pr-finalize

Finalizes a PR for merge — verifies title/description match the implementation and performs a light code review.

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

---

## 📚 Learning Skills

### learn-from-pr

Analyzes a completed PR to extract lessons learned — what failed, what worked, what to reinforce. Generates recommendations for instruction files, skills, and documentation. See [Learn From PR Agent](Learn-From-PR-Agent) for the agent that also **applies** the recommendations.

**Example prompts:**
```
what can we learn from PR #12345?
```

---

## 🔧 Infrastructure Skills

### issue-triage

Queries and triages open GitHub issues. Loads a batch and presents issues one at a time for triage decisions with milestone suggestions.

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

---

### find-regression-risk

Mechanical regression-risk detector that compares removed lines in a PR against additions from recent bug-fix PRs. Labels risks as `REVERT`, `OVERLAP`, or `CLEAN`.

**Example prompts:**
```
check PR #12345 for regression risks
```

> **Note**: Primarily used by the automated review pipeline. Outputs JSON/markdown artifacts.

---

### agentic-labeler

Auto-labels issues and PRs with `area-*` and `platform/*` labels based on technical content, file paths, and platform conventions. Strictly scoped — applies **only** area and platform labels, nothing else.

**Example prompts:**
```
label issue #12345
```

> **Note**: Also runs as an automated [gh-aw workflow](https://github.com/dotnet/maui/blob/main/.github/workflows/agentic-labeler.md).

---

### dependency-flow

MAUI-specific dependency flow rules, channel conventions, and feed lookup workflows. Wraps the `maestro-cli` skill with MAUI-specific guardrails including channel naming rules, safety deny-lists, and input validation.

**Example prompts:**
```
feeds for .NET MAUI 10.0
```
```
what channels is MAUI on?
```
```
promote build to public feed
```

---

### release-readiness

Runs deterministic .NET MAUI servicing-release and preview readiness surveys. It discovers active release lanes, identifies the commits and source PRs actually shipping with revert detection, classifies regressions and backports, and emits JSON plus Markdown. The skill is report-only and does not cut, merge, tag, or push release refs.

Use the `release-readiness-agent` instead when you want a synthesized Ready, Conditionally Ready, or Not Ready verdict or a roll-up across active releases.

**Example prompts:**
```
release readiness for SR8
```
```
how does net11 preview6 look?
```
```
give me the raw release-readiness JSON for SR8
```

**Public trackers:** [Search `[Release Readiness]` issues](https://github.com/dotnet/maui/issues?q=repo%3Adotnet%2Fmaui%20is%3Aissue%20in%3Atitle%20%22%5BRelease%20Readiness%5D%20.NET%22)
