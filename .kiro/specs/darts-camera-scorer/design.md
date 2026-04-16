# Design Document: Darts Camera Scorer

## Overview

The Darts Camera Scorer is a fully offline Flutter feature that uses on-device computer vision to automatically detect dart positions on a physical dartboard and maintain game score. The system employs a two-stage TFLite inference pipeline with manual fallbacks, homography-based coordinate transformation, and comprehensive game state management.

### Core Architecture Principles

1. **Offline-First**: All ML models bundled as assets; zero network dependencies at runtime
2. **Graceful Degradation**: Manual fallbacks for both calibration (four-corner tap) and detection (color segmentation)
3. **Feature-First Structure**: Organized by domain capability (calibration, detection, scoring, game)
4. **Riverpod State Management**: Reactive state with clear separation between UI and business logic
5. **Testability**: Pure functions for coordinate transforms and score calculation; mockable services for camera and TFLite

### Technology Stack

- **ML Inference**: `tflite_flutter` package for on-device TensorFlow Lite execution
- **Camera**: `camera` package for frame capture and preview
- **State Management**: `flutter_riverpod` with code generation (`riverpod_annotation`)
- **Immutable State**: `freezed` for state classes with union types
- **Coordinate Math**: Custom Dart implementation of 3×3 homography matrix operations
- **Persistence**: `shared_preferences` for calibration and game state storage

---

## Architecture

### High-Level Component Diagram

```mermaid
graph TB
    UI[Presentation Layer]
    CAL[Calibration Service]
    DET[Detection Service]
    SCORE[Score Calculator]
    GAME[Game Controller]
    
    CAMERA[Camera Controller]
    TFLITE[TFLite Runtime]
    PERSIST[Persistence Service]
    
    UI --> CAL
    UI --> DET
    UI --> GAME
    
    CAL --> CAMERA
    CAL --> TFLITE
    CAL --> PERSIST
    
    DET --> CAMERA
    DET --> TFLITE
    
    DET --> SCORE
    SCORE --> GAME
    GAME --> PERSIST
    
    subgraph "Domain Services"
        CAL
        DET
        SCORE
        GAME
    end
    
    subgraph "Infrastructure"
        CAMERA
        TFLITE
        PERSIST
    end
```

### Data Flow: Calibration Path

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant CalService
    participant BoardDetector
    participant Persistence
    
    User->>UI: Open Calibration Screen
    UI->>CalService: Start Auto-Calibration
    CalService->>BoardDetector: Run inference on frame
    
    alt Confidence >= 0.80
        BoardDetector-->>CalService: 4 corner points
        CalService->>CalService: Compute Homography Matrix
        CalService->>UI: Show detected region
        User->>UI: Accept calibration
        UI->>CalService: Confirm
        CalService->>Persistence: Save matrix + metadata
    else Confidence < 0.80
        BoardDetector-->>CalService: Low confidence / no detection
        CalService->>UI: Show fallback option
        User->>UI: Tap 4 corners manually
        UI->>CalService: Manual corner points
        CalService->>CalService: Compute Homography Matrix
        CalService->>Persistence: Save matrix + metadata
    end
```

### Data Flow: Detection and Scoring Path

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant DetService
    participant DartDetector
    participant ScoreCalc
    participant GameCtrl
    
    User->>UI: Tap "Detect Darts"
    UI->>DetService: Capture and detect
    DetService->>DetService: Crop to Board Region
    DetService->>DartDetector: Run inference
    
    alt Detections found (confidence >= 0.60)
        DartDetector-->>DetService: Dart tip pixel coords
        DetService->>ScoreCalc: Transform to board coords
        ScoreCalc->>ScoreCalc: Map to dartboard scores
        ScoreCalc-->>UI: Display scores + markers
        
        User->>UI: Confirm or override scores
        UI->>GameCtrl: Apply throw
        GameCtrl->>GameCtrl: Update player score
        GameCtrl->>GameCtrl: Check win/bust
        GameCtrl-->>UI: Updated game state
    else No detections
        DartDetector-->>DetService: Empty result
        DetService-->>UI: "No darts detected"
    end
```

---

## Components and Interfaces

### 1. TFLite Runtime Service

**Responsibility**: Load and manage TFLite model interpreters for Board_Detector and Dart_Tip_Detector.

**Interface**:
```dart
abstract class TFLiteRuntimeService {
  /// Load Board_Detector model from assets
  Future<Interpreter> loadBoardDetector();
  
  /// Load Dart_Tip_Detector model from assets
  Future<Interpreter> loadDartTipDetector();
  
  /// Run inference on Board_Detector
  /// Returns: List of [x, y, confidence] for detected board corners
  Future<List<BoardDetection>> detectBoard(Uint8List imageBytes);
  
  /// Run inference on Dart_Tip_Detector within board region
  /// Returns: List of [x, y, confidence] for detected dart tips
  Future<List<DartTipDetection>> detectDartTips(
    Uint8List imageBytes,
    Rect boardRegion,
  );
  
  /// Release interpreter resources
  void dispose();
}
```

