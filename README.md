# iFixAI Audits (Community)

An independent community extension for [iFixAI](https://github.com/ifixai-ai/iFixAi), maintained by Chameera-de. It is unaffiliated with the upstream team.

## Install

Download the VSIX from [GitHub Releases](https://github.com/Chameera-de/ifixai-audits-community/releases/latest). In VS Code 1.85 or later, run **Extensions: Install from VSIX...** and select the downloaded file.

## Explore a report

Run **iFixAI: Open Audit Dashboard** from the Command Palette or click the dashboard icon in the Explorer view. Run a mock audit or open a CLI JSON scorecard, filter inspections by status, then select **Details** and expand a probe to see its evidence. Press Escape to close the dialog. The panel shares results with Explorer.

Open Explorer → iFixAI Audits (Community) in a trusted VS Code workspace. Run **iFixAI: Open JSON Scorecard** from the Command Palette or right-click a JSON report produced by `ifixai run --format json`. Reading a report requires no Python installation. Expand inspections and click an evidence item to open it as JSON. Evidence can contain sensitive prompts and replies. Close those editors separately after clearing results.

**iFixAI: Run Mock Audit** runs B06 and B09 against the built-in reference fixture. This is a self-judged demo. It does not inspect your source code or contact your agent. The overall score can be withheld and judge coverage may be limited. Review the warnings.

Install iFixAI in the first workspace folder's `.venv`, put it on PATH, or set `ifixai.executable` to the absolute executable path. The demo uses a temporary working directory and removes it after reading the report.

## Development

From this directory run `npm test`. To include the mock integration test, set `IFIXAI_TEST_CLI` to an absolute CLI path. Package with `npx @vscode/vsce package --no-dependencies`, then use **Extensions: Install from VSIX...** in VS Code.
