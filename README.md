# AQUAROUTE
### AI-Powered Urban Flood Intelligence & Emergency Accessibility Platform

AquaRoute is an end-to-end geospatial AI platform designed to identify potential urban flood-affected areas using satellite imagery and deep learning, analyse exposed infrastructure, and assess potential disruptions to emergency accessibility.

## Project Objectives

- Process Sentinel-1 SAR satellite imagery.
- Train and evaluate deep-learning models for flood segmentation.
- Generate georeferenced flood prediction layers.
- Analyse potentially exposed roads, hospitals and other infrastructure.
- Model road-network connectivity and potential emergency accessibility disruptions.
- Provide an interactive web dashboard for visualisation and analysis.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python, JavaScript, TypeScript, SQL |
| Machine Learning | NumPy, Pandas, Scikit-learn |
| Deep Learning | PyTorch, CNN, U-Net |
| Geospatial | Rasterio, GeoPandas, Shapely, PyProj |
| Satellite Data | Sentinel-1 SAR, Sen1Floods11, UrbanSARFloods |
| Mapping & Networks | OpenStreetMap, OSMnx, NetworkX |
| Backend | FastAPI, Pydantic |
| Database | PostgreSQL, PostGIS |
| Frontend | React, TypeScript, Tailwind CSS, Leaflet |
| Engineering | Git, GitHub, Docker, Testing, System Design |

*Technologies listed are planned components; implementation and usage will be documented as the project progresses.*

## Core Architecture

Satellite Data → Preprocessing → Flood Segmentation Model → Geospatial Flood Layers → Infrastructure Exposure Analysis → Road Network Accessibility Analysis → Backend APIs → Interactive Dashboard

## Project Status

**Phase 1 — Environment Setup and Repository Initialization**

- [x] Python 3.12 development environment
- [x] Virtual environment and pip setup
- [x] Git repository initialization
- [x] `.gitignore` configuration
- [ ] Dataset exploration
- [ ] Model development
- [ ] Geospatial analysis
- [ ] Backend and database
- [ ] Frontend and integration
- [ ] Testing and deployment

## Important Note

AquaRoute is a research and decision-support prototype. Identifying potentially flood-affected roads does not establish that those roads are officially closed or impassable.

## Author

Satveek Verma  
B.Tech CSE (Data Science)  
Bangalore Institute of Technology
