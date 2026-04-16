# Implementation Plan: Darts Camera Scorer

## Overview

This implementation plan breaks down the Darts Camera Scorer feature into discrete coding tasks. The feature uses a two-stage TFLite inference pipeline (Board_Detector + Dart_Tip_Detector) with manual fallbacks, homography-based coordinate transformation, and comprehensive game state management. All tasks build incrementally, with property-based tests integrated throughout to validate correctness properties from the design document.

The implementation follows Flutter/Dart best practices with Riverpod state management, freezed for immutable state, and a feature-first folder structure.

---

## Tasks

- [ ] 1. Set up project dependencies and folder structure
  - Add required packages to `pubspec.yaml`: `camera`, `tflite_flutter`, `shared_preferences`, `permission_handler`
  - Create feature folder structure: `lib/features/darts_camera_scorer/` with subfolders: `data/`, `domain/`, `presentation/`
  - Create placeholder asset folders: `assets/models/` for TFLite models
  - Update `pubspec.yaml` to declare model assets under `flutter.assets`
  - Create test folder structure mirroring `lib/` under `test/features/darts_camera_scorer/`
  - _Requirements: All requirements (infrastructure setup)_

- [ ] 2. Implement Homography Matrix data model and transformations
  - [ ] 2.1 Create `HomographyMatrix` class with 3×3 matrix storage
    - Implement `transform()` method for forward transformation (image → board space)
    - Implement `inverse()` method using cofactor matrix inversion
    - Implement `toJson()` and `fromJson()` for persistence
    - Add validation to ensure 3×3 matrix structure
    - _Requirements: 12.1, 12.2_
  
  - [ ]* 2.2 Write property test for corner point transformation accuracy
    - **Property 19: Homography Corner Point Accuracy**
    - **Validates: Requirements 12.1**
    - Generate 100 random sets of 4 corner points forming valid quadrilaterals
    - Compute homography matrix using Direct Linear Transform (DLT) algorithm
    - Verify transformed points match canonical corners [(-1, -1), (1, -1), (1, 1), (-1, 1)] within ±0.01 tolerance
  
  - [ ]* 2.3 Write property test for round-trip identity
    - **Property 20: Homography Round-Trip Identity**
    - **Validates: Requirements 12.2**
    - Generate 100 random normalized coordinates within board boundary (radius ≤ 1.0)
    - Apply inverse transform then forward transform
    - Verify result matches original within ±0.001 tolerance
  
  - [ ]* 2.4 Write unit tests for known homography cases
    - Test specific corner points → expected matrix values
    - Test edge case: nearly collinear points
    - Test edge case: very small quadrilateral

- [ ] 3. Implement Score Calculator with dartboard geometry
  - [ ] 3.1 Create `ScoreCalculator` class with dartboard geometry constants
    - Define BDO/WDF standard dimensions: bullseye (radius ≤ 0.0635), outer bull (0.0635 < r ≤ 0.158), triple ring (0.495 < r ≤ 0.535), double ring (0.835 < r ≤ 0.885)
    - Define segment order: `[6, 13, 4, 18, 1, 20, 5, 12, 9, 14, 11, 8, 16, 7, 19, 3, 17, 2, 15, 10]`
    - Implement `calculateScore(Offset normalizedCoordinate)` method
    - Implement angle calculation with 9° rotation to align 20 at top
    - Implement `calculateScores(List<Offset>)` for multiple darts
    - _Requirements: 8.2, 8.3, 8.4, 8.5_
  
  - [ ]* 3.2 Write property test for score validity and boundary handling
    - **Property 10: Score Validity and Boundary Handling**
    - **Validates: Requirements 8.2, 8.3, 8.5**
    - Generate 100 random normalized coordinates (both inside and outside board)
    - Verify all scores are in valid set {0, 1-20, 25, 50, doubles 2-40, triples 3-60}
    - Verify coordinates with radius > 0.885 always score 0
  
  - [ ]* 3.3 Write property test for determinism
    - **Property 21: Score Calculator Determinism**
    - **Validates: Requirements 12.3**
    - Generate 100 random coordinates
    - Call `calculateScore()` 10 times for each coordinate
    - Verify all calls return identical score
  
  - [ ]* 3.4 Write property test for score coverage (surjectivity)
    - **Property 22: Score Coverage**
    - **Validates: Requirements 12.4**
    - For each valid score in dartboard score set, construct a coordinate that should produce that score
    - Verify Score_Calculator returns expected score for all valid scores
  
  - [ ]* 3.5 Write unit tests for specific dartboard positions
    - Test bullseye center (0, 0) → 50 points
    - Test outer bull edge (0, 0.1) → 25 points
    - Test triple 20 at top (0, -0.515) → 60 points
    - Test double 20 at top (0, -0.86) → 40 points
    - Test just outside board (0, 0.9) → 0 points

