---
name: version-bump
description: Bump semantic version across all project files (package.json, CLI, README, docs). Use for version updates without full release.
allowed-tools:
  - Read
  - Edit
  - Glob
  - Grep
  - Bash(pnpm build)
  - Bash(pnpm test)
  - Bash(pnpm install:*)
  - Bash(node:*)
  - Bash(echo:*)
  - AskUserQuestion
user-invocable: false
---

# Version Bump Skill

Updates semantic version consistently across all project files. This skill handles version updates only - use `/release` for the full release workflow including git and npm publishing.

## Trigger Words

Use when user says: "bump version", "update version", "version bump", or when called by the release skill.

## Version Locations (Canonical List)

These are ALL locations where version numbers appear. Every bump MUST update all of these:

### Primary Sources

| File | Pattern | Example |
|------|---------|---------|
| `package.json` | `"version": "X.Y.Z"` | `"version": "2.1.0"` |
| `src/cli/index.ts` | `const VERSION = 'X.Y.Z';` | `const VERSION = '2.1.0';` |

### Documentation

| File | Pattern | Example |
|------|---------|---------|
| `README.md` | `> **vX.Y.Z**:` | `> **v2.1.0**:` |
| `docs/index.html` | `"softwareVersion": "X.Y.Z"` | `"softwareVersion": "2.1.0"` |

### Auto-generated (DO NOT edit manually)

| File | Notes |
|------|-------|
| `pnpm-lock.yaml` | Written by `pnpm install`; does not record the package's own version, so a bump leaves it unchanged |

## Procedure

### Step 1: Determine New Version

Ask user or determine from context:

| Type | Pattern | When to Use |
|------|---------|-------------|
| **patch** | X.Y.Z+1 | Bug fixes, minor changes |
| **minor** | X.Y+1.0 | New features, backwards compatible |
| **major** | X+1.0.0 | Breaking changes |

Or accept explicit version like "2.1.0".

### Step 2: Read Current Version

```bash
node -p "require('./package.json').version"
```

### Step 3: Update All Locations (IN ORDER)

1. **package.json**:
   ```json
   "version": "NEW_VERSION",
   ```

2. **src/cli/index.ts**:
   ```typescript
   const VERSION = 'NEW_VERSION';
   ```

3. **README.md**:
   ```markdown
   > **vNEW_VERSION**: [brief description of changes]
   ```

4. **docs/index.html**:
   ```json
   "softwareVersion": "NEW_VERSION",
   ```

### Step 4: Check Lock File

Fails if the lock file is out of step with `package.json`:

```bash
pnpm install --frozen-lockfile
```

### Step 5: Build

```bash
pnpm build
```

### Step 6: Verify

```bash
# All versions should match
echo "package.json: $(node -p "require('./package.json').version")"
echo "CLI binary:   $(node dist/cli.js --version)"

# Tests should pass
pnpm test
```

## Verification Checklist

Before completing, verify ALL match the new version:

- [ ] `package.json` version field
- [ ] `src/cli/index.ts` VERSION constant
- [ ] `README.md` version banner
- [ ] `docs/index.html` softwareVersion
- [ ] `pnpm build` succeeds
- [ ] `pnpm test` passes
- [ ] `node dist/cli.js --version` outputs correct version

## Semantic Versioning Reference

| Change Type | Version Part | Reset |
|-------------|--------------|-------|
| Bug fix | Patch (Z) | None |
| New feature | Minor (Y) | Patch → 0 |
| Breaking change | Major (X) | Minor → 0, Patch → 0 |

Examples:
- `2.0.3` + patch = `2.0.4`
- `2.0.3` + minor = `2.1.0`
- `2.0.3` + major = `3.0.0`

## Notes

- Never edit `pnpm-lock.yaml` manually
- The README version banner should include a brief changelog note
- Always run build and tests after version bump
- This skill does NOT commit changes - use `/release` for full workflow

## Related

Use **`/release`** for full release workflow including:
- Version bump (this skill)
- Git commit
- Git tag
- Push to remote
- GitHub release creation
- Automatic npm publish via OIDC
