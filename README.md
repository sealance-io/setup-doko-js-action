# Setup doko-js-cli

This GitHub Action installs and configures the `doko-js-cli` tool in your GitHub workflow environment.

## Features

- Installs `doko-js-cli` from a specified repository and branch
- Configures all required dependencies (Node.js, pnpm, Rust, wasm-pack)
- Automatically verifies installation success
- Currently supports Ubuntu runners

## Usage

Basic usage:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4

  - name: Setup doko-js-cli
    uses: your-org/setup-doko-js@v1
    
  - name: Run doko-js command
    run: dokojs --help
```

## Configuration

The action accepts the following inputs:

| Input | Description | Default | Required |
|-------|-------------|---------|----------|
| `node-version` | Node.js version to use | `22` | No |
| `pnpm-version` | pnpm version to use | `10` | No |
| `rust-version` | Rust toolchain version | `stable` | No |
| `doko-repo` | Repository URI of doko-js-cli | `venture23-aleo/doko-js` | No |
| `doko-branch` | Branch to use | `main` | No |

## Advanced Examples

### Using a specific version of dependencies

```yaml
- name: Setup doko-js-cli
  uses: your-org/setup-doko-js@v1
  with:
    node-version: '20'
    pnpm-version: '9'
    rust-version: '1.76.0'
```

### Using a custom repository branch

```yaml
- name: Setup doko-js-cli
  uses: your-org/setup-doko-js@v1
  with:
    doko-repo: 'your-fork/doko-js'
    doko-branch: 'feature/new-functionality'
```

## 🚀 Releases

### Release Process

This action follows [semantic versioning](https://semver.org/) and supports two release methods:

1. **Git Tag Push**: Create and push a version tag
2. **GitHub Release UI**: Create a release through GitHub's web interface

Both methods achieve the same result and automatically:
- Create or update a GitHub release with generated release notes
- Update the major version tag (e.g., `v1` points to the latest `v1.x.x`)
- Handle pre-releases appropriately

### Version Format

- **Stable releases**: `v1.0.0`, `v2.3.1`
- **Pre-releases**: `v1.0.0-beta.1`, `v2.0.0-rc.1`
- **Major version tags**: `v1`, `v2` (automatically updated)

### Release Notes

Each release includes automatically generated release notes that contain:
- New features and enhancements
- Bug fixes
- Breaking changes (for major releases)
- Contributors
- Full changelog with all commits

View all releases on the [Releases page](https://github.com/sealance-io/setup-doko-js-action/releases).

### For Contributors

To create a new release:

**Option 1 - Using Git Tags:**
```bash
# For a new patch release
git tag -a v1.2.4 -m "Fix: Resolve caching issue on Windows"
git push origin v1.2.4

# For a new minor release  
git tag -a v1.3.0 -m "Feature: Add support for custom registries"
git push origin v1.3.0

# For a new major release
git tag -a v2.0.0 -m "Breaking: Require Node.js 18+"
git push origin v2.0.0

# For a pre-release
git tag -a v2.0.0-beta.1 -m "Beta: Test new architecture"
git push origin v2.0.0-beta.1
```

**Option 2 - Using GitHub UI:**
1. Go to [Releases](https://github.com/sealance-io/setup-doko-js-action/releases)
2. Click "Draft a new release"
3. Create a new tag (e.g., `v1.2.4`)
4. Let GitHub generate release notes
5. Check "Set as pre-release" if applicable
6. Click "Publish release"

The release workflow will automatically:
- Create/update the release with generated notes
- Update the major version tag (e.g., `v1` → `v1.2.4`)
- Skip major tag updates for pre-releases

## Troubleshooting

### Common Issues

1. **Installation fails with Node.js errors**
   
   Ensure that the specified Node.js version is compatible with the doko-js-cli version.

2. **wasm-pack installation timeout**
   
   The wasm-pack installation may take several minutes. If you consistently experience timeouts, consider extending the job timeout in your workflow.

3. **web package installation issues**

   The action installs the 'web' package separately as a workaround for dependency resolution issues. If you encounter problems, try specifying a different branch or repository version.

## License

This repository is licensed under the Apache License, Version 2.0.  
See the [LICENSE](./LICENSE) file for details.

## Future Plans

- Add caching support to improve workflow speed
- Expand platform support to include macOS and Windows runners
