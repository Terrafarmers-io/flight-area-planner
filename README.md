# Flight Area Planner

Built files of the Terrafarmers Flight Area Planner, served by GitHub Pages at
https://flight-area-planner.terrafarmers.io/

This repository is written automatically on every release: do not edit it by hand.
The source code lives in a private repository.

The `osm/` folder holds map data (power lines, roads and water points of Portugal) from
OpenStreetMap, © OpenStreetMap contributors, available under the
Open Database License (ODbL): https://www.openstreetmap.org/copyright.
It is extracted weekly from the Geofabrik download of Portugal.

The `dem/` folder holds terrain heights of Portugal adapted from the Copernicus DEM GLO-30 (rounded to
0.5 m and cut into tiles): produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence
and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.
The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for
any use of the Copernicus WorldDEM-30. See `dem/LICENSE.txt`. The 3D view also reads coarser copies of these
heights (`dem/o4`, `dem/o16`, `dem/o64`) and a coarse layer reaching past the border (`dem/w16`), from the same
source and under the same notices.

The 3D view uses CesiumJS (https://cesium.com/platform/cesiumjs/), © Cesium GS, Inc. and contributors,
under the Apache License 2.0: see `cesium/LICENSE.md`, which also lists the third-party libraries it includes.

© Terrafarmers · https://www.terrafarmers.io
