# Forest to City · airborne lidar point clouds

Three interactive, phone-friendly scenes built from public USGS 3DEP airborne lidar. Open a scene directly:

| Scene | Interactive viewer | Full-density clip | Browser sample |
| --- | --- | ---: | ---: |
| Redwood Creek forest, California | [Open Redwood Creek](https://redwood-creek-lidar-forest.matwmullin.chatgpt.site) | 61.87 million returns | 449,443 |
| Big Sur forest, California | [Open Big Sur](https://big-sur-lidar-forest.matwmullin.chatgpt.site) | 7.78 million returns | 350,566 |
| Downtown San Francisco | [Open San Francisco](https://san-francisco-lidar-city.matwmullin.chatgpt.site) | 25.69 million returns | 443,190 |

<a href="https://redwood-creek-lidar-forest.matwmullin.chatgpt.site"><img src="covers/redwood.png" width="32%" alt="Redwood Creek lidar canopy"></a> <a href="https://big-sur-lidar-forest.matwmullin.chatgpt.site"><img src="covers/big-sur.png" width="32%" alt="Big Sur lidar forest"></a> <a href="https://san-francisco-lidar-city.matwmullin.chatgpt.site"><img src="covers/san-francisco.png" width="32%" alt="San Francisco lidar cityscape"></a>

The [`previews/`](previews/) folder contains self-contained HTML copies with sampled points and bundled rendering code. Download a file to view it offline in a WebGL-capable browser. The full-density LAZ clips are too large for this repository; source EPT URLs, clip bounds, and classification counts are recorded in [`metadata/`](metadata/).

Redwood Creek uses a 2022 USGS 3DEP survey, Big Sur a 2018 USGS 3DEP FEMA Region 9 survey, and San Francisco a 2023 USGS 3DEP survey. The forest viewer heights use terrain context from [NASA ORNL DAAC collection 2523](https://doi.org/10.3334/ORNLDAAC/2523). The NASA raster products are separate from the USGS point returns. Colors show approximate height above local ground. The displays are visualizations, with sampled returns for phone performance.

This is an independent project and is not endorsed by USGS or NASA.
