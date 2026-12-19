# Proposal 5081d9f289

- Target: `mcp-python-sdk`
- File: `docs/advanced/skills.md`

## Why

The documented URL redirects. Pointing it at the resolved location removes a hop and survives the redirect being retired.

## How this was verified

Requested https://agentskills.io/, followed redirects to https://agentskills.io/home (HTTP 200). Classified as a genuine move: same host, resource preserved, canonical form of the same page.

## Patch

```diff
--- a/docs/advanced/skills.md
+++ b/docs/advanced/skills.md
@@ -30,7 +30,7 @@
         └── policy.md
 ```
 
-`SKILL.md` follows the [Agent Skills](https://agentskills.io/) format. Its YAML **frontmatter** has a `name`, which must match the directory name, and a `description`:
+`SKILL.md` follows the [Agent Skills](https://agentskills.io/home) format. Its YAML **frontmatter** has a `name`, which must match the directory name, and a `description`:
 
 ```markdown title="skills/refunds/SKILL.md"
 --8<-- "docs_src/skills/skills/refunds/SKILL.md"
```

Apply with `git apply` from the target repository root. This patch was drafted automatically and has not been opened anywhere. Read it before you send it.
