# Terraform Provider for Iru (Kandji)

> **Community provider, not an official Iru release.** It is built and maintained
> independently, and is not affiliated with, endorsed by or supported by Iru
> (formerly Kandji).

A Terraform provider for [Iru](https://www.iru.com) (formerly Kandji) endpoint
management: blueprints and their assignments, custom scripts, custom profiles, custom
and in-house apps, tags, and device assignments, as code, plus lookups of devices and
users.

Published to the Terraform Registry as
[`dmcphearson/iru`](https://registry.terraform.io/providers/dmcphearson/iru), with
full documentation there.

- **Existing tenants can be adopted.** Every resource imports by ID or identity, and
  `terraform query` can list a tenant and generate the config and import blocks.
- **Apps upload from a local file.** Point `source` at an installer or `.ipa`; the
  provider uploads it and re-uploads only when the file's SHA256 changes.
- **Known API rules fail at plan, not halfway through apply.** Settings the Iru API
  is known to reject are caught during `terraform plan` with a clear message.

## Requirements

- Terraform 1.0 or later. Import by resource identity needs Terraform 1.12 or later.
- An Iru API token with permissions for the endpoints you manage.

OpenTofu is not verified yet.

## Usage

```hcl
terraform {
  required_providers {
    iru = {
      source  = "dmcphearson/iru"
      version = "~> 0.2"
    }
  }
}

provider "iru" {
  # Read from the environment by default:
  #   export IRU_API_URL="https://acme.api.kandji.io"
  #   export IRU_API_TOKEN="..."   # keep tokens out of config
}

resource "iru_custom_script" "hello" {
  name                = "Hello"
  execution_frequency = "once"
  script              = file("${path.module}/hello.sh")
  active              = true
}
```

## Authentication

The provider talks to one Iru tenant with a bearer API token. Set `IRU_API_URL` and
`IRU_API_TOKEN` in the environment (preferred), or the `api_url` and `api_token`
provider arguments.

Keep the token out of plaintext: never put `api_token` in a `.tf` file, and load the
environment variable from a secret store. With [direnv](https://direnv.net), a
`.envrc` in your Terraform repo loads it when you `cd` in and unloads it when you leave.

From 1Password (needs the `op` CLI):

```shell
export IRU_API_URL="https://<your-tenant-api-url>"
export IRU_API_TOKEN="$(op read 'op://<vault>/<item>/credential')"
```

From the macOS Keychain, after storing it once with
`security add-generic-password -a "$USER" -s iru-api-token -w`:

```shell
export IRU_API_TOKEN="$(security find-generic-password -a "$USER" -s iru-api-token -w)"
```

Run `direnv allow` once. In CI, set `IRU_API_TOKEN` from the CI system's secret store.

Iru API tokens are scoped per endpoint, and a missing permission shows up as a 403.
The [permissions each resource and data source needs](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs#api-token-permissions)
are listed on the registry.

## Resources and data sources

| Name | Kind | Manages |
|------|------|---------|
| [`iru_blueprint`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/blueprint) | resource | Blueprints (new ones are `map`; existing classic blueprints can be imported) |
| [`iru_blueprint_assignment`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/blueprint_assignment) | resource | Assign a library item to a blueprint |
| [`iru_custom_app`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/custom_app) | resource | Custom apps; uploads the installer from a local `source` path |
| [`iru_in_house_app`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/in_house_app) | resource | In-house `.ipa` apps for iPhone, iPad and Apple TV; uploads from `source` |
| [`iru_custom_profile`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/custom_profile) | resource | Custom configuration profiles from a `.mobileconfig` |
| [`iru_custom_script`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/custom_script) | resource | Custom scripts, with optional remediation |
| [`iru_blueprint_routing`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/blueprint_routing) | resource | The tenant's Blueprint Routing enrollment code (import only; destroy leaves the setting as is) |
| [`iru_device`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/device) | resource | Asset tag, user, blueprint and tags of an enrolled device (import only; destroy never touches the device) |
| [`iru_device_note`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/device_note) | resource | A note on a device; changes only the note, never the device |
| [`iru_tag`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/resources/tag) | resource | Tags |
| [`iru_blueprints`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/blueprints) | data source | List blueprints, optionally by name |
| [`iru_blueprint_library_items`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/blueprint_library_items) | data source | Library items assigned to a blueprint, including ones assigned outside Terraform |
| [`iru_blueprint_routing_activity`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/blueprint_routing_activity) | data source | Recent Blueprint Routing activity: enrollments, routing decisions, config changes |
| [`iru_custom_profiles`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/custom_profiles) | data source | List custom profiles, optionally by name |
| [`iru_custom_scripts`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/custom_scripts) | data source | List custom scripts, optionally by name |
| [`iru_tags`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/tags) | data source | List tags, optionally by name |
| [`iru_devices`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/devices) | data source | List devices, filtered by blueprint, platform, serial, name, user or asset tag |
| [`iru_device`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/device) | data source | One device by ID or exact serial number |
| [`iru_device_details`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/device_details) | data source | A device's full detail record, as JSON |
| [`iru_users`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/users) | data source | List directory users |
| [`iru_user`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/user) | data source | One user by ID or email |
| [`iru_self_service_categories`](https://registry.terraform.io/providers/dmcphearson/iru/latest/docs/data-sources/self_service_categories) | data source | Look up Self Service category IDs |

## Importing existing objects

Every resource imports by its Iru ID, except assignments (below). With Terraform 1.12 or later you can also use
resource identity:

```hcl
import {
  to       = iru_tag.engineering
  identity = { id = "00000000-0000-0000-0000-000000000000" }
}
```

Blueprint assignments import as `blueprint_id:library_item_id`, plus
`:assignment_node_id` on map blueprints that use conditional logic.

To adopt a whole tenant at once, every resource has a list resource for
`terraform query` (Terraform 1.14 or later), which writes the import blocks and
config for you. See the
[import an existing tenant guide](./docs/guides/import-existing-tenant.md).

## Known API limits

The Iru API enforces these. The provider checks the first three at plan time.

- New blueprints must be `type = "map"`. Classic blueprints can be imported and
  managed but not created.
- Scripts and custom apps with `no_enforcement` must set `show_in_self_service = true`.
- `self_service_recommended` requires `show_in_self_service = true`.
- Only active library items can be assigned to a blueprint.
- Blueprint Routing endpoints return 404 when routing is disabled on the tenant.

## Status

Actively maintained. Coverage grows each release; open an issue to request a resource
or report a bug.

## Installing on managed Macs

To deploy the provider through Iru itself, as a filesystem mirror with no registry
access, see the
[filesystem mirror guide](./docs/guides/filesystem-mirror.md).

## Development

```bash
make build      # compile
make test       # unit tests (mocked, no token needed)
make install    # install to $GOPATH/bin for dev_overrides
make generate   # regenerate docs/ from schemas, examples and templates/
```

To run against a local build, add a `dev_overrides` block to `~/.terraformrc`
pointing `dmcphearson/iru` at your `$GOPATH/bin`, then run Terraform normally
(skip `terraform init`).

## Contributing

Pull requests aren't accepted for now, because I don't have the time to review them
properly. I'm open to working with people on it, though: if you'd like to collaborate,
open an issue describing what you have in mind before writing any code.

## License

[MPL-2.0](./LICENSE).

## Acknowledgements

Built independently against the public Iru/Kandji REST API and the HashiCorp
Terraform Plugin Framework. Iru and Kandji are trademarks of their respective owners;
this provider is not affiliated with or endorsed by Iru (formerly Kandji).
