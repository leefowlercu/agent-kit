# Terraform Standards Plugin

Terraform module layout and code generation standards for writing, reviewing, and refactoring Terraform.

**Version**: 0.1.0
**License**: MIT

## Overview

This plugin packages the `terraform-standards` skill for both Claude Code and Codex. It covers root and child module file layout, separate files for data sources, locals, import blocks, and moved blocks, environment `.tfvars` files, variable and output conventions, and `tfe` provider resources. The skill holds personal defaults: a project's own written standards, tooling, and existing conventions take precedence.

## Installation

Claude Code:

```bash
/plugin install terraform-standards@leefowlercu-agent-kit
```

Codex from the repository root:

```bash
codex plugin marketplace add .
```

Then restart Codex and install `terraform-standards` from the `Lee Fowler Agent Kit` marketplace in the plugin directory.

## Usage

Claude Code and Codex select the skill automatically when working on Terraform code. It can also be invoked explicitly:

```text
/terraform-standards:terraform-standards
$terraform-standards
```

Example requests include adding a child module, creating an environment `.tfvars` file, importing existing resources, or reviewing a module's variables and outputs.

## Included Components

| Component | Type | Description |
|-----------|------|-------------|
| `terraform-standards` | Skill | Apply Terraform module layout, file organization, and variable and output conventions where the project has none of its own |

## Requirements

The Terraform CLI is required to format and validate changes. The skill does not run `terraform init`, `plan`, or `apply` unless asked.

## Documentation

See [skills/terraform-standards/SKILL.md](skills/terraform-standards/SKILL.md) for the precedence rules, workflow, and standards.