- [ ] 4. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement Game Controller with 501 game logic
  - [ ] 5.1 Create game state models using freezed
    - Create `GameConfig` with player names, starting score, variant
    - Create `Player` model with name, remaining score, darts thrown
    - Create `GameState` with players list, current player index, throw history, status
    - Create `ThrowResult` union type: valid, bust, win
    - Create `ThrowHistory` model with player, scores, timestamp, override flags
    - _Requirements: 9.1, 9.2_
  
  - [ ] 5.2 Implement `GameController` class with state management
    - Implement `startGame(GameConfig)` to initialize game state
    - Implement `applyThrow(List<DartScore>)` with score subtraction logic
    - Implement bust detection: reject if new score < 0
    - Implement win detection: accept if new score == 0 AND final dart is double/bullseye
    - Implement `overrideScore()` for manual corrections
    - Implement `undoLastThrow()` to revert last throw
    - Implement turn rotation logic
    - _Requirements: 9.3, 9.4, 9.5, 9.7, 9.8_
  
  - [ ]* 5.3 Write property test for player count validation
    - **Property 12: Player Count Validation**
    - **Validates: Requirements 9.1**
    - Generate 100 random player counts from -10 to 20
    - Verify only 1-4 are accepted, all others rejected
  
  - [ ]* 5.4 Write property test for starting score initialization
    - **Property 13: Starting Score Initialization**
    - **Validates: Requirements 9.2**
    - Generate 100 random game configs with varying player counts (1-4)
    - Verify all players start at exactly 501
  
  - [ ]* 5.5 Write property test for score subtraction
    - **Property 14: Score Subtraction**
    - **Validates: Requirements 9.3**
    - Generate 100 random (player state, throw scores) pairs where throw is valid
    - Verify new score = old score - sum(throw scores)
  
  - [ ]* 5.6 Write property test for bust detection
    - **Property 15: Bust Detection and Rejection**
    - **Validates: Requirements 9.4**
    - Generate 100 random (player state, throw scores) pairs where sum > remaining
    - Verify all are rejected as bust and score is restored
  
  - [ ]* 5.7 Write property test for win condition detection
    - **Property 16: Win Condition Detection**
    - **Validates: Requirements 9.5**
    - Generate 100 random winning throws (sum = remaining, final dart is double/bullseye)
    - Verify all are detected as wins
  
  - [ ]* 5.8 Write property test for throw history recording
    - **Property 17: Throw History Recording**
    - **Validates: Requirements 9.7**
    - Generate 100 random throw sequences
    - Verify all throws appear in history in correct order
  
  - [ ]* 5.9 Write property test for manual override application
    - **Property 18: Manual Score Override Application**
    - **Validates: Requirements 9.8**
    - Generate 100 random (detected score, override score) pairs
    - Verify override value is used in game state update
  
  - [ ]* 5.10 Write unit tests for specific game scenarios
    - Test player at 32, throws [16, 8, D4] → win
    - Test bust scenario: player at 20, throws [20, 5, 10] → bust, score restored
    - Test invalid finish: player at 20, throws [20] (single) → bust
    - Test multi-player turn rotation with 3 players

- [ ] 6. Implement Persistence Service for calibration and game state
  - [ ] 6.1 Create `PersistenceService` using shared_preferences
    - Implement `saveCalibration(HomographyMatrix, CalibrationSource, timestamp)` with storage key `'darts_calibration'`
    - Implement `loadCalibration()` returning `PersistedCalibration?`
    - Implement `saveGameState(GameState)` with storage key `'darts_game_state'`
    - Implement `loadGameState()` returning `PersistedGameState?`
    - Add error handling for storage failures
    - _Requirements: 3.1, 3.3, 3.4, 13.1, 13.2, 13.3_
  
  - [ ]* 6.2 Write unit tests for persistence operations
    - Test calibration save and load round-trip
    - Test game state save and load round-trip
    - Test overwrite behavior on recalibration
    - Test graceful handling of storage failures

