# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-08-05
### Added
- End-to-end body shape classification inference script.
- Support for multi-angle input images with automatic pose alignment.
### Changed
- Optimized measurement matrix computation for faster response time.
- Updated documentation with setup instructions and sample input requirements.

## [0.2.0] - 2024-07-28
### Added
- Bounding box ratio extraction module for shoulder-to-waist-to-hip proportions.
- Aspect ratio normalization logic to handle varying camera distances.
### Changed
- Improved contour smoothing filter to reduce edge noise on background artifacts.

## [0.1.0] - 2024-07-15
### Added
- Initial research and mathematical formulation for anthropometric measurements.
- Contour boundary approximation algorithms for human silhouette detection.
- Core data processing scripts for image dimension normalization.