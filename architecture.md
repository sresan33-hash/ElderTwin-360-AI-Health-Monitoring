# ElderTwin 360 – Proposed System Architecture

## 1. Architecture Overview

ElderTwin 360 proposes a smartphone-assisted elderly health monitoring framework integrating physiological data acquisition, signal preprocessing, feature extraction and AI-based health analysis.

The architecture is designed to explore how multiple data sources can contribute to a unified health-monitoring approach.

## 2. System Workflow

### Stage 1: Data Acquisition

The proposed system uses multiple input sources:

- Smartphone camera and flash: Photoplethysmography (PPG) signal acquisition.
- Accelerometer: Physical activity and movement monitoring.
- Temperature sensor: Body temperature measurements.
- Manual input: Food intake and medication information.

### Stage 2: Signal Preprocessing

The acquired physiological signals are intended to undergo:

- Noise filtering.
- Baseline calibration.
- Signal preparation for feature extraction.

### Stage 3: Feature Extraction

Potential features include:

- Pulse rate.
- Heart-rate variability.
- Activity-related measurements.
- Temperature trends.
- Nutrient-related proxy indicators.

### Stage 4: AI-Based Analysis

The proposed analytical layer explores the integration of physiological and activity-related information to generate health-related insights.

Potential functions include:

- Health-risk assessment.
- Personalized dietary recommendations.
- Identification of patterns requiring further attention.

### Stage 5: Output and Recommendations

The intended outputs include:

- Smartphone-based health dashboard.
- Personalized lifestyle and dietary recommendations.
- Caregiver notifications for potential health concerns.

## 3. Conceptual Data Flow

```mermaid
flowchart TD
    A[Data Acquisition]
    A1[Smartphone Camera and Flash - PPG]
    A2[Accelerometer]
    A3[Temperature Sensor]
    A4[Manual Food and Medication Input]

    B[Signal Preprocessing]
    C[Feature Extraction]
    D[Proposed AI-Based Analysis]
    E[Health Insights and Risk Assessment]
    F[Personalized Recommendations]
    G[Smartphone Health Dashboard]
    H[Caregiver Alerts]

    A --> A1
    A --> A2
    A --> A3
    A --> A4

    A1 --> B
    A2 --> B
    A3 --> B
    A4 --> D

    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
```

## 4. Architecture Status and Limitations

This architecture represents the proposed system design developed as part of the 2025 research concept.

The complete integrated system was not implemented or experimentally validated. The diagram illustrates the intended data flow and functional components rather than a verified operational system.

## 5. Future Development

- Integration of biomedical sensors.
- Development of a functional smartphone-based monitoring application.
- Implementation of signal-processing algorithms.
- Evaluation of AI-based analytical methods.
- Testing and validation using appropriate physiological datasets.
