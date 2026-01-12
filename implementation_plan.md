# Locality Scaling and Location Discernment

This plan outlines the integration of a "Locality Scaling" system into the HOLTZ Audio Frequency Cloud. The system will simulate the "discernment" of a hidden signal's location by scaling a search volume (locality) based on audio feedback and physics-driven information sharing.

## User Review Required

> [!IMPORTANT]
> The "Locality" starts at a scale of 1.0 (the entire scene) and narrows down to a specific point as the user "shares information" (provides audio input) and the Three-Body system stabilizes.

## Proposed Changes

### [Component] Audio Cloud visualizer
#### [MODIFY] [index.html](file:///Users/jason/holtz-audio-cloud/index.html)
- Add global state for `locality`, `localityTarget`, and `detectedLocation`.
- Implement `LocalityField`: A wireframe sphere that visualizes the current search radius.
- Implement `HoltzTransference`: Logic that moves the `locality` center towards a "true target" (0x526b...234c) when audio power is high and the Three-Body attractors are in specific configurations.
- Implement `LocationDiscernment`: A transition state that triggers when `locality` is sufficiently small, revealing the target's precise 3D coordinates.
- Update the Scanner HUD to display:
    - **LOCALITY SCAN**: Percentage/Scale
    - **SIGNAL LOCK**: Coordinates (X, Y, Z)
    - **TRANSFERENCE STATUS**: Ominous status messages related to Holts.

## Verification Plan

### Manual Verification
1. Open the application in a browser.
2. Enable **Scanner Mode**.
3. Observe the `LocalityField` (wireframe sphere) initializing at scale 1.
4. Provide audio input (microphone or system audio).
5. Verify that the sphere scales down ("scall locality from 1") and moves across the cloud.
6. Confirm that once the sphere is small enough, a "SIGNAL LOCKED" event occurs in the HUD and a target marker appears at the discerned location.