- [ ] 7. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Implement TFLite Runtime Service for model loading and inference
  - [ ] 8.1 Create `TFLiteRuntimeService` interface and implementation
    - Implement `loadBoardDetector()` to load model from `assets/models/board_detector.tflite`
    - Implement `loadDartTipDetector()` to load model from `assets/models/dart_tip_detector.tflite`
    - Cache interpreters for session lifetime
    - Implement `detectBoard(Uint8List imageBytes)` with preprocessing and postprocessing
    - Implement `detectDartTips(Uint8List imageBytes, Rect boardRegion)` with preprocessing and postprocessing
    - Implement `dispose()` to release interpreter resources
    - Add error handling for model load failures and inference errors
    - _Requirements: 1.1, 1.2, 1.6, 5.3, 5.8, 7.1, 7.2, 7.3, 7.4_
  
  - [ ]* 8.2 Write unit tests for TFLite service
    - Test model loading with mock interpreters
    - Test inference preprocessing (resize/normalize)
    - Test inference postprocessing (parse tensor outputs)
    - Test error handling for missing model files
    - Test resource disposal

- [ ] 9. Implement Camera Controller Service for camera access
  - [ ] 9.1 Create `CameraControllerService` interface and implementation
    - Implement `requestPermission()` using permission_handler
    - Implement `initialize()` for rear-facing camera with `ResolutionPreset.medium`
    - Implement `getPreviewWidget()` returning camera preview widget
    - Implement `captureFrame()` returning JPEG bytes
    - Implement `getResolution()` returning current camera resolution
    - Implement `dispose()` to release camera resources
    - Add error handling for permission denial, initialization failure, capture failure
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_
  
  - [ ]* 9.2 Write unit tests for camera service
    - Test permission request flow with mocked permission_handler
    - Test camera initialization with mocked camera controller
    - Test frame capture with mocked XFile
    - Test error handling for permission denial
    - Test resource disposal

- [ ] 10. Implement Calibration Service with auto and manual paths
  - [ ] 10.1 Create `CalibrationService` with auto-calibration logic
    - Implement `autoCalibrate(Uint8List frameBytes)` calling TFLiteRuntimeService
    - Filter Board_Detector results by confidence >= 0.80
    - Compute Homography_Matrix using Direct Linear Transform (DLT) algorithm from 4 corner points
    - Return `CalibrationResult.success` or `CalibrationResult.failure`
    - _Requirements: 1.1, 1.2, 1.5_
  
  - [ ] 10.2 Implement manual calibration logic
    - Implement `validateCornerPoints(List<Offset>)` to check for valid convex quadrilateral
    - Implement `manualCalibrate(List<Offset> cornerPoints)` computing Homography_Matrix
    - Reject inputs with fewer than 4 points
    - _Requirements: 2.1, 2.2, 2.3, 2.4_
  
  - [ ] 10.3 Integrate persistence into calibration service
    - Implement `saveCalibration()` calling PersistenceService
    - Implement `loadCalibration()` calling PersistenceService
    - Record calibration source (auto/manual) and timestamp
    - _Requirements: 3.1, 3.3, 3.4_
  
  - [ ]* 10.4 Write property test for high-confidence auto-calibration
    - **Property 1: High-Confidence Auto-Calibration**
    - **Validates: Requirements 1.2**
    - Generate 100 random Board_Detector results with confidence >= 0.80
    - Verify all produce valid Homography_Matrix
  
  - [ ]* 10.5 Write property test for low-confidence fallback trigger
    - **Property 2: Low-Confidence Fallback Trigger**
    - **Validates: Requirements 1.5**
    - Generate 100 random Board_Detector results with confidence < 0.80
    - Verify all trigger fallback path (no matrix computed automatically)
  
  - [ ]* 10.6 Write property test for manual calibration matrix computation
    - **Property 3: Manual Calibration Matrix Computation**
    - **Validates: Requirements 2.3**
    - Generate 100 random sets of 4 valid corner points
    - Verify all produce valid Homography_Matrix
  
  - [ ]* 10.7 Write property test for incomplete corner point rejection
    - **Property 4: Incomplete Corner Point Rejection**
    - **Validates: Requirements 2.4**
    - Generate 100 random inputs with 0-3 points
    - Verify all are rejected
  
  - [ ]* 10.8 Write property test for calibration persistence with metadata
    - **Property 5: Calibration Persistence with Metadata**
    - **Validates: Requirements 3.1, 3.3, 3.4**
    - Generate 100 random calibration results (mix of auto/manual)
    - Verify all are persisted with correct source and timestamp
    - Generate sequences of recalibrations, verify last one overwrites previous
  
  - [ ]* 10.9 Write unit tests for specific calibration scenarios
    - Test specific auto-calibration: known detection result → expected matrix
    - Test specific manual calibration: known 4 corners → expected matrix
    - Test persistence failure handling with mocked storage error

