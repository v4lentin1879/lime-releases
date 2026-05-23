# lime-releases

Public release mirror for **LIME** — a VS Code extension that captures developer intents from Claude Code sessions and surfaces them in a sidebar.

This repo hosts nothing but tagged releases. Each release ships platform-specific `.vsix` artifacts for the four supported targets:

- `lime-workspace-darwin-arm64-X.Y.Z.vsix` (Apple Silicon)
- `lime-workspace-darwin-x64-X.Y.Z.vsix` (Intel Mac)
- `lime-workspace-win32-x64-X.Y.Z.vsix` (Windows)
- `lime-workspace-linux-x64-X.Y.Z.vsix` / `-linux-arm64-X.Y.Z.vsix` (Linux)

## Install

1. Grab the `.vsix` matching your platform from the [latest release](https://github.com/v4lentin1879/lime-releases/releases/latest).
2. Install it:
   ```sh
   code --install-extension lime-workspace-<target>-X.Y.Z.vsix
   Or in VS Code: Extensions → ⋯ → Install from VSIX…
3. Reload the window. The LIME sidebar appears next to the Explorer; intents start being captured the next time you run claude in the integrated terminal.
4. Open the LIME workspace. Press Cmd+Shift+P (macOS) or Ctrl+Shift+P (Windows/Linux), type LIME: Open Workspace, and hit Enter. A first-run tour walks you through the rest.

Update

The extension polls this repo on startup and prompts you when a newer release is available. To update manually, repeat the install step with a fresher .vsix — code --install-extension overwrites in place.

Requirements

- VS Code 1.95+
- Claude Code (https://docs.claude.com/claude-code) installed and authenticated via your claude.ai subscription
- On Windows: Git for Windows (the hook scripts run under Git Bash)