**Key Implementation Details**:
- Models loaded via `Interpreter.fromAsset('assets/models/board_detector.tflite')`
- Interpreters cached for session lifetime to avoid reload overhead
- Input preprocessing: resize/normalize images to model's expected input shape
- Output postprocessing: parse tensor outputs into structured detection objects
- Error handling: catch model load failures and return `null` to trigger fallback paths

**Dependencies**: `tflite_flutter` package

---

### 2. Camera Controller Service

**Responsibility**: Manage camera lifecycle, permissions, frame capture, and preview stream.

**Interface**:
```dart
abstract class CameraControllerService {
  /// Request camera permission from OS
  Future<PermissionStatus> requestPermission();
  
  /// Initialize rear-facing camera with medium resolution
  Future<void> initialize();
  
  /// Get camera preview widget
  Widget getPreviewWidget();
  
  /// Capture a still frame as JPEG bytes
  Future<Uint8List> captureFrame();
  
  /// Get current camera resolution
  Size getResolution();
  
  /// Release camera resources
  Future<void> dispose();
}
```

**Key Implementation Details**:
- Uses `camera` package's `CameraController`
- Resolution: `ResolutionPreset.medium` for balance between quality and performance
- Permission handling: detect denial and provide settings navigation
- Lifecycle: initialize on screen mount, dispose on unmount
- Frame capture: use `takePicture()` then read bytes from `XFile`

**Dependencies**: `camera`, `permission_handler` packages

---

### 3. Calibration Service

**Responsibility**: Compute and persist the Homography Matrix from either auto-detected or manually tapped corner points.

**Interface**:
```dart
abstract class CalibrationService {
  /// Attempt auto-calibration using Board_Detector
  Future<CalibrationResult> autoCalibrate(Uint8List frameBytes);
  
  /// Perform manual calibration from 4 tapped points
  CalibrationResult manualCalibrate(List<Offset> cornerPoints);
  
  /// Load persisted calibration from storage
  Future<PersistedCalibration?> loadCalibration();
  
  /// Save calibration to storage
  Future<void> saveCalibration(
    HomographyMatrix matrix,
    CalibrationSource source,
  );
  
  /// Validate that 4 corner points form a valid quadrilateral
  bool validateCornerPoints(List<Offset> points);
}
```

**Key Types**:
```dart
@freezed
class CalibrationResult with _$CalibrationResult {
  const factory CalibrationResult.success({
    required HomographyMatrix matrix,
    required List<Offset> cornerPoints,
    required CalibrationSource source,
  }) = CalibrationSuccess;
  
  const factory CalibrationResult.failure({
    required String reason,
  }) = CalibrationFailure;
}

enum CalibrationSource { auto, manual }

class HomographyMatrix {
  final List<List<double>> data; // 3x3 matrix
  
  /// Transform a point from image space to normalized board space
  Offset transform(Offset imagePoint);
  
  /// Inverse transform from board space to image space
  Offset inverseTransform(Offset boardPoint);
}
```

**Key Implementation Details**:
- **Auto-calibration**: Call `TFLiteRuntimeService.detectBoard()`, filter by confidence >= 0.80
- **Manual calibration**: Validate 4 points form a convex quadrilateral (no self-intersections)
- **Homography computation**: Use Direct Linear Transform (DLT) algorithm to solve for 3×3 matrix from 4 point correspondences
  - Source points: detected/tapped corners in pixel coordinates
  - Destination points: canonical board corners at `[(-1, -1), (1, -1), (1, 1), (-1, 1)]` (normalized space)
- **Persistence**: Store matrix as JSON with metadata (source, timestamp)

**Dependencies**: `shared_preferences` for persistence

---

### 4. Detection Service

**Responsibility**: Detect dart tip positions within the calibrated board region.

**Interface**:
```dart
abstract class DetectionService {
  /// Detect darts in a captured frame
  Future<DetectionResult> detectDarts(Uint8List frameBytes);
  
  /// Fallback: color segmentation detection
  Future<DetectionResult> detectDartsColorSegmentation(
    Uint8List frameBytes,
  );
}
```

**Key Types**:
```dart
@freezed
class DetectionResult with _$DetectionResult {
  const factory DetectionResult.success({
    required List<DartTipPosition> dartTips,
    required DetectionMethod method,
  }) = DetectionSuccess;
  
  const factory DetectionResult.failure({
    required String reason,
  }) = DetectionFailure;
}

enum DetectionMethod { ai, colorSegmentation }

class DartTipPosition {
  final Offset imageCoordinate; // pixel position in full frame
  final double confidence;
}
```

**Key Implementation Details**:
- **AI Detection**:
  1. Load persisted `HomographyMatrix` to get board region corners
  2. Crop frame to board region bounding box
  3. Call `TFLiteRuntimeService.detectDartTips()` on cropped image
  4. Filter detections by confidence >= 0.60
  5. Select top 3 detections by confidence
  6. Transform cropped coordinates back to full frame coordinates
- **Color Segmentation Fallback**:
  1. Convert cropped board region to HSV color space
  2. Apply threshold to isolate foreground (dart) pixels
  3. Find connected components and compute centroids
  4. Return up to 3 largest components as dart tip positions
- **Performance target**: Complete detection in < 2 seconds on mid-range device

**Dependencies**: `TFLiteRuntimeService`, `CalibrationService`

---

### 5. Score Calculator