- [ ] 11. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Implement Detection Service with AI and fallback paths
  - [ ] 12.1 Create `DetectionService` with AI detection logic
    - Implement `detectDarts(Uint8List frameBytes)` method
    - Load persisted Homography_Matrix to get board region corners
    - Crop frame to board region bounding box
    - Call TFLiteRuntimeService.detectDartTips() on cropped image
    - Filter detections by confidence >= 0.60
    - Select top 3 detections by confidence
    - Transform cropped coordinates back to full frame coordinates
    - Return `DetectionResult.success` or `DetectionResult.failure`
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_
  
  - [ ] 12.2 Implement color segmentation fallback
    - Implement `detectDartsColorSegmentation(Uint8List frameBytes)` method
    - Convert cropped board region to HSV color space
    - Apply threshold to isolate foreground (dart) pixels
    - Find connected components and compute centroids
    - Return up to 3 largest components as dart tip positions
    - Apply same confidence threshold (0.60) and count limit (3)
    - _Requirements: 6.1, 6.3_
  
  - [ ]* 12.3 Write property test for detection filtering and limiting
    - **Property 6: Detection Filtering and Limiting**
    - **Validates: Requirements 5.4, 5.5**
    - Generate 100 random detection sets with varying counts (0-10) and confidences (0.0-1.0)
    - Verify output has at most 3 detections, all with confidence >= 0.60, sorted by confidence descending
  
  - [ ]* 12.4 Write property test for detection coordinate transformation
    - **Property 7: Detection Coordinate Transformation**
    - **Validates: Requirements 5.6**
    - Generate 100 random (cropped coordinate, crop offset) pairs
    - Verify transformed coordinate = cropped coordinate + crop offset
  
  - [ ]* 12.5 Write property test for fallback mode consistency
    - **Property 8: Fallback Mode Consistency**
    - **Validates: Requirements 6.3**
    - Generate 100 random color segmentation detection sets
    - Verify same filtering rules apply (confidence >= 0.60, max 3)
  
  - [ ]* 12.6 Write property test for detection order preservation
    - **Property 11: Detection Order Preservation**
    - **Validates: Requirements 8.4**
    - Generate 100 random lists of dart tip positions
    - Pass through Score_Calculator
    - Verify output score order matches input position order
  
  - [ ]* 12.7 Write unit tests for specific detection scenarios
    - Test specific detection: known dart positions → expected scores
    - Test no detections: empty result → empty score list
    - Test all low confidence: detections below 0.60 → empty result

- [ ] 13. Implement Overlay Renderer for visual feedback
  - [ ] 13.1 Create `OverlayRenderer` CustomPainter with overlay data models
    - Create `OverlayData` union type: calibration, detection, scanning
    - Create `DartMarker` model with position, score, isOverridden flag
    - Implement `paint()` method for calibration mode (draw quadrilateral)
    - Implement `paint()` method for detection mode (draw dart markers with score labels)
    - Implement `paint()` method for scanning mode (draw animated scanning indicator)
    - Implement coordinate mapping from pixel/normalized to canvas coordinates
    - Implement `shouldRepaint()` to minimize redraws
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6_
  
  - [ ]* 13.2 Write widget tests for overlay rendering
    - Test calibration overlay: quadrilateral drawn connecting 4 points
    - Test detection overlay: markers at dart positions with score labels
    - Test scanning overlay: animated indicator during auto-calibration
    - Test coordinate mapping: pixel coordinates correctly mapped to canvas coordinates

- [ ] 14. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 15. Implement Calibration Screen UI with Riverpod state management
  - [ ] 15.1 Create calibration state models and providers
    - Create `CalibrationState` with freezed: idle, scanning, detected, manual, success, error
    - Create `CalibrationNotifier` extending Riverpod's `Notifier`
    - Implement state transitions for auto-calibration flow
    - Implement state transitions for manual calibration flow
    - Wire CalibrationService, CameraControllerService, TFLiteRuntimeService via providers
    - _Requirements: 1.1, 1.3, 1.4, 2.1, 2.2, 2.6_
  
  - [ ] 15.2 Create `CalibrationScreen` widget
    - Display camera preview using CameraControllerService
    - Display overlay using OverlayRenderer
    - Add "Auto Calibrate" button triggering auto-calibration
    - Add "Manual Calibrate" button switching to manual mode
    - Handle tap events for manual corner point selection
    - Display confirmation prompt on successful auto-calibration
    - Display error messages on calibration failure
    - Navigate to game screen on successful calibration
    - _Requirements: 1.3, 1.4, 1.5, 2.1, 2.2, 2.4, 2.6_
  
  - [ ]* 15.3 Write widget tests for calibration screen
    - Test auto-calibration UI: scanning indicator appears during detection
    - Test auto-calibration success: detected region overlay + confirmation prompt
    - Test auto-calibration failure: fallback option appears
    - Test manual calibration: tap handling, marker rendering, 4-point validation
    - Test navigation to game screen on success

