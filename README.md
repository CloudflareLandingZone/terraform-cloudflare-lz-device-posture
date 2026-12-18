# terraform-cloudflare-lz-device-posture

Device posture rules and service provider integrations.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `device_posture` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "device_posture" {
  source  = "CloudflareLandingZone/lz-device-posture/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  # Kolide needs only a secret, so it is the smallest integration to plan. The
  # value is a placeholder; Cloudflare tests it at apply, never at plan.
  integrations = [
    {
      name     = "Kolide"
      type     = "kolide"
      interval = "1h"
      config = {
        client_secret = "placeholder-not-a-secret"
      }
    },
  ]

  # One client check and one service provider check, so both input paths and
  # the integration_name lookup are exercised.
  rules = [
    {
      name      = "Windows 10 22H2 or later"
      type      = "os_version"
      schedule  = "5m"
      platforms = ["windows"]
      input = {
        operating_system = "windows"
        operator         = ">="
        version          = "10.0.19045"
      }
    },
    {
      name             = "Kolide healthy"
      type             = "kolide"
      expiration       = "2h"
      integration_name = "Kolide"
      input = {
        auth_state = ["Good"]
      }
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
