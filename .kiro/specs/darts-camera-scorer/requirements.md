# Requirements Document

## Introduction

The Darts Camera Scorer is a fully offline Flutter feature that uses the device camera aimed at a physical dartboard to automatically detect where darts land and keep score. The primary approach uses a two-stage on-device TFLite inference pipeline: a Board_Detector model automatically localises the dartboard in the camera frame to establish calibration, and a Dart_Tip_Detector model identifies dart tip positions within the detected board region. Manual four-corner tapping remains available as a fallback when automatic detection is unavailable or the user prefers it. All inference runs entirely on-device using bundled TFLite models — no network calls are made at runtime. The feature integrates into the existing app (Riverpod state management, go_router navigation, feature-first folder structure).

## Glossary

- **Scorer**: The top-level feature module responsible for coordinating calibration, detection, and scoring.
- **Calibration_Service**: The component that derives the Homography_Matrix either from the Board_Detector output (primary) or from four user-tapped corner points (fallback), and persists the result.
- **Board_Detector**: The on-device TFLite object-detection model that localises the dartboard in a camera frame, returning a bounding polygon (four corner points) in pixel coordinates.
- **Dart_Tip_Detector**: The on-device TFLite model that detects dart tip positions within the Board_Region of a camera frame, returning pixel coordinates for each detected dart tip.
- **TFLite_Runtime**: The on-device TensorFlow Lite inference engine used to run the Board_Detector and Dart_Tip_Detector models; all model files are bundled with the app.
- **Homography_Matrix**: A 3×3 perspective-transform matrix that maps a point in the camera image to a point in the canonical dartboard coordinate space (origin at board centre, radius = 1.0).
- **Board_Region**: The quadrilateral region of the camera image defined by the four corner points produced by the Board_Detector (or, in fallback mode, by the user's tapped points).
- **Detection_Service**: The component that processes a camera frame by running the Dart_Tip_Detector within the Board_Region and returns the pixel coordinates of detected dart tips.
- **Dart_Tip**: The point in the camera image identified by the Dart_Tip_Detector (or, in fallback mode, by color segmentation) as the tip of a dart within the Board_Region.
- **Score_Calculator**: The component that maps a normalised board coordinate to a standard darts score (1–20, bull, bullseye, doubles, triples).
- **Game_Controller**: The component that manages game state — players, legs, sets, remaining score — and applies validated throws.
- **Camera_Preview**: The live camera viewfinder widget displayed to the user during play.
- **Overlay_Renderer**: The widget that draws calibration guides, detected dart positions, and score annotations on top of the Camera_Preview.
- **Canonical_Board**: The standard dartboard layout defined by the BDO/WDF specification: 20 numbered segments, outer bull (25 pts), bullseye (50 pts), double ring, triple ring.
- **Throw**: A single dart landing on the board, producing one score value.
- **Leg**: A single game of 501 (or chosen variant) played to zero.
- **Player**: A named participant in the current game session.
- **Auto_Calibration**: The calibration path in which the Board_Detector automatically identifies the four board corners without user input.
- **Manual_Calibration**: The fallback calibration path in which the user taps four corner points on the Camera_Preview.
- **Confidence_Score**: A value in [0.0, 1.0] returned by a TFLite model indicating the model's certainty in a detection result.

---

## Requirements

### Requirement 1: AI-Assisted Board Calibration (Primary Path)

**User Story:** As a player, I want the app to automatically detect my dartboard in the camera frame, so that calibration is fast, accurate, and free from human pointing error.

#### Acceptance Criteria

1. WHEN the calibration screen is opened, THE Calibration_Service SHALL invoke the Board_Detector model on the live Camera_Preview to attempt automatic board localisation.
2. WHEN the Board_Detector returns a detection with a Confidence_Score of 0.80 or above, THE Calibration_Service SHALL extract the four corner points from the detection result and compute the Homography_Matrix automatically without requiring user input.
3. WHEN Auto_Calibration succeeds, THE Overlay_Renderer SHALL draw the detected Board_Region quadrilateral on the Camera_Preview and display a confirmation prompt asking the user to accept or reject the result.
4. WHEN the user accepts the Auto_Calibration result, THE Calibration_Service SHALL persist the Homography_Matrix to local device storage.
5. IF the Board_Detector returns a Confidence_Score below 0.80 or returns no detection, THEN THE Calibration_Service SHALL notify the user that automatic detection failed and offer the Manual_Calibration fallback.
6. THE Board_Detector model SHALL be bundled with the app as a TFLite asset; THE Calibration_Service SHALL make no network calls to load or update the model at runtime.
7. THE Calibration_Service SHALL complete a Board_Detector inference pass within 1 second on a mid-range device (e.g., a device with a 2018-era or newer SoC).

---

### Requirement 2: Manual Calibration Fallback

**User Story:** As a player, I want to manually tap the four corners of the dartboard when automatic detection fails or I prefer manual control, so that I can always complete calibration regardless of lighting or board appearance.

#### Acceptance Criteria

1. THE Scorer SHALL provide a Manual_Calibration screen that displays a live Camera_Preview and instructs the user to tap the four corners of the dartboard in a defined order (top-left, top-right, bottom-right, bottom-left).
2. WHEN the user taps a corner point on the Camera_Preview, THE Calibration_Service SHALL record the tapped pixel coordinate and visually confirm it with a marker on the Overlay_Renderer.
3. WHEN all four corner points have been recorded, THE Calibration_Service SHALL compute a Homography_Matrix from the four tapped points to the Canonical_Board coordinate space.
4. IF fewer than four corner points are provided, THEN THE Calibration_Service SHALL reject the calibration attempt and display an instructional error message.
5. WHEN Manual_Calibration is successfully completed, THE Scorer SHALL persist the Homography_Matrix to local device storage so that recalibration is not required on subsequent app launches.
6. THE Scorer SHALL allow the user to switch to Manual_Calibration at any time from the calibration screen, regardless of whether Auto_Calibration was attempted.

---

### Requirement 3: Calibration Persistence and Re-Calibration

**User Story:** As a player, I want the app to remember my calibration between sessions and let me redo it at any time, so that I don't have to recalibrate every time I open the app.

#### Acceptance Criteria

1. WHEN calibration is successfully completed (via either Auto_Calibration or Manual_Calibration), THE Scorer SHALL persist the Homography_Matrix to local device storage.
2. THE Scorer SHALL allow the user to re-enter calibration at any time from the game screen to correct a misaligned board.
3. WHEN the user re-calibrates, THE Calibration_Service SHALL overwrite the previously persisted Homography_Matrix with the new one.
4. THE Scorer SHALL record alongside the persisted Homography_Matrix whether it was produced by Auto_Calibration or Manual_Calibration, so that the UI can surface this information to the user.

---

### Requirement 4: Camera Feed Acquisition

**User Story:** As a player, I want the app to continuously read the camera feed, so that it can analyse frames when I request a score detection.

#### Acceptance Criteria

1. THE Scorer SHALL request camera permission from the operating system before accessing the camera hardware.
2. IF camera permission is denied, THEN THE Scorer SHALL display a permission-denied message and a button to open the system settings.
3. WHEN camera permission is granted, THE Scorer SHALL initialise the rear-facing camera and display a live Camera_Preview on the game screen.
4. WHILE the game screen is active, THE Scorer SHALL keep the camera stream open and render frames at the device's native preview frame rate.
5. WHEN the game screen is navigated away from, THE Scorer SHALL release the camera resource to prevent battery drain and resource conflicts.
6. THE Scorer SHALL operate entirely offline; THE Scorer SHALL make no network calls for camera initialisation, frame processing, or any other runtime operation.

---

### Requirement 5: AI-Assisted Dart Detection (Primary Path)

**User Story:** As a player, I want the app to use an AI model to detect where my darts have landed, so that detection is accurate under varying lighting conditions, dart colours, and shadows.

#### Acceptance Criteria

1. WHEN the user taps the "Detect Darts" button, THE Detection_Service SHALL capture a still frame from the Camera_Preview.
2. THE Detection_Service SHALL crop the captured frame to the Board_Region defined by the persisted Homography_Matrix before running inference.
3. THE Detection_Service SHALL run the Dart_Tip_Detector model on the cropped Board_Region image to identify dart tip positions.
4. THE Detection_Service SHALL identify up to three Dart_Tips per detection pass (one per dart in a standard throw), selecting the detections with the highest Confidence_Score values when more than three are returned.
5. THE Detection_Service SHALL only accept Dart_Tip detections with a Confidence_Score of 0.60 or above; detections below this threshold SHALL be discarded.
6. WHEN one or more Dart_Tips are detected, THE Detection_Service SHALL return the pixel coordinates of each Dart_Tip within the full camera frame.
7. IF no Dart_Tips meet the confidence threshold within the Board_Region, THEN THE Detection_Service SHALL return an empty result and THE Scorer SHALL display a "No darts detected — try again" message.
8. THE Dart_Tip_Detector model SHALL be bundled with the app as a TFLite asset; THE Detection_Service SHALL make no network calls to load or update the model at runtime.
9. THE Detection_Service SHALL complete a full detection pass (frame capture + Dart_Tip_Detector inference) within 2 seconds on a mid-range device (e.g., a device with a 2018-era or newer SoC).

---

### Requirement 6: Color Segmentation Fallback for Dart Detection

**User Story:** As a player, I want the app to fall back to color-based dart detection if the AI model is unavailable, so that the feature remains functional in degraded conditions.

#### Acceptance Criteria

1. IF the Dart_Tip_Detector model fails to initialise or throws an unrecoverable error, THEN THE Detection_Service SHALL fall back to color segmentation using HSV thresholds to identify foreground pixel clusters within the Board_Region.
2. WHILE operating in color segmentation fallback mode, THE Detection_Service SHALL display a visible indicator informing the user that AI detection is unavailable and accuracy may be reduced.
3. THE Detection_Service SHALL apply the same confidence and count limits (up to three Dart_Tips) in fallback mode as in the primary AI detection path.

---

### Requirement 7: TFLite Model Asset Management

**User Story:** As a developer, I want both TFLite models to be bundled with the app and loaded efficiently, so that inference is available immediately without any network dependency.

#### Acceptance Criteria

1. THE TFLite_Runtime SHALL load the Board_Detector model from the app's bundled assets on first use and cache the interpreter for the duration of the app session.
2. THE TFLite_Runtime SHALL load the Dart_Tip_Detector model from the app's bundled assets on first use and cache the interpreter for the duration of the app session.
3. IF a bundled model file is missing or corrupt, THEN THE TFLite_Runtime SHALL log a descriptive error and THE Scorer SHALL fall back to the appropriate manual or color-segmentation path.
4. THE TFLite_Runtime SHALL release model interpreter resources when the Scorer feature is disposed to prevent memory leaks.
5. THE Scorer SHALL declare both TFLite model files as assets in `pubspec.yaml` under `flutter.assets`; no model file SHALL be downloaded at runtime.

---

### Requirement 8: Score Calculation

**User Story:** As a player, I want each detected dart position to be automatically converted to the correct darts score, so that the game score updates without manual input.

#### Acceptance Criteria

1. WHEN Dart_Tip pixel coordinates are returned by the Detection_Service, THE Score_Calculator SHALL transform each coordinate to normalised board coordinates using the Homography_Matrix.
2. THE Score_Calculator SHALL map each normalised board coordinate to a score according to the Canonical_Board layout, including single, double, triple, outer bull (25), and bullseye (50) regions.
3. IF a normalised coordinate falls outside the scoring area of the Canonical_Board, THEN THE Score_Calculator SHALL assign a score of 0 (miss) for that Dart_Tip.
4. THE Score_Calculator SHALL return a list of individual throw scores, one per detected Dart_Tip, in the order they were detected.
5. FOR ALL valid normalised board coordinates, applying the Score_Calculator SHALL produce a score in the set {0, 1–20, 25, 50, double 1–20 (2–40 even), triple 1–20 (3–60 odd multiples)}.

---

### Requirement 9: Game State Management

**User Story:** As a player, I want the app to track the game score across multiple players and throws, so that I can focus on playing rather than mental arithmetic.

#### Acceptance Criteria

1. THE Game_Controller SHALL support configuring a game with one or more Players (minimum 1, maximum 4) before the game starts.
2. THE Game_Controller SHALL support the 501 game variant: each Player starts with 501 points and reduces their score toward zero.
3. WHEN throw scores are confirmed, THE Game_Controller SHALL subtract the sum of the throw scores from the current Player's remaining score.
4. IF the sum of throw scores would reduce a Player's remaining score below zero, THEN THE Game_Controller SHALL reject the throw (bust), restore the Player's score to its value before the throw, and advance to the next Player's turn.
5. IF the sum of throw scores reduces a Player's remaining score to exactly zero and the final dart is a double or bullseye, THEN THE Game_Controller SHALL record the Player as having won the leg.
6. WHEN a Player wins a leg, THE Game_Controller SHALL display a win notification and offer options to start a new leg or end the session.
7. THE Game_Controller SHALL maintain a throw history for the current leg, recording each Player's throws in order.
8. WHEN the user manually overrides a detected score (see Requirement 10), THE Game_Controller SHALL apply the overridden value in place of the detected value.

---

### Requirement 10: Manual Score Override

**User Story:** As a player, I want to manually correct a misdetected score, so that detection errors don't ruin the game.

#### Acceptance Criteria

1. WHEN detection results are displayed, THE Scorer SHALL present each detected score with an edit control that allows the user to change the value.
2. WHEN the user selects an edit control, THE Scorer SHALL display a numeric input (dartboard score picker) limited to valid darts scores: 0 (miss), 1–20, 25, 50, and their doubles and triples.
3. WHEN the user confirms an overridden score, THE Scorer SHALL replace the detected score with the overridden value before passing it to the Game_Controller.
4. THE Scorer SHALL visually distinguish manually overridden scores from automatically detected scores in the throw summary display.

---

### Requirement 11: Overlay Visualisation

**User Story:** As a player, I want to see where the app thinks the darts landed on the board, so that I can verify detection accuracy before confirming the score.

#### Acceptance Criteria

1. WHEN detection results are available, THE Overlay_Renderer SHALL draw a marker at each detected Dart_Tip position on top of the Camera_Preview.
2. THE Overlay_Renderer SHALL annotate each marker with the calculated score for that Dart_Tip.
3. WHEN the user confirms or overrides scores, THE Overlay_Renderer SHALL clear the detection markers.
4. DURING calibration, THE Overlay_Renderer SHALL draw the Board_Region quadrilateral connecting the four detected or tapped corner points so the user can verify alignment.
5. THE Overlay_Renderer SHALL render all overlays at a frame rate that does not visibly lag behind the Camera_Preview.
6. WHEN Auto_Calibration is in progress, THE Overlay_Renderer SHALL display a scanning indicator to communicate that the Board_Detector is actively processing frames.

---

### Requirement 12: Calibration and Detection Pipeline (Round-Trip Integrity)

**User Story:** As a developer, I want the coordinate transform pipeline to be verifiable end-to-end, so that I can trust that a known board position always produces the correct score regardless of whether calibration was automatic or manual.

#### Acceptance Criteria

1. THE Calibration_Service SHALL produce a Homography_Matrix such that, when the four calibration corner points (from either the Board_Detector or Manual_Calibration) are transformed through it, the resulting normalised coordinates match the four corners of the Canonical_Board within a tolerance of ±0.01 normalised units.
2. FOR ALL normalised board coordinates within the Canonical_Board boundary, applying the inverse Homography_Matrix and then the forward Homography_Matrix SHALL return the original coordinate within a tolerance of ±0.001 normalised units (round-trip property).
3. THE Score_Calculator SHALL be deterministic: for any given normalised coordinate, THE Score_Calculator SHALL always return the same score.
4. FOR ALL valid darts scores S in the Canonical_Board, there SHALL exist at least one normalised coordinate that THE Score_Calculator maps to S (surjective coverage).
5. WHEN the Board_Detector produces corner points for a known test board image, THE Calibration_Service SHALL produce a Homography_Matrix that maps the board centre to the normalised origin (0.0, 0.0) within a tolerance of ±0.02 normalised units.

---

### Requirement 13: Persistence and Session Resume

**User Story:** As a player, I want the app to remember my calibration and current game state if I leave the app, so that I don't lose my game or have to recalibrate.

#### Acceptance Criteria

1. THE Scorer SHALL persist the current game state (player names, remaining scores, throw history) to local device storage after each confirmed throw.
2. WHEN the app is relaunched, THE Scorer SHALL restore the most recently persisted game state and offer the user the option to resume or start a new game.
3. THE Scorer SHALL persist the Homography_Matrix and its calibration source (Auto_Calibration or Manual_Calibration) to local device storage (as specified in Requirement 3.1).
4. IF no persisted game state exists on launch, THEN THE Scorer SHALL present the new game setup screen.
5. THE Scorer SHALL store all persisted data exclusively on the local device; THE Scorer SHALL make no network calls for persistence operations.
