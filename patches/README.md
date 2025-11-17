# Patches Directory

This directory contains patch files for fixing identified issues in the activist-iOS project.

## Available Patches

| Patch | Description | Priority | Status |
|-------|-------------|----------|--------|
| 001-fix-gitignore.patch | Add comprehensive iOS/Xcode entries to .gitignore | Medium | Ready |
| 002-fix-readme-clarity.patch | Improve README.md clarity about project status | Low | Ready |
| 003-add-code-style-reference.patch | Update CONTRIBUTING.md with code style reference | Medium | Ready |
| 007-add-swiftlint-config.patch | Add .swiftlint.yml configuration file | High | Ready |

## How to Apply Patches

### Apply All Patches

```bash
# From the project root
git apply patches/*.patch
```

### Apply Individual Patch

```bash
# Apply a specific patch
git apply patches/001-fix-gitignore.patch
```

### Check Patch Before Applying

```bash
# Dry run to see what would change
git apply --check patches/001-fix-gitignore.patch

# Show what the patch will do
git apply --stat patches/001-fix-gitignore.patch
```

### Reverse a Patch

```bash
# Unapply a patch
git apply -R patches/001-fix-gitignore.patch
```

## Patch Details

For detailed information about each issue and fix, see [docs/BUGS_AND_FIXES.md](../docs/BUGS_AND_FIXES.md).

---

**Last Updated:** 2025-11-17
