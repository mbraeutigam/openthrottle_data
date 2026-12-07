# OpenThrottle data

World packages for [OpenThrottle](https://github.com/mbraeutigam/openthrottle), an arcade racing game on real
streets. This repository holds no code: each [release](https://github.com/mbraeutigam/openthrottle_data/releases)
carries a `catalog.json` and one `<track id>.zip` per track. The game reads the catalog of the latest release,
downloads a track's package on the first tap and checks its SHA-256. Without a package it builds the world itself.

A package holds the world mesh (`.glb`), the street furniture (`.props.json`), the compiled track (`.json`) and the
builder version (`.version`). They are made by the pipeline's `package` command from the main repository.

## License

The packages contain data from OpenStreetMap and are made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Map data © OpenStreetMap contributors, https://www.openstreetmap.org/copyright

Terrain produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018
provided under COPERNICUS by the European Union and ESA; all rights reserved.
