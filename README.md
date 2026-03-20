# README - Dynamic_multiscale_buffer_generator

## General Description

This script was developed to be executed exclusively in the QGIS environment (version 3.34.5).

It executes the "Buffer" tool using a spreadsheet (.xls), allowing the user to add as many rows as needed for each buffer type.

As a result, delineations are generated at various scales: Riparian Buffer (RB), Local Contributing Area (LCA), and Riparian Buffer in Local Contributing Area (RBLCA), within a pre-existing polygon.

This is made possible by using pre-existing tools (Buffer, Split Vector Layer, Convert Format, and Clip) in QGIS, combined with additional commands.

**Important:** This script cannot be executed outside the QGIS environment. It utilizes internal libraries and tools, such as the QGIS `processing` framework.

## Authors

- Henrique Ledo Lopes Pinho
- Jéssica Bassani de Oliveira
- Yzel Rondon Suarez

## Requirements

- **QGIS:** Version 3.34.5
- **Operating Systems:** Windows or Linux.

## Required Files

All input shapefiles must be in the same planar projection system (we used UTM).

- **Delineated polygons** of the entire contribution area for each site.
- **Points in Shapefile format** (in this case, referring to the field monitoring points).
- **Spreadsheet in ".xlsx" format,** containing user-defined parameters with the buffer type and necessary distances.
- **Line or polygon file in Shapefile format** (in this case, representing the drainage network, river, lake, etc.).

## Project Structure

- `/multiscale_parameters.xlsx` - Excel spreadsheet with parameters (buffer distances).
- `/RESULT_MULTI` - Folder for the output files, where results are stored.
- `/Points_Collected.shp` - Points from the monitoring collection site.
- `/DRAINAGE` - Folder containing the hydrological representation file (line or polygon).
- `/POLYGONS` - Folder containing the delineated polygons of the entire contribution area for each monitoring site.
- `apply_difference = ` # True --> apply difference; False --> do not apply (generally used when the user uses a polygon as the water representation layer and wishes to exclude the water body from the analysis).

## Running the Script

1. Open QGIS.
2. Go to `Plugins` > `Python Console`.
3. Copy and paste the content of the `Script.py` file into the QGIS Python console, or open the .py file through the console.
4. Select all commands (CTRL+A) and press `Enter` to execute.

## Generated Outputs

**The number of outputs will depend on the quantity and type of parameters defined by the user, but the complete process consists of:**
**(here, "x" represents a value in meters to be defined by the user, and [Point] identifies a specific point)**

- `RESULT_MULTI/1BUFFER_CIRCULAR/circular_"x"m.shp` - Circle around the point.
- `RESULT_MULTI/2SPLIT_LAYERS/circular"x"m_buffer/point_Point"x".gpkg` - Split circular layers for each point.
- `RESULT_MULTI/3CONVERT_FORMAT/"x"m_circ/"x"m_circPoint"x".shp` - Converts circular buffer layers from ".gpkg" to ".shp".
- `RESULT_MULTI/4LCA_Temporary/area_buffer_"x"m_Point"x".shp` - Clips the circular buffers by the contribution area polygon of each point and calculates the area.
- `RESULT_MULTI/5LCA_Definitive/LCA_"x"m_Point"x".shp` - Stores only the LCAs with an area value smaller than the general delineation polygon.
- `RESULT_MULTI/6TARGET_LAYER_FOR_RIPARIAN_BUFFER/layer_pointPoint"x".shp` - Clips the hydrological representation file within the delineation of each point.
- `RESULT_MULTI/7RB_Temporary/temp_RB_50_Point1` - Generates a riparian buffer from the hydrological representation file.
- `RESULT_MULTI/8RB_Definitive/RB_50_Point1` - Clips the excess riparian buffer by the general delineation of each point.
- `RESULT_MULTI/9RBLCA/LCA_500_RB_50_Point1` - Stores the RBLCA.
- `RESULT_MULTI/ECA_WITH_AREA` - Stores the area calculation data for each polygon corresponding to the general delineation of each point.
- `RESULT_MULTI/LCA_EXTRAPOLATED_AREAS/LCA_5000m_Point112` - Stores only the LCAs with an area value greater than their general delineation polygon.

## Priority Outputs

- `RESULT_MULTI/5LCA_Definitive/LCA_"x"m_Point"x".shp` --> LCA
- `RESULT_MULTI/8RB_Definitive/RB_50_Point1` --> RB
- `RESULT_MULTI/9RBLCA/LCA_500_RB_50_Point1` --> RBLCA

## Recommendations and Precautions

1.  **Do not change the code's indentation:** Changes can cause errors.
2.  **Correct the geometry of all input files** before starting the process.
3.  **Ensure that each point is within its respective general delineation.**
4.  **Check that the names and number of points match the general delineations.**
5.  **Verify the configuration paths:** Use forward slashes `/` to avoid system errors.
6.  **Do not use spaces or special characters** (ç, ã, é, #, @, etc.) in filenames or paths.
7.  **Avoid very long names** (more than 30 characters may cause issues).
8.  **Correct Formats:**
    - Coordinate file: `.txt` with `x,y` separated by a comma.
    - Point Shapefile: Must contain a column named "Pontos".
9.  **Permissions:** Ensure that the output directory has write permissions.

## Troubleshooting

1.  **Error loading point layer:** Check the file path and its integrity (planar projection).
2.  **Error in coordinates:** Confirm the `x,y` format without extra spaces.

## Situations Where the Algorithm WILL NOT WORK:

- Using versions prior to 3.34-Prizren to run the script.
- Non-planar Coordinate Reference Systems.
- Different Coordinate Reference Systems among the input files.
- Spaces in the `.txt` coordinate file.
- Column names that are different from the example file.
- Trying to run it a second time without deleting the "RESULT_MULTI" folder.
- Not following the "## Recommendations and Precautions" section.

## Institutional Support and Partnerships

- State University of Mato Grosso do Sul (UEMS), Dourados, Brazil
- Center for Natural Resources Studies (CERNA-UEMS), Dourados, Brazil
- Graduate Program in Natural Resources (PGRN-UEMS), Dourados, Brazil
- Bachelor's Course in Information Systems (UEMS), Dourados, Brazil
- Laboratory of Studies in Aquatic Environments (GEAAQUA - UEMS), Dourados, Brazil
- Technological Innovation Center of the State University of Mato Grosso do Sul (NIT-UEMS), Brazil

## Funding Agencies

- Coordination for the Improvement of Higher Education Personnel (CAPES), Brazil
- National Council for Scientific and Technological Development (CNPq), Brazil
- Foundation for the Support of Education, Science and Technology of the State of Mato Grosso do Sul (Fundect), Brazil

## Contact

For support or questions, please contact one of the authors via email: geaaqua@uems.br

---

## License

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General 
Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option)
any later version.
