Skills are modular, reusable capabilities that can be invoked directly or used by agents. Each skill is self-contained with its own documentation and scripts.

## Skill Locations

All skills are located in `.github/skills/` with the following structure:

```
.github/skills/
├── skill-name/
│   ├── SKILL.md           # Skill documentation
│   ├── scripts/           # PowerShell/Bash scripts
│   └── references/        # Supporting documentation
```

---

## write-ui-tests

**Purpose:** Creates UI tests for GitHub issues and verifies they reproduce the bug.

**Location:** `.github/skills/write-ui-tests/`

**When to Use:**
- Creating new UI tests for a bug fix or feature
- Adding test coverage for existing functionality
- Converting manual test scenarios into automated tests

**Usage:**
```bash
# The skill creates files in:
# - src/Controls/tests/TestCases.HostApp/Issues/IssueXXXXX.cs
# - src/Controls/tests/TestCases.Shared.Tests/Tests/Issues/IssueXXXXX.cs

# Verify tests fail (proves they catch the bug)
pwsh .github/skills/verify-tests-fail-without-fix/scripts/verify-tests-fail.ps1 -Platform android -TestFilter "Issue12345"
```

**Key Requirement:** Tests must FAIL before completion to prove they catch the bug.

---

## write-xaml-tests

**Purpose:** Creates XAML unit tests for XAML parsing, compilation (XamlC), and source generation.

**Location:** `.github/skills/write-xaml-tests/`

**When to Use:**
- Testing XAML parsing/inflation behavior
- Testing XamlC (IL generation) correctness
- Testing Source Generator output
- XAML-specific bugs (bindings, markup extensions, x:Name, etc.)

**Usage:**
```bash
# Create tests in:
# - src/Controls/tests/Xaml.UnitTests/Issues/MauiXXXXX.xaml
# - src/Controls/tests/Xaml.UnitTests/Issues/MauiXXXXX.xaml.cs

# Build first
dotnet build src/Controls/tests/Xaml.UnitTests/Controls.Xaml.UnitTests.csproj -c Debug --no-restore -v q

# Run specific test (uses --no-build since we just built)
dotnet test src/Controls/tests/Xaml.UnitTests/Controls.Xaml.UnitTests.csproj --filter "FullyQualifiedName~MauiXXXXX" --no-build
```

---

## verify-tests-fail-without-fix

**Purpose:** Verifies UI tests catch the bug. Supports two modes.

**Location:** `.github/skills/verify-tests-fail-without-fix/`

### Mode 1: Verify Failure Only (Test Creation)

```bash
# Auto-detect test filter from changed test files
pwsh .github/skills/verify-tests-fail-without-fix/scripts/verify-tests-fail.ps1 -Platform android
```

### Mode 2: Full Verification (Fix Validation)

```bash
# Tests should FAIL without fix, PASS with fix
pwsh .github/skills/verify-tests-fail-without-fix/scripts/verify-tests-fail.ps1 -Platform android -RequireFullVerification
```

