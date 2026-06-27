# WebTiles: Modern Tile Storage Format

[![License](https://img.shields.io/github/license/eak1mov/webtiles)](https://github.com/eak1mov/webtiles/blob/main/LICENSE)
[![C++](https://img.shields.io/badge/C++-white?style=flat&logo=c%2B%2B&logoColor=659AD2)](https://github.com/eak1mov/webtiles-cpp)
[![Go](https://img.shields.io/badge/Go-white?logo=go&logoColor=00ADD8)](https://github.com/eak1mov/go-libtiles)
[![Lua](https://img.shields.io/badge/Lua-white?logo=lua&logoColor=00007F)](https://github.com/eak1mov/webtiles-lua)
[![JavaScript](https://img.shields.io/badge/JavaScript-323330.svg?logo=javascript&logoColor=F7DF1E)](https://github.com/eak1mov/webtiles-js)

WebTiles is a high-performance file format designed for storing and serving large collections of map tiles (both raster and vector).  
It is a single-file container that enables extremely fast random access, addressing some limitations of formats like PMTiles, MBTiles, and traditional file-per-tile storage.  
The format is defined by a FlatBuffers schema for portability. Currently available implementations: [C++](https://github.com/eak1mov/webtiles-cpp) | [Go](https://github.com/eak1mov/go-libtiles) | [JavaScript](https://github.com/eak1mov/webtiles-js) | [Lua](https://github.com/eak1mov/webtiles-lua)


## Features

- **Single-File Container**: Stores all tiles in one file, making them easy to manage, copy, and distribute.
- **Fast Random Access**: Designed with high-concurrency server environments in mind (50k+ RPS).
- **Portable**: The format is defined by a language-agnostic [FlatBuffers](https://flatbuffers.dev/) schema.
- **Efficient Storage**: Supports multiple index formats (Plain, Sparse) optimized for different data distributions.
- **Tile Deduplication**: Identical tiles are stored only once, reducing file size for datasets with repetitive content (such as empty ocean tiles).
- **Extensible**: Supports custom metadata sections.


## Format Overview

A WebTiles file consists of four sections:

- **Header**: A small, fixed-size section at the beginning of the file. It contains the magic number, version, and offsets/sizes for other sections.
- **Data Section**: A contiguous blob of deduplicated tile data. Each unique tile is stored here sequentially.
- **Index Section**: This section contains the logic to map a `(z, x, y)` tile coordinate to its location and size within the Data Section. The structure of this section depends on the `IndexFormat` chosen during creation.
- **Metadata Section**: Custom data in a user-defined format.

See also: [FlatBuffers schema](webtiles/fbs), [Whitepaper](https://habr.com/ru/companies/yandex/articles/1013916/).


## Performance comparison (webtiles-lua)

Hardware configuration: AMD EPYC 9654, 96 CPU, 25 GbE network. Datasets were stored in tmpfs.  
Load profile is based on requests from OSM [tile_logs](https://planet.openstreetmap.org/tile_logs/).

| Tile Storage Format  | small_z14                  | medium_z12               | large_z15                |
|----------------------|----------------------------|--------------------------|--------------------------|
| WebTiles (Basic)     | 100k+ RPS, 24 Gbps, 7 CPU  | 59k RPS, 25 Gbps, 9 CPU  | 80k RPS, 25 Gbps, 7 CPU  |
| WebTiles (Sparse)    | 100k+ RPS, 24 Gbps, 19 CPU | 59k RPS, 25 Gbps, 14 CPU | 80k RPS, 25 Gbps, 42 CPU |
| static files z/x/y   | 100k+ RPS, 24 Gbps, 5 CPU  | 59k RPS, 25 Gbps, 5 CPU  | fail¹                    |
| mbtileserver v0.11.0 | 51k RPS, 12 Gbps, 46 CPU   | 32k RPS, 14 Gbps, 36 CPU | 40k RPS, 13 Gbps, 52 CPU |
| go-pmtiles v1.29.1   | 38k RPS, 9 Gbps, 14 CPU    | 29k RPS, 12 Gbps, 17 CPU | 36k RPS, 11 Gbps, 13 CPU |

¹ _Ran out of inodes due to too many files._  

`large_z15` — tiles from `20251229.pmtiles`, `~120 GiB`.  
`medium_z12` — tiles from `20251229.pmtiles`, zooms 0-12 only, `~16 GiB`.  
`small_z14` — tiles from `2024-12-27-netherlands.mbtiles`, 52071 tiles, `~650 MiB`.  
