diff --git a//dev/null b/wiki/IMU_GNSS_Workflow.md
index 0000000000000000000000000000000000000000..a92ae33d84cf49fc34390d949b95c2e8ce6dfb2c 100644
--- a//dev/null
+++ b/wiki/IMU_GNSS_Workflow.md
@@ -0,0 +1,56 @@
+# IMU-GNSS Processing Workflow
+
+This page summarizes the multi-step demonstration implemented in the repository. It mirrors the instructions in `TASKS.md` so the overall flow is captured in a single document.
+
+## Task 1 – Define Reference Vectors in NED
+1. **Set Initial Latitude and Longitude from GNSS ECEF Data** – Convert the first valid GNSS position from ECEF to geodetic coordinates to establish the reference location.
+2. **Define Gravity Vector in NED** – Use `g = 9.81 m/s²` to define `[0, 0, g]`.
+3. **Define Earth Rotation Rate Vector in NED** – Compute the Earth's rotation vector at the reference latitude.
+4. **Validate and Print Reference Vectors** – Ensure the vectors are well-formed and log them.
+5. **Plot Location on Earth Map** – Generate a PDF map of the starting point.
+
+## Task 2 – Measure the Vectors in the Body Frame
+1. **Load and Parse IMU Data** – Read the raw IMU dataset of velocity and angular increments.
+2. **Estimate Static Body-Frame Vectors** – Average the first seconds to estimate static accelerometer and gyroscope values.
+3. **Define Gravity and Earth Rate in Body Frame** – Express gravity and rotation in sensor axes.
+4. **Validate and Print Body-Frame Vectors** – Check magnitudes and display the vectors.
+
+## Task 3 – Solve Wahba’s Problem
+1. **Prepare Vector Pairs** – Normalize body and reference vectors for attitude determination.
+2. **TRIAD Method** – Determine the body-to-NED rotation matrix with the TRIAD algorithm.
+3. **Davenport’s Q-Method** – Compute the same rotation with Davenport’s approach.
+4. **SVD Method** – Use singular value decomposition to solve for attitude.
+5. **Convert to Quaternions** – Convert the TRIAD and SVD matrices to quaternion form.
+6. **Validate and Compare Methods** – Measure alignment error for each method.
+7. **Plot Errors and Quaternions** – Save PDFs showing orientation errors and quaternion components.
+8. **Store Rotation Matrices** – Save results for later tasks.
+
+## Task 4 – GNSS and IMU Data Integration and Comparison
+1. **Access Rotation Matrices from Task 3** – Reuse the computed attitudes for transforming IMU data.
+2. **Compute ECEF↔NED Rotations** – Build matrices for frame conversion.
+3. **Load GNSS Data** – Read positions and velocities from the GNSS CSV file.
+4. **Extract Relevant Columns** – Obtain time, position and velocity measurements.
+5. **Define Reference Point** – Select a fixed origin in ECEF/NED for differencing.
+6. **Compute Rotation Matrix** – Calculate the ECEF-to-NED matrix at the reference location.
+7. **Convert GNSS Data to NED** – Transform positions and velocities into the local frame.
+8. **Estimate GNSS Acceleration** – Differentiate velocity to approximate acceleration.
+9. **Load IMU Data and Correct for Bias** – Remove accelerometer and gyroscope bias for each method.
+10. **Set IMU Parameters and Gravity Vector** – Specify constants used during integration.
+11. **Initialize Output Arrays** – Allocate arrays for position, velocity and acceleration.
+12. **Integrate IMU Accelerations** – Propagate motion using each method’s body-to-NED rotation.
+13. **Validate and Plot Data** – Create comparison plots (NED, ECEF, body) and export PDFs.
+
+## Task 5 – Sensor Fusion with Kalman Filter
+1. **Configure Logging** – Ensure consistent logging across the workflow.
+2. **Rotation Matrix – ECEF to NED** – Provide a helper function for frame conversion.
+3. **Load GNSS and IMU Data** – Read all measurements needed for filtering.
+4. **Integrate IMU Data for Each Method** – Propagate position and velocity from the corrected IMU data.
+5. **Apply Zero-Velocity Updates (ZUPT)** – Zero velocity when the platform is stationary.
+6. **Kalman Filter for Sensor Fusion** – Fuse GNSS measurements with the IMU integration results.
+7. **Handle Event at 5000 s** – Placeholder for event-based processing (unused in the demo).
+8. **Plot Fusion Results** – Export PDFs showing fused trajectories for each method.
+9. **Evaluate Filter Results – Residuals & Attitude** – Compute residual errors, derive attitude angles over time, and create additional plots.
+
+---
+
+Copy this page into your wiki to provide a single reference describing the entire workflow. The included PDF files (named `1_*.pdf` through `5_*.pdf`) illustrate the results of each task.