**Responsibility**: Map normalized board coordinates to dartboard scores.

**Interface**:
```dart
abstract class ScoreCalculator {
  /// Calculate score for a single dart position
  DartScore calculateScore(Offset normalizedCoordinate);
  
  /// Calculate scores for multiple darts
  List<DartScore> calculateScores(List<Offset> normalizedCoordinates);
}
```

**Key Types**:
```dart
class DartScore {
  final int value; // 0-60 (miss, singles, doubles, triples, bull, bullseye)
  final int segment; // 1-20 for numbered segments, 25 for bull, 50 for bullseye
  final ScoreMultiplier multiplier;
  
  @override
  String toString() => multiplier == ScoreMultiplier.single
      ? '$value'
      : '${multiplier.name.toUpperCase()} $segment';
}

enum ScoreMultiplier { single, double, triple, bull, bullseye }
```

**Key Implementation Details**:
- **Coordinate System**: Normalized board space with origin at center, radius = 1.0
- **Dartboard Geometry** (BDO/WDF standard):
  - Bullseye: radius <= 0.0635 (12.7mm / 200mm outer bull radius) → 50 points
  - Outer Bull: 0.0635 < radius <= 0.158 (31.8mm / 200mm) → 25 points
  - Triple Ring: 0.495 < radius <= 0.535 (99mm-107mm / 200mm) → 3× segment value
  - Double Ring: 0.835 < radius <= 0.885 (167mm-177mm / 200mm) → 2× segment value
  - Single: all other areas within radius <= 0.885 → 1× segment value
  - Miss: radius > 0.885 → 0 points
- **Segment Calculation**: 
  - Compute angle θ = atan2(y, x) in radians
  - Rotate by 9° to align with dartboard (20 is at top, not 3)
  - Map angle to segment: `segments = [6, 13, 4, 18, 1, 20, 5, 12, 9, 14, 11, 8, 16, 7, 19, 3, 17, 2, 15, 10]`
  - Segment index = floor((θ + π) / (2π / 20))
- **Deterministic**: Same input always produces same output (pure function)

**Dependencies**: None (pure math)

---

### 6. Game Controller

**Responsibility**: Manage game state, player turns, score updates, win/bust detection.

**Interface**:
```dart
abstract class GameController {
  /// Initialize a new game
  void startGame(GameConfig config);
  
  /// Apply a throw (1-3 darts) to current player
  ThrowResult applyThrow(List<DartScore> scores);
  
  /// Manually override a detected score
  void overrideScore(int throwIndex, int dartIndex, DartScore newScore);
  
  /// Get current game state
  GameState getState();
  
  /// Undo last throw
  void undoLastThrow();
  
  /// Save game state to persistence
  Future<void> saveState();
  
  /// Load game state from persistence
  Future<GameState?> loadState();
}
```

**Key Types**:
```dart
@freezed
class GameConfig with _$GameConfig {
  const factory GameConfig({
    required List<String> playerNames,
    @Default(501) int startingScore,
    @Default(GameVariant.standard501) GameVariant variant,
  }) = _GameConfig;
}

enum GameVariant { standard501 }

@freezed
class GameState with _$GameState {
  const factory GameState({
    required List<Player> players,
    required int currentPlayerIndex,
    required List<ThrowHistory> throwHistory,
    GameStatus status,
  }) = _GameState;
}

class Player {
  final String name;
  final int remainingScore;
  final int dartsThrown;
}

@freezed
class ThrowResult with _$ThrowResult {
  const factory ThrowResult.valid({
    required int newScore,
    required Player updatedPlayer,
  }) = ValidThrow;
  
  const factory ThrowResult.bust({
    required String reason,
  }) = BustThrow;
  
  const factory ThrowResult.win({
    required Player winner,
  }) = WinThrow;
}
```

**Key Implementation Details**:
- **Score Update Logic**:
  1. Sum dart scores for the throw
  2. Subtract from current player's remaining score
  3. Check for bust: `newScore < 0` → reject throw, restore previous score
  4. Check for win: `newScore == 0 AND last dart is double/bullseye` → player wins
  5. If valid and not win: advance to next player
- **Throw History**: Store each throw with timestamp, player, scores, and override flags
- **Persistence**: Serialize `GameState` to JSON and save via `shared_preferences`
- **Undo**: Pop last throw from history and recompute player scores

**Dependencies**: `shared_preferences` for persistence

---

### 7. Overlay Renderer

**Responsibility**: Draw visual overlays on camera preview (calibration guides, dart markers, scores).

**Interface**:
```dart
class OverlayRenderer extends CustomPainter {
  final OverlayData data;
  
  @override
  void paint(Canvas canvas, Size size);
  
  @override
  bool shouldRepaint(OverlayRenderer oldDelegate);
}
```

**Key Types**:
```dart
@freezed
class OverlayData with _$OverlayData {
  const factory OverlayData.calibration({
    required List<Offset> cornerPoints,
    required bool isComplete,
  }) = CalibrationOverlay;
  
  const factory OverlayData.detection({
    required List<DartMarker> dartMarkers,
  }) = DetectionOverlay;
  
  const factory OverlayData.scanning() = ScanningOverlay;
}

class DartMarker {
  final Offset position;
  final DartScore score;
  final bool isOverridden;
}
```

