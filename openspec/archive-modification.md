# Archive Content Iteration & Modification Specification

## Purpose

This document specifies the standard process for modifying archived content within the OpenSpec workflow. Archived changes are considered "stable facts" of the system. Any modifications to archived content must follow the established change management process.

## Core Principle

> **No direct modification of archived content is allowed.**

Archived changes represent shipped, validated, and accepted specifications. Modifications must go through the full change workflow to ensure traceability and maintain system integrity.

## Standard Approaches

### Approach 1: Create New Change (Recommended)

Archived content is treated as "baseline truth." To modify it, create a new change.

**Naming Convention:**

| Type | Prefix | Example |
|------|--------|---------|
| New feature | `add-` | `add-user-profile` |
| Update feature | `update-` | `update-blog-list-pagination` |
| Remove feature | `remove-` | `remove-legacy-api` |
| Refactor | `refactor-` | `refactor-auth-flow` |

**Process:**

1. Create new change directory: `openspec/changes/<update-name>/`
2. Author `proposal.md` with:
   - **Why**: Motivation for modification
   - **What Changes**: Specific changes to be made
   - **Reference**: Links to original archived change and stable specs
3. Author new specs delta (only modified portions)
4. Execute full workflow: DoR → Implementation → DoD → Archive

**Example - Adding Pagination to Blog List:**

```markdown
# update-blog-list-pagination Proposal

## Why

Current blog list has no pagination. When article count grows, the page becomes too long. Need to add pagination support.

## What Changes

- Add pagination component supporting fixed number of blogs per page
- Add pagination navigation (Previous/Next/Page numbers)

## Reference

- Original archived change: `openspec/changes/archive/2026-05-08-add-blog-list/`
- Original stable spec: `openspec/specs/blog-list/spec.md`
```

### Approach 2: Modify Archived Content (Not Recommended)

If direct modification is absolutely necessary:

1. Move from `archive/` back to `changes/`
2. Modify artifacts
3. Re-execute full workflow: DoR → Implementation → DoD → Archive

**Caution:** This approach loses historical traceability. Use only when necessary.

## Workflow States

```
┌─────────────┐
│   Active    │ ← Current working changes
│  Changes    │
└──────┬──────┘
       │ Archive
       ▼
┌─────────────┐
│  Archived   │ ← Shipped, stable specifications
│   Facts     │
└──────┬──────┘
       │ New Change Required
       ▼
┌─────────────┐
│   Delta     │ ← Only changes/modifications
│   Specs     │
└─────────────┘
```

## Change Naming Convention

Changes must use **kebab-case** and start with a **verb**:

- Use: `add-user-authentication`, `update-blog-list`, `remove-legacy-code`
- Avoid: `user-auth`, `blog-update`, `delete-old-feature`

## Key Constraints

1. **Prohibition on direct edits**: Archived specs cannot be directly edited
2. **Full workflow requirement**: All changes must go through DoR → Implementation → DoD → Archive
3. **Reference requirement**: New changes must reference original archived content
4. **Naming compliance**: All changes must follow kebab-case verb-prefix convention

## Enforcement

Per OpenSpec AGENTS.md rules:
- "禁止跳过 change、禁止跳过 proposal、禁止直接编写业务代码"
- "所有规范文档必须通过严格校验：使用 `openspec validate <change-name> --strict`"

## Related Documents

- [AGENTS.md](./AGENTS.md) - OpenSpec workflow instructions
- [config.yaml](./config.yaml) - Project configuration
