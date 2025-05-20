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