**Key Implementation Details**:
- **Calibration Mode**: Draw quadrilateral connecting 4 corner points with animated stroke
- **Detection Mode**: Draw circular markers at dart tip positions with score labels
- **Scanning Mode**: Draw animated scanning indicator during auto-calibration
- **Coordinate Mapping**: Convert normalized/pixel coordinates to canvas coordinates based on preview size
- **Performance**: Use `shouldRepaint` to minimize redraws; only repaint when overlay data changes

**Dependencies**: Flutter `CustomPainter`

---

## Data Models

### Homography Matrix

```dart
class HomographyMatrix {
  final List<List<double>> data; // 3x3 matrix stored as nested lists
  
  HomographyMatrix(this.data) {
    assert(data.length == 3 && data.every((row) => row.length == 3));
  }
  
  /// Transform point from image space to normalized board space
  Offset transform(Offset imagePoint) {
    final x = imagePoint.dx;
    final y = imagePoint.dy;
    
    // Homogeneous coordinates: [x, y, 1]
    final w = data[2][0] * x + data[2][1] * y + data[2][2];
    final xPrime = (data[0][0] * x + data[0][1] * y + data[0][2]) / w;
    final yPrime = (data[1][0] * x + data[1][1] * y + data[1][2]) / w;
    
    return Offset(xPrime, yPrime);
  }
  
  /// Compute inverse matrix for reverse transformation
  HomographyMatrix inverse() {
    // Implement 3x3 matrix inversion using cofactor method
    // ...
  }
  
  /// Serialize to JSON for persistence
  Map<String, dynamic> toJson() => {
    'matrix': data,
  };
  
  /// Deserialize from JSON
  factory HomographyMatrix.fromJson(Map<String, dynamic> json) {
    return HomographyMatrix(
      (json['matrix'] as List).map((row) => 
        (row as List).map((e) => e as double).toList()
      ).toList(),
    );
  }
}
```

**Computation Algorithm (Direct Linear Transform)**:

Given 4 point correspondences:
- Source (image): `[(x1, y1), (x2, y2), (x3, y3), (x4, y4)]`
- Destination (board): `[(-1, -1), (1, -1), (1, 1), (-1, 1)]`

Solve for 3×3 matrix H such that: `[x', y', 1]^T = H * [x, y, 1]^T`

This is a linear system with 8 unknowns (9 matrix elements, but scale-invariant). Construct matrix A from point correspondences and solve `Ah = 0` using SVD.

---

### Persisted Calibration

```dart
@freezed
class PersistedCalibration with _$PersistedCalibration {
  const factory PersistedCalibration({
    required HomographyMatrix matrix,
    required CalibrationSource source,
    required DateTime timestamp,
    required List<Offset> cornerPoints,
  }) = _PersistedCalibration;
  
  factory PersistedCalibration.fromJson(Map<String, dynamic> json) =>
      _$PersistedCalibrationFromJson(json);
}
```

**Storage Key**: `'darts_calibration'`

---

### Persisted Game State

```dart
@freezed
class PersistedGameState with _$PersistedGameState {
  const factory PersistedGameState({
    required GameConfig config,
    required List<Player> players,
    required int currentPlayerIndex,
    required List<ThrowHistory> throwHistory,
    required DateTime lastUpdated,
  }) = _PersistedGameState;
  
  factory PersistedGameState.fromJson(Map<String, dynamic> json) =>
      _$PersistedGameStateFromJson(json);
}
```

**Storage Key**: `'darts_game_state'`

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining properties, I need to analyze the acceptance criteria for testability using the prework tool.



### Property Reflection

After analyzing all acceptance criteria, I've identified the following properties that should be tested. Here's the reflection on potential redundancy:

**Calibration Properties**:
- Property about high-confidence detections producing matrices (1.2)
- Property about low-confidence triggering fallback (1.5)
- Property about computing matrix from 4 points (2.3)
- Property about rejecting < 4 points (2.4)
- Property about persisting all successful calibrations (3.1)
- Property about overwriting on recalibration (3.3)
- Property about recording calibration source (3.4)

**Potential Redundancy**: Properties 3.1, 3.3, and 3.4 all relate to persistence. These can be combined into a single comprehensive property about calibration persistence behavior.

**Detection Properties**:
- Property about cropping before inference (5.2)
- Property about selecting top 3 detections (5.4)
- Property about confidence filtering >= 0.60 (5.5)
- Property about coordinate transformation to full frame (5.6)
- Property about fallback mode applying same limits (6.3)

**Potential Redundancy**: Properties 5.4 and 5.5 both filter detections. These can be combined into one property about detection filtering (confidence + count).

**Score Calculation Properties**:
- Property about transforming pixel to normalized coords (8.1)
- Property about mapping normalized coords to scores (8.2)
- Property about out-of-bounds scoring 0 (8.3)
- Property about preserving detection order (8.4)
- Property about producing valid scores (8.5)

**Potential Redundancy**: Properties 8.2, 8.3, and 8.5 all relate to score validity. Property 8.5 (all scores are valid) subsumes 8.3 (out-of-bounds scores 0) since 0 is a valid score. These can be combined.

