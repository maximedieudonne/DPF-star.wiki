### Script Overview: `00_loop_decimation.py`

This script automates the **conversion, decimation, and visualization** of 3D mesh files (in GIFTI format) for robustness testing in mesh sampling. It is part of the `test_sampling_robustess` pipeline and performs the following steps for each mesh in a dataset:

<p align="center">
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res25.png" width="30%" />
<img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res50.png" width="30%" />
<img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res75.png" width="30%" />
</p>


#### Workflow Description:

1. **Initialize Environment**  
   - Loads paths and constants from the `path_manager`.
   - Specifies working directories and file extensions.

2. **List Input Meshes**  
   - Scans the dataset directory for input GIFTI (`.gii`) mesh files.

3. **Preprocessing and Format Conversion**  
   For each input mesh:
   - Converts the GIFTI mesh to PLY format (used by MeshLab).
   - Re-converts the PLY back to GIFTI to standardize formats.
   - Stores outputs in a structured folder named after the mesh.

4. **Snapshot Generation**  
   - Takes a snapshot (PNG image) of the original resolution mesh (`res100`) using MeshLab, saved in a `snapshot` subfolder.

5. **Resolution Decimation Loop**  
   - For each target resolution in the `SAMPLING_LIST`, the script:
     - Applies mesh decimation to reduce the number of vertices/faces.
     - Saves both PLY and GIFTI versions of the decimated mesh.
     - Generates a snapshot image of each decimated mesh for visual comparison.

This process ensures that meshes at various levels of detail are consistently processed and visualized, enabling robust evaluation of sampling and decimation strategies.


### Script Overview: `01_loop_dpfstar.py`

This script automates the **batch computation of DPF-star descriptors** for a set of decimated 3D brain meshes across multiple resolutions. It is part of the `test_sampling_robustess` pipeline and works as a continuation of the decimation process handled by `00_loop_decimation.py`.

<p align="center">
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res25_dpfstar.png" width="30%" />
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res50_dpfstar.png" width="30%" />
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/sampled_meshes/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf/snapshot/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_res75_dpfstar.png" width="30%" />
</p>

#### Workflow Description:

1. **Initialize Environment**  
   - Loads configuration variables such as the working directory and sampling resolutions from `path_manager`.
   - Sets up paths and defines the GIFTI (`.gii`) file extension.

2. **List Input Meshes**  
   - Retrieves the list of original (non-decimated) mesh files from the dataset directory.

3. **DPF-star Computation Loop**  
   For each mesh:
   - Extracts the base filename (without extension).
   - Iterates over each resolution listed in `SAMPLING_LIST`.
   - Constructs the path to the corresponding decimated mesh (in `.gii` format).
   - Calls `compute_dpfstar.main()` to compute the DPF-star descriptor for that mesh version.
   - The computation is silent (`display=False`) to allow for batch processing.

#### Purpose:

This script ensures that the **DPF-star signature** is computed for each mesh at every resolution level, allowing for downstream comparison and evaluation of sampling robustness in mesh-based morphometry or shape analysis tasks.

### Script Overview: `02_loop_histogram.py`

This script performs **density visualization and statistical comparison** of DPF-star descriptors across different mesh resolutions. It is the third step in the `test_sampling_robustess` pipeline and is used to assess how mesh simplification affects the distribution of the computed descriptors.


<p align="center">
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/stats/density_vs_sampling/sub-CC00621XX11_ses-177900_hemi-L_space-T2w_wm.surf_density_plot.png" width="30%" />
<img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/stats/density_vs_sampling/sub-CC00063AN06_ses-15102_hemi-L_space-T2w_wm.surf_density_plot.png" width="30%" />
<img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/stats/density_vs_sampling/sub-KKI2009_505_ses-MR1_hemi-L_space-T2w_wm.surf_density_plot.png" width="30%" />
</p>


#### Workflow Description:

1. **Initialize Environment**  
   - Loads working directory and sampling resolutions from the `path_manager`.
   - Sets paths to the dataset and to the computed DPF-star textures.
   - Defines the number of bins for histogram analysis.

2. **List Input Meshes**  
   - Retrieves all subject mesh files from the dataset directory.

3. **Load DPF-star Values**  
   For each subject:
   - Extracts the base mesh name.
   - Loads DPF-star values for all predefined resolution levels (`res100`, `res75`, `res50`, `res25`) from the corresponding `.gii` texture files.
   - Stores the values in a list for processing.

