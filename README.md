# haberda's Home Assistant Add-ons (edge)

This is the **edge** channel. It publishes a new build of each add-on for every
commit to its source repository, without release testing. For a stable
add-on, use the [production repository](https://github.com/haberda/hassio_addons).

## Installation

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fhaberda%2Fhassio_addons_edge)

Or add `https://github.com/haberda/hassio_addons_edge` under
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.

## Add-ons

| Add-on | Architectures | Source |
| --- | --- | --- |
| [Signal Messenger](signal_messenger/README.md) | `amd64`, `aarch64` | [haberda/signal-addon](https://github.com/haberda/signal-addon) |

## Notes

The add-on folders are synced automatically from their source repositories.
Open issues and pull requests there, not here.

All testing is done on an x86 Debian machine. If you have problems on
`aarch64`, please report them, and be ready to help test.
