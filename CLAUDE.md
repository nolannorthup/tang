# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Information

This is the TANG (Desktop Entanglement Application) release repository. It serves as the distribution point for desktop application releases and handles auto-update checks.

## Repository Structure

```
tang/
├── README.md              # User-facing documentation and download links
├── latest.json           # Auto-update manifest (checked by the application)
├── update-manifests/     # Version-specific update information
│   └── v1.0.0.json      # Detailed manifest for each version
└── .gitignore           # Excludes release binaries from repo
```

## Release Process

### Creating a New Release

1. **Update Version Files**:
   - Update `latest.json` with new version info
   - Create new manifest in `update-manifests/vX.Y.Z.json`
   - Update README.md if needed

2. **Version File Format**:
   ```json
   {
     "version": "vX.Y.Z",
     "notes": "Release notes",
     "pub_date": "ISO 8601 timestamp",
     "platforms": {
       "windows-x86_64": {
         "signature": "",
         "url": "GitHub release URL"
       }
     }
   }
   ```

3. **GitHub Release**:
   - Create GitHub release with tag `vX.Y.Z`
   - Upload binaries: `tang-setup-x64.exe`, `tang-x64.msi`
   - Release binaries are stored in GitHub Releases, not the repo

### File Naming Conventions

- Windows installer: `tang-setup-x64.exe`
- Windows MSI: `tang-x64.msi`
- Version tags: `vX.Y.Z` format

### Auto-Update Mechanism

The desktop application checks `latest.json` at:
- `https://raw.githubusercontent.com/nolannorthup/tang/main/latest.json`

The app compares its current version with the `version` field and prompts users to update if a newer version is available.

## Important Notes

- Never commit binary files to the repository
- All release binaries should be uploaded to GitHub Releases
- The `latest.json` file must always reflect the most recent stable release
- Update manifests should include detailed release notes for user transparency