4. **Density Plotting**  
   - Uses `plot_density_curves()` to generate and display overlaid density plots for each resolution, allowing for a visual comparison of DPF-star distributions across levels of mesh decimation.

5. **Histogram-Based Statistical Testing**  
   - Computes binned histograms for each resolution.
   - Passes these histograms to `compare_histograms()` to perform statistical comparisons (e.g., Chi-squared tests or similar).
   - Displays the results in a readable dataframe using `ace_tools_open`.

6. **Interpretation of Results**  
   - A high-level conclusion is printed by `interpret_results()`, summarizing the robustness or variation observed in the DPF-star descriptors across resolutions.

####  Purpose:

This script evaluates whether the **DPF-star descriptor remains statistically consistent** when computed on meshes of varying resolution. It provides both visual insights and quantitative metrics for robustness validation in shape analysis pipelines.

### Script Overview: `03_loop_projection.py`

This script handles the **interpolation of high-resolution DPF-star descriptors onto lower-resolution meshes**, enabling direct comparison of textures across different levels of mesh decimation. It constitutes the fourth step in the `test_sampling_robustess` pipeline.

#### Workflow Description:

1. **Environment Setup**  
   - Loads paths from `path_manager`.
   - Sets the working directory and identifies the folders for mesh and texture data.
   - Defines the source resolution (`res100`) and the list of target resolutions (`res75`, `res50`, `res25`).

2. **List High-Resolution Meshes**  
   - Scans the dataset folder for all `.gii` files corresponding to the full-resolution meshes.
   - Extracts base subject names from filenames.

3. **Load High-Resolution Data**  
   For each subject:
   - Loads the full-resolution mesh and the corresponding DPF-star texture.

4. **Iterative Interpolation to Lower Resolutions**  
   For each target resolution:
   - Loads the low-resolution mesh and its associated DPF-star texture.
   - Interpolates the high-resolution DPF-star values onto the geometry of the low-resolution mesh using `map_low_to_high()` from the `interpolation_meshes` module.
   - Saves the interpolated texture as `mapped_dpfstar.gii` in the appropriate resolution folder.

#### Purpose:

The goal of this script is to **map high-resolution descriptors onto lower-resolution geometries**, enabling fair and consistent visual or quantitative comparisons between computed and interpolated DPF-star values. This is particularly useful for assessing the **fidelity of descriptor transfer** across decimation levels in morphometric pipelines.


### Script Overview: `04_compute_mse.py`

This script evaluates the **accuracy of DPF-star interpolation** by computing error metrics between the original low-resolution DPF-star textures and their interpolated versions (projected from high-resolution). It is the fifth and final step of the `test_sampling_robustess` pipeline.


<p align="center">
  <img src="https://raw.githubusercontent.com/maximedieudonne/DPF-star/refs/heads/master/research/test_sampling_robustess/data_test_sampling_robustess/stats/MSE_across_subjects/boxplot_NRMSE.png" width="50%" />
</p>


#### Workflow Description:

1. **Environment Setup**  
   - Loads working directories, file paths, and sampling resolutions from `path_manager`.
   - Defines evaluation metrics: **MSE**, **NRMSE**, and **MAE**.

2. **List Subject Meshes**  
   - Reads all `res100` mesh files from the `subdataset` folder to identify subject names.

3. **Error Computation Loop**  
   For each subject and each target resolution (`res75`, `res50`, `res25`):
   - Loads the **reference DPF-star texture** (computed directly on the decimated mesh).
   - Loads the **mapped DPF-star texture** (interpolated from high resolution).
   - Computes the following metrics:
     - **MSE (Mean Squared Error)**
     - **NRMSE (Normalized Root Mean Squared Error)**
     - **MAE (Mean Absolute Error)**
   - Stores the results in a structured list.

4. **Results Presentation**  
   - Displays the results using `ace_tools_open` in a table.
   - Saves the error summary as a CSV file in the `stats` folder.

5. **Visualization**  
   - Generates and saves **boxplots** for each metric across target resolutions using Seaborn.
   - Plots are stored as high-resolution PNG files for later use in reports or publications.

#### Purpose:

This script provides a **quantitative assessment of interpolation fidelity** between high- and low-resolution DPF-star descriptors. It is essential to understand how well high-res descriptors can approximate or substitute actual low-res computations in downstream analyses.

---

 **Output files:**
- CSV summary: `stats/interpolation_errors_summary_reloaded.csv`
- Figures: `stats/boxplot_MSE.png`, `boxplot_NRMSE.png`, `boxplot_MAE.png`