**Game Logic Properties**:
- Property about player count validation (9.1)
- Property about starting score initialization (9.2)
- Property about score subtraction (9.3)
- Property about bust detection (9.4)
- Property about win detection (9.5)
- Property about throw history recording (9.7)
- Property about override application (9.8)

**No Redundancy**: Each game logic property tests a distinct aspect of game state management.

**Homography Properties**:
- Property about corner point transformation accuracy (12.1)
- Property about round-trip identity (12.2)
- Property about score calculator determinism (12.3)
- Property about surjective score coverage (12.4)

**No Redundancy**: Each homography property tests a distinct mathematical property.

### Correctness Properties

### Property 1: High-Confidence Auto-Calibration

*For any* Board_Detector result with confidence >= 0.80, the Calibration_Service SHALL compute a valid Homography_Matrix from the detected corner points without requiring user input.

**Validates: Requirements 1.2**

---

### Property 2: Low-Confidence Fallback Trigger

*For any* Board_Detector result with confidence < 0.80 or no detection, the Calibration_Service SHALL trigger the manual calibration fallback path.

**Validates: Requirements 1.5**

---

### Property 3: Manual Calibration Matrix Computation

*For any* set of 4 corner points forming a valid convex quadrilateral, the Calibration_Service SHALL compute a Homography_Matrix that maps those points to the canonical board corners.

**Validates: Requirements 2.3**

---

### Property 4: Incomplete Corner Point Rejection

*For any* calibration input with fewer than 4 corner points, the Calibration_Service SHALL reject the calibration attempt.

**Validates: Requirements 2.4**

---

### Property 5: Calibration Persistence with Metadata

*For any* successful calibration (auto or manual), the Scorer SHALL persist the Homography_Matrix along with its source (auto/manual) and timestamp. When recalibration occurs, the new matrix SHALL overwrite the previous one.

**Validates: Requirements 3.1, 3.3, 3.4**

---

### Property 6: Detection Filtering and Limiting

*For any* set of dart tip detections, the Detection_Service SHALL filter to only those with confidence >= 0.60 and select at most the top 3 by confidence score.

**Validates: Requirements 5.4, 5.5**

---

### Property 7: Detection Coordinate Transformation

*For any* dart tip detected in the cropped Board_Region, the Detection_Service SHALL transform its coordinates back to the full camera frame coordinate space.

**Validates: Requirements 5.6**

---

### Property 8: Fallback Mode Consistency

*For any* detections produced by color segmentation fallback, the Detection_Service SHALL apply the same confidence threshold (0.60) and count limit (3) as the AI detection path.

**Validates: Requirements 6.3**

---

### Property 9: Pixel to Normalized Coordinate Transform

*For any* pixel coordinate and Homography_Matrix, the Score_Calculator SHALL transform the pixel coordinate to normalized board space using the matrix.

**Validates: Requirements 8.1**

---

### Property 10: Score Validity and Boundary Handling

*For any* normalized board coordinate, the Score_Calculator SHALL produce a score in the valid dartboard score set {0, 1-20, 25, 50, doubles 2-40, triples 3-60}, where coordinates outside the board boundary (radius > 0.885) map to 0.

**Validates: Requirements 8.2, 8.3, 8.5**

---

### Property 11: Detection Order Preservation

*For any* list of detected dart tips, the Score_Calculator SHALL return scores in the same order as the input dart tips.

**Validates: Requirements 8.4**

---

### Property 12: Player Count Validation

*For any* game configuration, the Game_Controller SHALL accept player counts in the range [1, 4] and reject all others.

**Validates: Requirements 9.1**

---

### Property 13: Starting Score Initialization

*For any* new 501 game, all players SHALL start with a remaining score of exactly 501 points.

**Validates: Requirements 9.2**

---

### Property 14: Score Subtraction

*For any* valid throw (non-bust, non-win), the Game_Controller SHALL subtract the sum of dart scores from the current player's remaining score.

**Validates: Requirements 9.3**

---

### Property 15: Bust Detection and Rejection

*For any* throw where the sum of dart scores would reduce the current player's remaining score below zero, the Game_Controller SHALL reject the throw as a bust and restore the player's score to its pre-throw value.

**Validates: Requirements 9.4**

---

### Property 16: Win Condition Detection

*For any* throw where the sum of dart scores reduces the current player's remaining score to exactly zero AND the final dart is a double or bullseye, the Game_Controller SHALL declare the player as the winner.

**Validates: Requirements 9.5**

---

### Property 17: Throw History Recording

*For any* confirmed throw, the Game_Controller SHALL append the throw to the game's throw history with player, scores, and timestamp.

**Validates: Requirements 9.7**

---

### Property 18: Manual Score Override Application

*For any* manually overridden score, the Game_Controller SHALL use the overridden value in place of the detected value when computing the throw result.

**Validates: Requirements 9.8**

---

### Property 19: Homography Corner Point Accuracy

*For any* set of 4 corner points used for calibration, the computed Homography_Matrix SHALL transform those points to the canonical board corners [(-1, -1), (1, -1), (1, 1), (-1, 1)] within a tolerance of ±0.01 normalized units.

**Validates: Requirements 12.1**

---

### Property 20: Homography Round-Trip Identity

