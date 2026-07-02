# rodentQ

A Python toolkit for analyzing social behavior in rodents using motion-capture data and keypoint tracking.

## Overview

**rodentQ** processes DeepLabCut (DLC) multi-animal tracking outputs to extract, quantify, and characterize social behaviors. It identifies interaction patterns between two animals (stimulus and test) and generates detailed behavior reports with initiator analysis, touch classification, and temporal event tracking.

## Features

- **Multi-Animal Tracking Support**: Handles DeepLabCut 4-level multi-animal CSV outputs
- **Data Cleaning & Smoothing**:
  - Two-tier likelihood filtering (soft/hard thresholds)
  - Kalman filtering for long data gaps
  - Savitzky-Golay smoothing (only within bad regions to preserve good data)
- **Behavior Detection**:
  - Nose-to-nose contact
  - Directed sniffing (nose-to-tail, nose-to-body)
  - Side-by-side positioning
  - Diametrical (opposite) positioning
  - Following behavior with movement analysis
  - Idle and locomotion classification
- **Social Interaction Analysis**:
  - Contact initiator determination (movement-based pre-contact analysis)
  - Touch type classification
  - Event merging and temporal analysis
  - Complexity scoring for multi-behavior interactions
- **Parallel Processing**: Uses joblib for efficient batch file processing

- 3 more updates to follow soon
