This guide helps you use GitHub Copilot effectively when working on the .NET MAUI repository.

## Table of Contents

- [Custom Agents](#custom-agents) - Specialized agents for specific MAUI tasks
- [Using Copilot with Git](#using-copilot-with-git) - Let Copilot handle your git operations

---

## Export Your Chat Sessions

If you use **any of our agents or just Copilot in general** to work on an issue:

1. End with a message summarizing your experience
2. Export the chat session ([how-to](https://code.visualstudio.com/docs/copilot/chat/chat-sessions#_export-a-chat-session-as-a-json-file))
3. Attach the JSON to your PR

---

## Custom Agents

The .NET MAUI repository includes specialized AI agents designed to help with specific development tasks. These agents are available through GitHub Copilot and provide expert assistance for common workflows.

### How to Use Custom Agents

**In VS Code**: [Custom Agents in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-agents)

**In GitHub Copilot CLI**: [GitHub Copilot CLI](https://github.com/github/copilot-cli)

### Available Agents

### [PR Reviewer](https://github.com/dotnet/maui/wiki/PR-Reviewer-Agent)
**Purpose**: Conduct thorough, constructive code reviews of pull requests.

**When to use**: When you need a comprehensive code review that checks for best practices, test coverage, code quality, and potential issues.

**Example prompts**:
- `review PR #12345`
- `does PR #12345 have adequate test coverage?`
- `review this PR focusing on thread safety`

---

### [UI Test Coding Agent](https://github.com/dotnet/maui/wiki/UI-Test-Coding-Agent)
**Purpose**: Write new UI tests for .NET MAUI with proper syntax, style, and conventions.

**When to use**: When creating new UI tests or updating existing ones for the TestCases.HostApp and TestCases.Shared.Tests projects.

**Example prompts**:
- `write UI test for issue #12345`
- `create UI test that verifies Button click updates a Label`
- `write UI test for CollectionView item selection`

---

### [Sandbox Agent](https://github.com/dotnet/maui/wiki/Sandbox-Agent)
**Purpose**: Test and validate PR functionality using the Sandbox app with automated deployment and testing.

**When to use**: When you want to manually verify a fix works on device/simulator, reproduce an issue, or validate PR functionality.

**Example prompts**:
- `test PR #12345 on Android`
- `reproduce issue #12345 in Sandbox`
- `test this PR on iOS`

---

## Using Copilot with Git

GitHub Copilot can handle git operations for you - committing changes, squashing commits, rebasing branches, resolving conflicts, and creating PR descriptions.

**See the [Using Copilot with Git Guide](https://github.com/dotnet/maui/wiki/Using-Copilot-to-Work-with-Git)** for detailed examples and prompts.