*For any* normalized board coordinate within the canonical board boundary, applying the inverse Homography_Matrix followed by the forward Homography_Matrix SHALL return the original coordinate within a tolerance of ±0.001 normalized units.

**Validates: Requirements 12.2**

---

### Property 21: Score Calculator Determinism

*For any* normalized board coordinate, the Score_Calculator SHALL return the same score on every invocation (deterministic behavior).

**Validates: Requirements 12.3**

---

### Property 22: Score Coverage (Surjectivity)

*For all* valid dartboard scores in the set {0, 1-20, 25, 50, doubles 2-40, triples 3-60}, there SHALL exist at least one normalized board coordinate that the Score_Calculator maps to that score.

**Validates: Requirements 12.4**

---

## Error Handling

### Camera Errors

**Permission Denied**:
- Display user-friendly message: "Camera access is required to detect darts"
- Provide button to open system settings
- Disable detection features until permission granted

**Camera Initialization Failure**:
- Log error with device details for debugging
- Display message: "Unable to access camera. Please restart the app."
- Offer option to retry initialization

**Frame Capture Failure**:
- Retry capture up to 3 times with exponential backoff
- If all retries fail, display: "Failed to capture image. Please try again."
- Log error for diagnostics

---

### TFLite Model Errors

**Model File Missing**:
- Log critical error with asset path
- Automatically fall back to manual calibration / color segmentation
- Display indicator: "AI detection unavailable - using fallback mode"

**Model Initialization Failure**:
- Log error with model details and device info
- Fall back to manual/color segmentation paths
- Display warning to user about reduced accuracy

**Inference Timeout** (> 5 seconds):
- Cancel inference operation
- Display: "Detection timed out. Please try again."
- Log timeout for performance analysis

**Inference Error** (runtime exception):
- Catch exception and log stack trace
- Fall back to color segmentation for detection
- Display warning about fallback mode

---

### Calibration Errors

**Invalid Corner Points** (non-convex quadrilateral):
- Validate points form convex quadrilateral before computing matrix
- Display: "Invalid corner selection. Please ensure points form a proper quadrilateral."
- Allow user to retry point selection

**Homography Computation Failure** (singular matrix):
- Detect singular matrix condition (determinant near zero)
- Display: "Calibration failed. Please select corners more carefully."
- Offer to retry calibration

**Persistence Failure**:
- Catch storage exceptions
- Display: "Failed to save calibration. Please check device storage."
- Allow user to retry save operation
- Calibration remains valid for current session even if save fails

---

### Detection Errors

**No Darts Detected**:
- Display: "No darts detected. Ensure darts are visible and try again."
- Suggest adjusting lighting or camera angle
- Offer manual score entry as fallback

**Low Confidence Detections** (all < 0.60):
- Treat as "no darts detected"
- Display confidence threshold to user
- Suggest improving lighting or dart visibility

**Coordinate Transform Failure** (invalid homography):
- Detect if homography matrix is invalid (not invertible)
- Display: "Calibration error detected. Please recalibrate."
- Navigate user to calibration screen

---

### Game Logic Errors

**Invalid Score Override**:
- Validate override value is in valid dartboard score set
- Display: "Invalid score. Please select a valid dartboard score."
- Reject invalid input and keep original detected score

**Bust on Final Dart**:
- Display: "BUST! Score exceeds remaining points."
- Restore player's score to pre-throw value
- Advance to next player's turn

**Invalid Finish** (reached 0 but final dart not double/bullseye):
- Treat as bust
- Display: "Invalid finish. Must finish on a double or bullseye."
- Restore score and advance turn

**State Persistence Failure**:
- Log error with details
- Display: "Failed to save game state. Progress may be lost if app closes."
- Continue game in memory
- Retry persistence on next throw

---

### Network Errors

**Unexpected Network Call** (should never happen):
- Log critical error with stack trace
- Display: "Unexpected network activity detected. Please report this bug."
- Continue operation offline

---

## Testing Strategy

### Testing Approach

The Darts Camera Scorer feature requires a **dual testing approach** combining property-based testing for core logic with example-based unit tests and integration tests for UI, infrastructure, and external dependencies.

**Property-Based Testing (PBT)** is appropriate for:
- Pure functions: homography transforms, score calculation, coordinate mapping
- Business logic: game state updates, bust/win detection, score validation
- Data transformations: pixel-to-normalized coordinates, detection filtering

**Example-Based Testing** is appropriate for:
- UI interactions: button taps, screen navigation, overlay rendering
- Integration points: camera initialization, TFLite model loading, persistence
- Specific error cases: permission denial, model failures, invalid inputs

**PBT is NOT appropriate for**:
- TFLite model inference (external service behavior)
- Camera hardware interaction (external service behavior)
- UI rendering (visual output, not computable properties)

---

### Property-Based Testing Configuration

**Library**: `test` package with custom property test helpers (Dart doesn't have a mature PBT library like QuickCheck/Hypothesis, so we'll implement a lightweight framework)

**Minimum Iterations**: 100 per property test

**Test Tagging**: Each property test MUST include a comment referencing its design property:
```dart
// Feature: darts-camera-scorer, Property 20: Homography Round-Trip Identity
test('homography round-trip preserves coordinates', () {
  // Property test implementation
});
```

