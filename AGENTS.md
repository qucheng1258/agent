# AGENTS.md

## Cursor Cloud specific instructions

### Repository Overview

This is a new/empty repository called **agent** — described as an "Experiment project with AI agent." It currently contains only `README.md` and `LICENSE` (MIT). No application code, build system, or services exist yet.

### Available Tooling

The Cloud VM comes with:
- **Git** 2.x
- **Python** 3.12 (system install at `/usr/bin/python3`)
- **Node.js** 22.x (via nvm) and **npm** 10.x
- **pip** 24.x

### Development Notes

- There are no dependencies to install, no services to start, and no tests or lint checks to run until application code is added.
- When application code is added, update this file with service descriptions, startup commands, lint/test/build instructions, and any non-obvious caveats.
- The update script (`SetupVmEnvironment`) is currently a no-op (`echo "No dependencies to install"`). Update it when a dependency file (e.g., `package.json`, `requirements.txt`) is introduced.
