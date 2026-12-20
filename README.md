# VaultCore

**Can a desktop application play encrypted media without exposing an entire library as a drive?** VaultCore is a Windows feasibility study for reusable access to encrypted media. Framefind is the first proposed client.

**Status** · Planning only. No encryption implementation or recovery tool is included. Do not entrust real files to this project.

[Read the proposal (PDF)](docs/VaultCore.pdf) · [Study design](DESIGN.md) · [Start a Codex session](START_HERE.md) · [Test plan](experiments/README.md)

## Two different access needs

| Use | Proposed approach | What has to work |
| --- | --- | --- |
| Interactive library | Application-scoped reader over an established vault format | Seek to a video timestamp without staging the full file or mounting a browsable drive. |
| Processing job | A separate encrypted working volume for one job | Give a path-based application only the selected inputs. Verify and import outputs, then close the workspace. |
| Independent recovery | Use supported vendor tooling and documented metadata export | Restore the complete directory tree and verify the bytes without the original application. |

The study compares a mounted baseline with a direct reader. A successful mount alone does not establish application-only access. A job workspace remains visible to other permitted processes while mounted.

## Start here

1. Open this repository as its own project. Read [the operating boundaries](AGENTS.md) and [design](DESIGN.md).
2. Start a new chat with [the launch prompt](START_HERE.md). No other chat history or live installation is needed.
3. Run experiments only against disposable fixtures. Record findings using the [report template](docs/REPORT.template.md) and [decision record](docs/decisions/0000-template.md).

## Workspace

| Directory | Purpose |
| --- | --- |
| [docs](docs/) | Proposal, review templates and design decisions |
| [experiments](experiments/) | Test protocols and reproducible harnesses |
| [src](src/) | Future provider adapters and reusable session policy |
| [tests](tests/) | Automated checks with synthetic inputs |
| [integrations](integrations/) | Client-specific experiments, separate from the core |
| `.local/` | Ignored, disposable run data. Git exclusion provides no encryption. |

The repository is public. Keep credentials, vaults, generated media, machine-specific paths, raw traces and identifying data out of commits. Review individual files before staging. No backend or distribution license has been selected.
