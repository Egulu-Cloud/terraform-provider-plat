<img src="./logo.png" width="104" alt="Egulu Cloud">

# Egulu Cloud provider for OpenTofu and Terraform

[![Release v0.1.0](docs/release.svg)](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/tag/v0.1.0) [![Platforms · 6 builds](docs/runtime.svg)](#install) [![Apache License 2.0](docs/license.svg)](LICENSE)

Install the `plat` provider in a local mirror and validate your first configuration before creating any resources.

[**Install**](#install) &nbsp; · &nbsp; [Validate](#validate-a-configuration) &nbsp; · &nbsp; [Documentation](https://egulu.cloud/developers) &nbsp; · &nbsp; [API reference](https://docs.egulu.cloud/api/) &nbsp; · &nbsp; [Issues](https://github.com/Egulu-Cloud/terraform-provider-plat/issues)

[![OPENTOFU example — tofu init tofu validate](docs/example.png)](#validate-a-configuration)

## Install

The **v0.1.0** release includes the `plat` provider for six platform combinations. Choose the architecture of the machine running OpenTofu or Terraform.

| System | Intel or AMD 64-bit | Arm 64-bit |
| --- | --- | --- |
| Linux | [amd64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_linux_amd64.zip) | [arm64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_linux_arm64.zip) |
| macOS | [amd64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_darwin_amd64.zip) | [arm64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_darwin_arm64.zip) |
| Windows | [amd64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_windows_amd64.zip) | [arm64](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_windows_arm64.zip) |

### Install from the Egulu HTTPS mirror

In an empty directory, save the following as `egulu.tfrc`. Both OpenTofu and Terraform can use this file. It selects the [Egulu release index](https://github.com/Egulu-Cloud/terraform-provider-plat/tree/6f676e3bdcbc78f9c486dab69268e7f889815e30/mirror/registry.opentofu.org/plat/plat) for this provider only. Other providers use their normal registries.

```hcl
provider_installation {
  network_mirror {
    url     = "https://cdn.jsdelivr.net/gh/Egulu-Cloud/terraform-provider-plat@6f676e3bdcbc78f9c486dab69268e7f889815e30/mirror/"
    include = ["registry.opentofu.org/plat/plat"]
  }
  direct {
    exclude = ["registry.opentofu.org/plat/plat"]
  }
}
```

This mirror uses metadata from a pinned GitHub commit served by jsDelivr. The CLI checks the downloaded GitHub release against the hashes in that metadata. Choose this method if you trust Egulu Cloud and the mirror. Keep the generated `.terraform.lock.hcl` with your configuration.

Point the CLI at the file for the current shell, then follow [Validate a configuration](#validate-a-configuration).

```sh
export TF_CLI_CONFIG_FILE="$PWD/egulu.tfrc"
```

In PowerShell, use `$env:TF_CLI_CONFIG_FILE = (Resolve-Path .\egulu.tfrc).Path`.

### Set up a local mirror

This example uses **Linux amd64** and an empty working directory. Download the matching ZIP and [provider checksums](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/download/v0.1.0/terraform-provider-plat_0.1.0_SHA256SUMS) into it. Keep the ZIP intact. The mirror supplies the package locally for the address `registry.opentofu.org/plat/plat`.

```sh
archive=terraform-provider-plat_0.1.0_linux_amd64.zip
mirror="$PWD/mirror"
sha256sum --check --ignore-missing terraform-provider-plat_0.1.0_SHA256SUMS &&
  mkdir -p "$mirror/registry.opentofu.org/plat/plat" &&
  cp "$archive" "$mirror/registry.opentofu.org/plat/plat/"
```

Confirm that the selected archive reports `OK`. Then create a CLI configuration in this directory. The environment variable below applies to the current shell. Use a new terminal for projects that need your usual provider sources.

```sh
cat > egulu.tfrc <<EOF
provider_installation {
  filesystem_mirror {
    path    = "$mirror"
    include = ["registry.opentofu.org/plat/plat"]
  }
}
EOF
export TF_CLI_CONFIG_FILE="$PWD/egulu.tfrc"
```

For an existing mirror, see the [OpenTofu](https://opentofu.org/docs/cli/config/config-file/) or [Terraform](https://developer.hashicorp.com/terraform/cli/config/config-file) CLI configuration guide.

## Validate a configuration

Save this as `main.tf` alongside `egulu.tfrc`.

```hcl
terraform {
  required_providers {
    plat = {
      source  = "registry.opentofu.org/plat/plat"
      version = "0.1.0"
    }
  }
}

provider "plat" {
  api_url = "https://api.egulu.cloud"
}
```

```sh
tofu init
tofu validate
```

For Terraform, run `terraform init` and `terraform validate` instead. This example declares no resources. Validation checks the configuration without provisioning anything.

## Configure a project

| Setting | Environment variable | Purpose |
| --- | --- | --- |
| `api_url` | `PLAT_API` | Base URL when omitted from the provider block |
| `project` | `PLAT_PROJECT` | Default project for resource operations |
| `location` | `PLAT_LOCATION` | Default deployment location |
| `token` | `PLAT_TOKEN` | Short-lived bearer token for automation |

Use the [Egulu CLI](https://github.com/Egulu-Cloud/cli) for interactive sign-in, or supply credentials to your runner through its secret store. Keep credential values out of `.tf` files and state files out of version control.

**Provider not found during initialization?** Check that the selected archive matches the operating system and CPU of your runner, the mirror path is absolute and the ZIP still has its original filename.

## Releases and support

The [v0.1.0 release](https://github.com/Egulu-Cloud/terraform-provider-plat/releases/tag/v0.1.0) includes [SHA-256 checksums](SHA256SUMS) and software bills of materials in SPDX format. This project uses the [Apache License 2.0](LICENSE).

- [Report a client issue](https://github.com/Egulu-Cloud/terraform-provider-plat/issues) with your provider version, CLI version and platform. Include a minimal example using sample data.
- For help with your account or project, email [support@egulu.cloud](mailto:support@egulu.cloud).
- Report vulnerabilities privately to [security@egulu.cloud](mailto:security@egulu.cloud). Keep tokens, personal information and project details out of public issues.

[Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Egulu Cloud](https://egulu.cloud/)