- [ ] 16. Implement Game Screen UI with detection and scoring
  - [ ] 16.1 Create game state models and providers
    - Create `GameScreenState` with freezed: playing, detecting, showingResults, gameOver
    - Create `GameNotifier` extending Riverpod's `Notifier`
    - Wire GameController, DetectionService, ScoreCalculator via providers
    - Implement detection flow: capture → detect → transform → calculate scores
    - Implement score confirmation flow: apply throw → update game state → check win/bust
    - _Requirements: 5.1, 5.7, 8.1, 9.3, 9.4, 9.5, 9.6_
  
  - [ ] 16.2 Create `GameScreen` widget
    - Display camera preview using CameraControllerService
    - Display overlay using OverlayRenderer
    - Display current player name and remaining score
    - Add "Detect Darts" button triggering detection
    - Display detection results with dart markers and scores
    - Add edit controls for manual score override
    - Add "Confirm" button applying throw to game state
    - Display bust notification on bust
    - Display win notification on win with options to start new leg or end session
    - Add "Recalibrate" button navigating to calibration screen
    - _Requirements: 5.1, 5.7, 8.1, 9.3, 9.4, 9.5, 9.6, 10.1, 10.2, 10.3, 10.4, 11.1, 11.2, 11.3_
  
  - [ ]* 16.3 Write widget tests for game screen
    - Test camera preview renders
    - Test "Detect Darts" button triggers detection
    - Test detection results: dart markers + scores displayed
    - Test manual score override: picker appears, override applied
    - Test score confirmation: game state updates, next player's turn
    - Test win notification: appears on win condition
    - Test bust notification: appears on bust

- [ ] 17. Implement Game Setup Screen for player configuration
  - [ ] 17.1 Create `GameSetupScreen` widget
    - Display input fields for player names (1-4 players)
    - Display starting score selector (default 501)
    - Add "Start Game" button validating inputs and navigating to game screen
    - Add "Resume Game" button if persisted game state exists
    - Load persisted game state on screen mount
    - _Requirements: 9.1, 13.2, 13.4_
  
  - [ ]* 17.2 Write widget tests for game setup screen
    - Test player name input validation
    - Test player count validation (1-4)
    - Test "Start Game" navigation
    - Test "Resume Game" button appears when persisted state exists

- [ ] 18. Implement navigation and app entry point
  - [ ] 18.1 Set up go_router with app routes
    - Define routes: `/` (home/setup), `/calibration`, `/game`
    - Implement navigation guards: require calibration before game
    - Wire ProviderScope at app root
    - _Requirements: All requirements (navigation infrastructure)_
  
  - [ ] 18.2 Update `main.dart` with app initialization
    - Initialize Riverpod ProviderScope
    - Request camera permission on app start
    - Load persisted calibration and game state
    - Navigate to appropriate initial screen based on persisted state
    - _Requirements: 4.1, 13.2, 13.3_

- [ ] 19. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 20. Integration and error handling polish
  - [ ] 20.1 Add comprehensive error handling across all services
    - Camera errors: permission denied, initialization failure, capture failure
    - TFLite errors: model missing, initialization failure, inference timeout, inference error
    - Calibration errors: invalid corner points, homography computation failure, persistence failure
    - Detection errors: no darts detected, low confidence detections, coordinate transform failure
    - Game logic errors: invalid score override, bust on final dart, invalid finish, state persistence failure
    - Display user-friendly error messages for all error cases
    - _Requirements: All requirements (error handling)_
  
  - [ ]* 20.2 Write integration tests for error scenarios
    - Test camera permission denial flow
    - Test TFLite model load failure with fallback
    - Test calibration persistence failure handling
    - Test detection with no darts found
    - Test game state persistence failure handling

- [ ] 21. Final checkpoint - Ensure all tests pass and feature is complete
  - Run full test suite: `flutter test --reporter compact`
  - Verify all property tests pass (22 properties)
  - Verify all unit tests pass
  - Verify all widget tests pass
  - Verify all integration tests pass
  - Ensure code follows Flutter/Dart best practices
  - Ensure all requirements are covered
  - Ask the user if questions arise or if ready for manual testing

---

## Notes

- Tasks marked with `*` are optional property-based and unit tests that can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at reasonable breaks
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- The implementation uses Dart/Flutter with Riverpod state management, freezed for immutable state, and feature-first folder structure
- All ML models are bundled as assets; no network calls are made at runtime
- The feature is fully offline-first with graceful degradation to manual fallbacks
