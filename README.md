# Simple Security Scanner

Simple Security Scanner is an agent skill that reviews a repository for security
issues. It checks source code, dependencies, container definitions, infrastructure
configuration, and how the project handles secrets.

The agent writes a prioritized list of findings to `SECURITY-REPORT.md` at the
repository root. The report includes evidence, suggested fixes, and any checks
the agent couldn't complete. The review leaves project files unchanged apart
from the report.

## Installation

From the project where you want to use the skill, run the following command
with the [Skills CLI](https://github.com/vercel-labs/skills) and follow the prompts.

```sh
npx skills add t0nyba11/simple-security-scanner --skill simple-security-scanner
```

## Usage

Ask your agent to review the whole repository or narrow the scope to a
component or a specific check.

> Use simple-security-scanner to review this repository and write a security report.

> Use simple-security-scanner to check only the dependencies in the API service.
