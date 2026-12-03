# ZONEX

**Smart-City Civic Intelligence Platform**

> *Smarter Mobility. Greener Cities. Better Futures.*

**Primary Track:** Urban Mobility  
**Project Status:** Pre-development (hackathon project). This document describes the intended design and scope.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Core Modules](#core-modules)
- [Workflow](#workflow)
- [Civic Priority Model](#civic-priority-model)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [API Design](#api-design)
- [Data Model](#data-model)
- [MVP Scope](#mvp-scope)
- [Data Reliability, Privacy and Limitations](#data-reliability-privacy-and-limitations)
- [Expected Impact](#expected-impact)
- [Team](#team)
- [Long-Term Vision](#long-term-vision)

---

## Overview

ZONEX is an AI-powered, geospatial civic intelligence platform designed to help citizens understand city problems, report civic issues, discover nearby public facilities and identify areas that need attention.

It connects three forms of intelligence:

| Intelligence | Question it addresses |
|---|---|
| **Location** | Where are the problems? |
| **Artificial** | What are the problems, and which need attention? |
| **Community** | What are citizens reporting, validating and helping resolve? |

ZONEX is designed as a single connected platform, with modules that share location data, backend APIs and a common data model.

## Problem Statement

Cities face interconnected challenges such as potholes, damaged roads, garbage hotspots, waterlogging, broken streetlights, traffic congestion, accessibility barriers and difficulty discovering nearby public services.

Civic reports are often fragmented, which makes it difficult to see where problems are concentrated, identify recurring issues, detect duplicate complaints and prioritize action. Commuters also need better access to information about public transport and nearby facilities, while environmental concerns such as waterlogging and waste accumulation can further disrupt urban movement and quality of life.

ZONEX addresses this by bringing civic reporting, geographical information, AI-assisted analysis, nearby-service discovery and community participation into one platform.

## Core Modules

### 1. Geospatial Intelligence and Civic Heat Map

- Interactive civic heat map with layers, filters, legends and ward boundaries
- Mapping of garbage hotspots, waterlogging, streetlight issues and road damage
- Accessibility and traffic congestion maps
- Historical heat map
- Ward-wise comparison

### 2. Civic Reporting and Community

- Live issue reporting with photo evidence
- Pothole detection support
- Issue severity scoring
- Duplicate complaint detection
- AI-assisted civic report generation
- Community voting and issue status tracking
- Report history and before-and-after comparison

### 3. Nearby Places and Navigation

- **Transit:** bus stops, metro stations, railway stations and public transport information
- **Vehicle services:** public parking, petrol pumps and EV charging stations
- **Public facilities:** toilets, hospitals, police stations, fire stations and parks
- Location-based search, distance display, map markers and directions

### 4. AI and Intelligence

- AI civic assistant
- Image recognition and voice reporting
- Priority detection
- Duplicate-location clustering
- Problem prediction
- AI-assisted classification and interpretation
- Multilingual interface

## Workflow

1. A citizen submits an issue with a description and, where available, a photograph or voice input.
2. The platform records the category, geographical coordinates and supporting information.
3. The backend validates the submission.
4. Similar reports are grouped into location-based clusters to identify duplicates and recurring issues.
5. AI assists with image classification, report processing and priority analysis.
6. Area-level priority scores are calculated and displayed on the civic heat map.
7. Citizens participate through voting, verification and status tracking.
8. Users explore nearby public facilities and transport locations.

## Civic Priority Model

ZONEX is designed around a transparent, weighted scoring model:

```
Priority Score = (Severity × 0.40) + (Frequency × 0.30) + (Recurrence × 0.20) + (Community Validation × 0.10)
```

Each factor is measured on a scale of 0 to 100.

| Factor | Weight |
|---|---|
| Severity | 40% |
| Frequency of complaints | 30% |
| Recurrence over time | 20% |
| Community validation | 10% |

| Priority Category | Score Range |
|---|---|
| High | 70 and above |
| Medium | 40 to below 70 |
| Low | Below 40 |

> The score is intended to support prioritization. It does not represent an official government priority or a confirmed prediction.

## System Architecture

All four modules communicate through a central FastAPI backend, using shared APIs and consistent data structures.

```mermaid
flowchart TD
    U[Citizen] --> F[Web Frontend<br/>Next.js, React, Leaflet]
    F --> B[FastAPI Backend]
    F --> A[Firebase Authentication]
    B --> D[(Cloud Firestore)]
    B --> S[Firebase Storage]
    B --> AI[Gemini API<br/>Vision and Speech Models]
    F --> M[OpenStreetMap Data]
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Next.js |
| Styling | Tailwind CSS |
| Maps | Leaflet.js |
| Map Data | OpenStreetMap |
| Backend | Python, FastAPI |
| Database | Firebase Firestore |
| File Storage | Firebase Storage |
| Authentication | Firebase Authentication |
| AI Services | Gemini API, vision and speech models |
| Deployment Target | Vercel (frontend), Google Cloud Run (backend) |

## API Design

| Area | Endpoints |
|---|---|
| Issues | `/api/issues`, `/api/issues/report`, `/api/issues/{id}/vote`, `/api/issues/{id}/status` |
| Mapping | `/api/heatmap`, `/api/wards`, `/api/history` |
| Places and Transport | `/api/places/nearby`, `/api/transport` |
| AI Services | `/api/ai/image`, `/api/ai/chat`, `/api/ai/voice`, `/api/ai/prediction`, `/api/ai/priority` |

## Data Model

| Collection | Contents |
|---|---|
| `users` | User details, roles and language preferences |
| `civic_issues` | Category, coordinates, severity, description, status, ward and timestamps |
| `issue_images` | Image references and upload details |
| `votes` | User votes on issues |
| `wards` | Ward boundaries and summary statistics |
| `public_places` | Place names, categories, coordinates and source details |
| `issue_history` | Status changes and timestamps |
| `ai_analysis` | Detected categories, confidence, model version and output |
| `traffic_data` | Location, congestion level, source and timestamp |
| `predictions` | Area, issue category, period, estimated risk and model version |

## MVP Scope

- [ ] Interactive civic heat map
- [ ] Live issue reporting
- [ ] AI image recognition
- [ ] Issue severity score
- [ ] Nearby bus stops
- [ ] Duplicate complaint detection
- [ ] Issue status tracking
- [ ] AI civic assistant
- [ ] Ward-wise comparison
- [ ] Multilingual interface

## Data Reliability, Privacy and Limitations

- AI assists classification and interpretation, and uncertain results should remain open to human correction.
- Heat-map scores are to be based on complaint records and validation, never fabricated data.
- Duplicate votes and suspicious reports require controls.
- Data freshness and verified or unverified report status should be clearly visible.
- OpenStreetMap and Overpass coverage can vary by location.
- Real-time bus positions, parking availability and traffic conditions depend on suitable official or licensed data feeds.
- Predictions are estimates, especially where historical data is limited.
- Location access and photo uploads require user permission, and data collection should be limited to what is necessary.
- Dedicated carbon-emissions measurement and validated climate forecasting are outside the current scope and are possible future extensions.

## Expected Impact

- Make civic problems easier to discover and understand geographically
- Help identify recurring infrastructure and environmental concerns
- Support better-informed urban mobility decisions
- Make civic reporting more accessible through image, voice and multilingual workflows
- Reduce duplicate reports and improve visibility into issue status
- Encourage community participation and data-informed prioritization
- Provide a foundation adaptable to different cities

## Team

| Member | Responsibility |
|---|---|
| **Rima** | Geospatial and Heat Map: interactive maps, issue layers, historical views, accessibility, traffic layers and ward comparison |
| **Bhagyashree** | Civic Reporting and Community: reporting workflow, image uploads, severity, duplicate checks, voting and status tracking |
| **Suyog** | Nearby Places and Navigation: geolocation, place search, public facilities, distances, directions and transport information |
| **Shreyas** | AI and Intelligence: civic assistant, image recognition, voice reporting, priority detection, clustering, prediction and multilingual support |

## Long-Term Vision

ZONEX aims to become a unified civic and urban intelligence platform that helps communities understand their cities, identify mobility and infrastructure challenges, surface environmental concerns and support more sustainable, accessible and responsive urban development.
