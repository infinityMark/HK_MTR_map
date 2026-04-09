# HK_MTR_map
3D interactive HK MTR map using Cesium.js &amp; CSDI Open Data. Features 3D station structures, color-coded line polylines (Kwun Tong, Tsuen Wan, Island, East Rail, etc.), and a dynamic bilingual UI. Visualizing urban railway infrastructure through real-time GIS data integration.

# HK MTR 3D Interactive Map (HK_MTR_map)

An immersive 3D visualization of the Hong Kong MTR network built with **Cesium.js**. This project leverages open spatial data to render station structures and connect them into a comprehensive, color-coded railway system.

## 🚀 Features

- **3D Station Polygons**: Real-time rendering of MTR station building footprints using WFS GML/GeoJSON data.
- **Full Network Connectivity**: Visualization of all major MTR lines with official color schemes:
  - 🟢 Kwun Tong Line, 🔴 Tsuen Wan Line, 🔵 Island Line
  - 🟣 Tseung Kwan O Line, 🟠 Tung Chung Line, 💗 Disneyland Resort Line
  - 🧪 Airport Express, ❄️ East Rail Line, 🟤 Tuen Ma Line, 🌳 South Island Line
- **Intelligent Labeling**: Dynamic station names (EN/繁) that adjust visibility based on camera altitude.
- **Vertical Interchanges**: Accurate 3D offsets at interchange stations (like Admiralty) to visualize multiple lines overlapping.
- **Bilingual Support**: Toggle between English and Traditional Chinese UI.

## 🛠️ Tech Stack

- **Engine**: [Cesium.js](https://cesium.com/platform/cesiumjs/)
- **Data Source**: [CSDI (Common Spatial Data Infrastructure)](https://portal.csdi.gov.hk/)
- **API**: 3D Indoor MTR Station Map (WFS Service)
- **Language**: JavaScript, HTML5, CSS3

## 📊 Data Metadata

This project utilizes official open data provided by the Hong Kong Government:

| Category | Details |
| :--- | :--- |
| **Provider** | Lands Department / MTR Corporation |
| **Dataset** | [3D Indoor MTR Station Map](https://portal.csdi.gov.hk/csdi-webpage/apidoc/3d-indoor-mtr-station-map) |
| **API Endpoint** | `https://mapapi.hkmapservice.gov.hk/ogc/wfs/indoor/mtr_venue_polygon` |
| **Coordinate System** | WGS84 (EPSG:4326) |

## 📦 Getting Started

1. **Clone the repository**:
   ```bash
   git clone [https://github.com/YourUsername/HK_MTR_map.git](https://github.com/YourUsername/HK_MTR_map.git)