**PR Labels Applied:**
- `s/ai-reproduction-confirmed` 🟢 - Tests correctly FAIL without fix
- `s/ai-reproduction-failed` 🟠 - Tests PASS without fix (tests don't catch the bug)

---

## try-fix

**Purpose:** Attempts ONE alternative fix for a bug, tests it empirically, and reports results.

**Location:** `.github/skills/try-fix/`

**Core Principles:**
1. **Always run** - Never question whether to run
2. **Single-shot** - Each invocation = ONE fix idea, tested, reported
3. **Alternative-focused** - Always propose something DIFFERENT from existing fixes
4. **Empirical** - Actually implement and test, don't just theorize

**Workflow:**
1. Understand problem and review existing fixes
2. Establish baseline (revert fix files)
3. Design ONE fix approach
4. Apply and test
5. Capture artifacts
6. Restore and report

**Output Directory:** `CustomAgentLogsTmp/PRState/<PRNumber>/try-fix/attempt-<N>/`

---

## pr-finalize

**Purpose:** Verifies PR title and description match actual implementation.

**Location:** `.github/skills/pr-finalize/`

**When to Use:**
- "finalize PR #XXXXX"
- "check PR description"
- Before merging any PR
- When PR implementation changed during review

**Core Principle:** Preserve quality. Don't replace a thorough description with a generic template.

**Usage:**
```bash
# Get current state
gh pr view XXXXX --json title,body
gh pr view XXXXX --json files --jq '.files[].path'
gh pr diff XXXXX
```

---

## pr-build-status

**Purpose:** Retrieves Azure DevOps build information for GitHub Pull Requests, including Helix test logs.

**Location:** `.github/skills/pr-build-status/`

**Scripts:**
```bash
# Get build IDs for a PR
pwsh .github/skills/pr-build-status/scripts/Get-PrBuildIds.ps1 -PrNumber 12345

# Get build status
pwsh .github/skills/pr-build-status/scripts/Get-BuildInfo.ps1 -BuildId 123456 -FailedOnly

# Get build errors
pwsh .github/skills/pr-build-status/scripts/Get-BuildErrors.ps1 -BuildId 123456

# Get Helix console logs
pwsh .github/skills/pr-build-status/scripts/Get-HelixLogs.ps1 -BuildId 123456 -ShowConsoleLog
```

---

## run-device-tests

**Purpose:** Build and run .NET MAUI device tests locally with category filtering.

**Location:** `.github/skills/run-device-tests/`

**Platform Support:**
| Host OS | Supported Platforms |
|---------|---------------------|
| macOS | ios, maccatalyst, android |
| Windows | android, windows |

**Usage:**
```bash
# Run Controls device tests on iOS simulator
pwsh .github/skills/run-device-tests/scripts/Run-DeviceTests.ps1 -Project Controls -Platform ios

# Run with test filter
pwsh .github/skills/run-device-tests/scripts/Run-DeviceTests.ps1 -Project Controls -Platform ios -TestFilter "Category=Button"

# Run on specific iOS version
pwsh .github/skills/run-device-tests/scripts/Run-DeviceTests.ps1 -Project Core -Platform ios -iOSVersion 26
```

**Available Projects:** Controls, Core, Essentials, Graphics, BlazorWebView

---

## find-reviewable-pr

**Purpose:** Finds open PRs in the dotnet/maui and dotnet/docs-maui repositories that need review.

**Location:** `.github/skills/find-reviewable-pr/`

**Priority Categories (in order):**
1. **Priority (P/0)** - Critical priority PRs
2. **Milestoned** - PRs assigned to current milestone(s)
3. **Partner** - PRs from Syncfusion and other partners
4. **Community** - External contributions
5. **Recent** - PRs created in last 2 weeks
6. **docs-maui** - Documentation PRs

**Usage:**
```bash
# Find all reviewable PRs
pwsh .github/skills/find-reviewable-pr/scripts/query-reviewable-prs.ps1

# Find only milestoned PRs
pwsh .github/skills/find-reviewable-pr/scripts/query-reviewable-prs.ps1 -Category milestoned

# Find Android PRs only
pwsh .github/skills/find-reviewable-pr/scripts/query-reviewable-prs.ps1 -Platform android
```

---

## issue-triage

**Purpose:** Queries and triages open GitHub issues that need attention.

**Location:** `.github/skills/issue-triage/`

**Workflow:**
1. Initialize session with current milestones
2. Load batch of issues
3. Present ONE issue at a time
4. Wait for user decision
5. Apply changes and move to next

**Usage:**
```bash
# Initialize session
pwsh .github/skills/issue-triage/scripts/init-triage-session.ps1

# Query issues
pwsh .github/skills/issue-triage/scripts/query-issues.ps1 -Limit 100 -OutputFormat triage

# Apply triage decision
gh issue edit ISSUE_NUMBER --repo dotnet/maui --milestone "Backlog"
```

---

## learn-from-pr

**Purpose:** Analyzes a completed PR to extract lessons learned from agent behavior (analysis only).

**Location:** `.github/skills/learn-from-pr/`

**When to Use:**
- After agent failed to find the right fix
- After agent succeeded but took many attempts
- When asked "what can we learn from PR #XXXXX?"

**Outputs:**
- Learning analysis with fix location analysis
- Failure modes identified
- Prioritized recommendations

**Note:** For applying changes automatically, use the `learn-from-pr` agent instead.

---

## ai-summary-comment

**Purpose:** Posts or updates automated progress comments on GitHub PRs.

**Location:** `.github/skills/ai-summary-comment/`

**Features:**
- Single unified comment per PR
- Section-based updates (PR-REVIEW, TRY-FIX, WRITE-TESTS, VERIFY-TESTS)
- Duplicate prevention
- Auto-loading state files

**Scripts:**
```bash
# Post PR review comment
pwsh .github/skills/ai-summary-comment/scripts/post-ai-summary-comment.ps1 -PRNumber 27246

# Post try-fix comment
pwsh .github/skills/ai-summary-comment/scripts/post-try-fix-comment.ps1 -IssueNumber 27246

# Post verify-tests comment
pwsh .github/skills/ai-summary-comment/scripts/post-verify-tests-comment.ps1 -PRNumber 32891

# DryRun preview
pwsh .github/skills/ai-summary-comment/scripts/post-ai-summary-comment.ps1 -PRNumber 27246 -DryRun
```

---

## Quick Reference

| Skill | Primary Use Case | Key Script |
|-------|------------------|------------|
| write-ui-tests | Create UI tests | (manual file creation) |
| write-xaml-tests | Create XAML tests | (manual file creation) |
| verify-tests-fail-without-fix | Verify tests catch bug | `verify-tests-fail.ps1` |
| try-fix | Explore fix alternatives | `EstablishBrokenBaseline.ps1` |
| pr-finalize | Check PR description | `gh pr view` |
| pr-build-status | Get CI status | `Get-PrBuildIds.ps1` |
| run-device-tests | Run device tests | `Run-DeviceTests.ps1` |
| find-reviewable-pr | Find PRs to review | `query-reviewable-prs.ps1` |
| issue-triage | Triage issues | `query-issues.ps1` |
| learn-from-pr | Analyze PR lessons | (manual analysis) |
| ai-summary-comment | Post PR comments | `post-ai-summary-comment.ps1` |
