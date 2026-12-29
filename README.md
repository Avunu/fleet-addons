<!-- odoo-nix:begin header -->

<div align="center">

<img src="shop_vehicle_catalog/static/description/icon.svg" width="80" alt="">

# Avunu fleet addons

US vehicle makes, models and VIN decoding for Odoo Fleet

[![CI](https://github.com/Avunu/fleet-addons/actions/workflows/ci.yml/badge.svg?branch=18.0)](https://github.com/Avunu/fleet-addons/actions/workflows/ci.yml)
[![License: AGPL-3](https://img.shields.io/badge/license-AGPL--3-blue)](LICENSE)
[![Odoo 18.0](https://img.shields.io/badge/Odoo-18.0-blue)](https://github.com/odoo/odoo/tree/18.0)
[![Documentation](https://img.shields.io/badge/docs-docs.avunu.net-blue)](https://docs.avunu.net/fleet-addons/)

</div>

<!-- odoo-nix:end header -->

## Overview

These addons fill in vehicle data that Odoo's Fleet app leaves to typing. They build on Odoo's core `fleet` module and need nothing from OCA.

<!-- odoo-nix:begin addons -->

## Addons

### [Shop Vehicle Catalog](shop_vehicle_catalog/README.md)

`shop_vehicle_catalog`

A US vehicle make/model catalog for Odoo 18 Fleet, covering light-duty autos and Class
6-8 commercial trucks, with a Year/Make/Model picker on the vehicle form.

### [Shop Vehicle VIN Decode](shop_vehicle_vin/README.md)

`shop_vehicle_vin`

Fills a vehicle in from its VIN using the [NHTSA vPIC](https://vpic.nhtsa.dot.gov/api/)
decoder — a free US government service that needs no credentials.

<!-- odoo-nix:end addons -->

<!-- odoo-nix:begin installation -->

## Installation

In a project built with [odoo-nix](https://github.com/Avunu/odoo-nix):

```sh
odoo module add Avunu/fleet-addons 18.0-release
```

Anywhere else, clone the repository and add it to your `addons_path`:

```sh
git clone --branch 18.0-release https://github.com/Avunu/fleet-addons.git
```

Each addon is also a zip and a wheel on the [releases page](https://github.com/Avunu/fleet-addons/releases).

<!-- odoo-nix:end installation -->

<!-- odoo-nix:begin support -->

## Support

- Documentation: [docs.avunu.net/fleet-addons/](https://docs.avunu.net/fleet-addons/)
- Bug reports and questions: [GitHub issues](https://github.com/Avunu/fleet-addons/issues)
- E-mail: <mail@avu.nu>

<!-- odoo-nix:end support -->

<!-- odoo-nix:begin development -->

## Development

```sh
direnv allow         # or: nix develop --no-pure-eval
devenv up            # PostgreSQL, Odoo and Mailpit
odoo db provision    # a database with every addon here installed
odoo test shop_vehicle_catalog
```

Pull requests go to `18.0`. The managed files, checks and release flow are described in the [standards documentation](https://docs.avunu.net/odoo-nix/docs/standards/).

<!-- odoo-nix:end development -->

## Third-party material

The make and model data in `shop_vehicle_catalog` is generated from [open-vehicle-db](https://github.com/plowman/open-vehicle-db), which takes it from the NHTSA vPIC API (US government data, public domain).

<!-- odoo-nix:begin license -->

## License

AGPL-3, Copyright (c) Avunu LLC → [LICENSE](LICENSE)

<!-- odoo-nix:end license -->