---

### Unit Tests

#### Homography Matrix (`test/features/calibration/domain/homography_matrix_test.dart`)

**Property Tests**:
- **Property 19**: Corner point transformation accuracy
  - Generate 100 random sets of 4 corner points forming valid quadrilaterals
  - Compute homography matrix
  - Verify transformed points match canonical corners within ±0.01 tolerance
  
- **Property 20**: Round-trip identity
  - Generate 100 random normalized coordinates within board boundary
  - Apply inverse then forward transform
  - Verify result matches original within ±0.001 tolerance

**Example Tests**:
- Known test case: specific corner points → expected matrix values
- Edge case: nearly collinear points → should reject or produce valid matrix
- Edge case: very small quadrilateral → should still produce valid matrix

---

#### Score Calculator (`test/features/scoring/domain/score_calculator_test.dart`)

**Property Tests**:
- **Property 10**: Score validity and boundary handling
  - Generate 100 random normalized coordinates (both inside and outside board)
  - Verify all scores are in valid set {0, 1-20, 25, 50, doubles, triples}
  - Verify coordinates with radius > 0.885 always score 0

- **Property 21**: Determinism
  - Generate 100 random coordinates
  - Call calculateScore() 10 times for each
  - Verify all calls return identical score

- **Property 22**: Score coverage (surjectivity)
  - For each valid score in the dartboard score set
  - Construct a coordinate that should produce that score (based on geometry)
  - Verify Score_Calculator returns expected score

**Example Tests**:
- Bullseye center (0, 0) → 50 points
- Outer bull edge (0, 0.1) → 25 points
- Triple 20 at top (0, -0.515) → 60 points
- Double 20 at top (0, -0.86) → 40 points
- Just outside board (0, 0.9) → 0 points

---

#### Game Controller (`test/features/game/domain/game_controller_test.dart`)

**Property Tests**:
- **Property 12**: Player count validation
  - Generate 100 random player counts from -10 to 20
  - Verify only 1-4 are accepted, all others rejected

- **Property 13**: Starting score initialization
  - Generate 100 random game configs with varying player counts (1-4)
  - Verify all players start at exactly 501

- **Property 14**: Score subtraction
  - Generate 100 random (player state, throw scores) pairs where throw is valid
  - Verify new score = old score - sum(throw scores)

- **Property 15**: Bust detection
  - Generate 100 random (player state, throw scores) pairs where sum > remaining
  - Verify all are rejected as bust and score is restored

- **Property 16**: Win condition detection
  - Generate 100 random winning throws (sum = remaining, final dart is double/bullseye)
  - Verify all are detected as wins

- **Property 17**: Throw history recording
  - Generate 100 random throw sequences
  - Verify all throws appear in history in correct order

- **Property 18**: Manual override application
  - Generate 100 random (detected score, override score) pairs
  - Verify override value is used in game state update

**Example Tests**:
- Specific game scenario: Player at 32, throws [16, 8, D4] → win
- Bust scenario: Player at 20, throws [20, 5, 10] → bust, score restored
- Invalid finish: Player at 20, throws [20] (single) → bust
- Multi-player turn rotation: 3 players, verify turn order

---

#### Calibration Service (`test/features/calibration/domain/calibration_service_test.dart`)

**Property Tests**:
- **Property 1**: High-confidence auto-calibration
  - Generate 100 random Board_Detector results with confidence >= 0.80
  - Verify all produce valid Homography_Matrix

- **Property 2**: Low-confidence fallback trigger
  - Generate 100 random Board_Detector results with confidence < 0.80
  - Verify all trigger fallback path (no matrix computed automatically)

- **Property 3**: Manual calibration matrix computation
  - Generate 100 random sets of 4 valid corner points
  - Verify all produce valid Homography_Matrix

- **Property 4**: Incomplete corner point rejection
  - Generate 100 random inputs with 0-3 points
  - Verify all are rejected

- **Property 5**: Calibration persistence with metadata
  - Generate 100 random calibration results (mix of auto/manual)
  - Verify all are persisted with correct source and timestamp
  - Generate sequences of recalibrations, verify last one overwrites previous

**Example Tests**:
- Specific auto-calibration: known detection result → expected matrix
- Specific manual calibration: known 4 corners → expected matrix
- Persistence failure handling: mock storage error, verify graceful handling

---

#### Detection Service (`test/features/detection/domain/detection_service_test.dart`)

**Property Tests**:
- **Property 6**: Detection filtering and limiting
  - Generate 100 random detection sets with varying counts (0-10) and confidences (0.0-1.0)
  - Verify output has at most 3 detections, all with confidence >= 0.60, sorted by confidence descending

- **Property 7**: Detection coordinate transformation
  - Generate 100 random (cropped coordinate, crop offset) pairs
  - Verify transformed coordinate = cropped coordinate + crop offset

- **Property 8**: Fallback mode consistency
  - Generate 100 random color segmentation detection sets
  - Verify same filtering rules apply (confidence >= 0.60, max 3)

- **Property 11**: Detection order preservation
  - Generate 100 random lists of dart tip positions
  - Pass through Score_Calculator
  - Verify output score order matches input position order

