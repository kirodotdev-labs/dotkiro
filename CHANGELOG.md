# Changelog

## 0.3.0

- Add custom agents support — sync agent definitions from `agents/` directories
- Support new JSON hook format (`.json`) alongside existing `.kiro.hook` files
- Hooks are now shared-only — no longer synced from type-specific directories
- Skills and agents sync all file types (images, YAML, etc.), not just `.md`
- Refactor path generation into `pathsForType()` helper

## 0.2.0

- Add agent hooks support — sync `.kiro.hook` files from `hooks/` directories in the conventions repo
- Shared hooks land in `.kiro/hooks/`, type-specific hooks in `.kiro/hooks/<type>/`
- Hooks are tracked in the manifest and managed by `update` and `remove` like any other file

## 0.1.0

Initial release.

- `dotkiro init` — sync shared and type-specific steering files and skills from a central Git repo
- `dotkiro add` — layer additional types without re-syncing shared files
- `dotkiro update` — re-sync all configured types from the remote
- `dotkiro remove` — remove synced files by type or remove everything
- `dotkiro status` — show what's currently synced
- Manifest tracking (`.dotkiro-manifest.json`) to manage synced files
- `.dotkirorc` project config with layered resolution (defaults → user → project → CLI flags)
- `--gitignore` flag to auto-exclude the manifest from source control
- `--branch` flag for pinning to a specific branch