**Example Tests**:
- Specific detection: known dart positions → expected scores
- No detections: empty result → empty score list
- All low confidence: detections below 0.60 → empty result

---

### Integration Tests

#### Camera Integration (`integration_test/camera_integration_test.dart`)

**Tests**:
- Camera permission request flow
- Camera initialization with rear-facing camera
- Frame capture produces valid JPEG bytes
- Camera disposal releases resources
- Permission denial handling

**Mocking**: Use `camera_platform_interface` mocks for CI/CD environments

---

#### TFLite Integration (`integration_test/tflite_integration_test.dart`)

**Tests**:
- Board_Detector model loads from assets
- Dart_Tip_Detector model loads from assets
- Inference completes within performance targets (1s for board, 2s for darts)
- Model disposal releases resources
- Model load failure triggers fallback

**Mocking**: Use mock TFLite interpreters for CI/CD; real models for device testing

---

#### Persistence Integration (`integration_test/persistence_integration_test.dart`)

**Tests**:
- Calibration persistence and retrieval
- Game state persistence and retrieval
- Persistence failure handling (storage full, permission denied)
- Data migration (if schema changes in future)

**Mocking**: Use in-memory storage for fast tests; real `shared_preferences` for device testing

---

### Widget Tests

#### Calibration Screen (`test/features/calibration/presentation/screens/calibration_screen_test.dart`)

**Tests**:
- Auto-calibration UI: scanning indicator appears during detection
- Auto-calibration success: detected region overlay + confirmation prompt
- Auto-calibration failure: fallback option appears
- Manual calibration: tap handling, marker rendering, 4-point validation
- Recalibration: accessible from game screen

---

#### Game Screen (`test/features/game/presentation/screens/game_screen_test.dart`)

**Tests**:
- Camera preview renders
- "Detect Darts" button triggers detection
- Detection results: dart markers + scores displayed
- Manual score override: picker appears, override applied
- Score confirmation: game state updates, next player's turn
- Win notification: appears on win condition
- Bust notification: appears on bust

---

#### Overlay Renderer (`test/features/game/presentation/widgets/overlay_renderer_test.dart`)

**Tests**:
- Calibration overlay: quadrilateral drawn connecting 4 points
- Detection overlay: markers at dart positions with score labels
- Scanning overlay: animated indicator during auto-calibration
- Coordinate mapping: pixel coordinates correctly mapped to canvas coordinates

---

### End-to-End Tests

#### Full Game Flow (`integration_test/full_game_flow_test.dart`)

**Scenario**: Complete game from calibration to win
1. Open app → calibration screen
2. Perform auto-calibration (or manual if auto fails)
3. Start new game with 2 players
4. Detect darts for player 1 → scores applied
5. Detect darts for player 2 → scores applied
6. Continue until player 1 wins
7. Verify win notification and final scores

**Mocking**: Mock camera and TFLite for deterministic behavior

---

### Performance Tests

#### Inference Performance (`test/performance/inference_performance_test.dart`)

**Tests**:
- Board_Detector inference completes in < 1 second (mid-range device)
- Dart_Tip_Detector inference completes in < 2 seconds (mid-range device)
- Full detection pipeline (capture + crop + inference + transform) < 2.5 seconds

**Device Targets**: Test on representative mid-range devices (e.g., 2018-era SoC)

---

### Test Execution

**Local Development**:
```bash
# Run all tests with compact reporter
flutter test --reporter compact

# Run specific test file
flutter test test/features/scoring/domain/score_calculator_test.dart --reporter compact

# Run property tests only (using custom tag)
flutter test --tags property --reporter compact

# Run with coverage
flutter test --coverage --reporter compact
```

**CI/CD**:
- Run unit tests on every commit
- Run integration tests on every PR
- Run E2E tests on main branch merges
- Generate coverage reports (target: >80% for core logic)

---

### Test Data Generators

For property-based testing, implement custom generators:

```dart
// Generate random valid quadrilaterals
List<Offset> generateValidQuadrilateral() {
  // Ensure points form convex quadrilateral
}

// Generate random normalized board coordinates
Offset generateBoardCoordinate({bool insideBoard = true}) {
  // Generate within/outside board boundary
}

// Generate random detection results
List<DartTipDetection> generateDetections({
  int count = 5,
  double minConfidence = 0.0,
  double maxConfidence = 1.0,
}) {
  // Generate random detections with varying confidence
}

// Generate random game states
GameState generateGameState({
  int playerCount = 2,
  int minScore = 0,
  int maxScore = 501,
}) {
  // Generate random but valid game state
}
```

---

## Summary

The Darts Camera Scorer design provides a robust, offline-first solution for automatic dart detection and scoring. Key design decisions include:

1. **Two-stage TFLite pipeline** with manual fallbacks ensures functionality across varying conditions
2. **Homography-based coordinate transformation** provides accurate mapping from camera space to dartboard space
3. **Property-based testing** for core logic ensures correctness across all input variations
4. **Feature-first architecture** with Riverpod state management enables maintainability and testability
5. **Graceful error handling** at every layer ensures a smooth user experience even when components fail

The design addresses all 13 requirements with 22 testable correctness properties, comprehensive error handling, and a thorough testing strategy covering unit, integration, widget, and E2E tests.
