# README – S-type and A2-type Granite Crystallisation Paths

## Overview

This MATLAB Live Script reads AlphaMELTS liquid-composition output files for S-type and A2-type granite models. It plots their crystallisation paths on a K2O–Na2O diagram and displays temperature contours.

The script shown here is set up for the **12 kbar** models.

## Input files

The script reads two AlphaMELTS output files:

- `Liquid_comp_tbl_S_type.txt` – S-type model
- `Liquid_comp_tbl_A2_type.txt` – A2-type model

Update the file paths in the script to match the folders on your computer.

## What the script does

1. Reads the S-type and A2-type liquid-composition tables using `readtable`.
2. Removes the initial rows specified in the script:
   - S-type: starts from row 134.
   - A2-type: starts from row 136.
3. Extracts the required columns:
   - Column 17: K2O
   - Column 16: Na2O
   - Column 3: Temperature
4. Converts the table columns into numeric arrays.
5. Removes records where K2O, Na2O or temperature is not finite.
6. Uses `griddata` with the `natural` interpolation method to interpolate the temperature data onto a grid.
7. Plots the modelled liquid compositions and temperature contours.
8. Adds the representative bulk compositions of the S-type and A2-type granites.

## Plot symbols and colours

| Symbol / colour | Meaning |
|---|---|
| Red circle | Bulk composition of the S-type granite |
| Blue circle | Bulk composition of the A2-type granite |
| Red asterisks | S-type model crystallisation path |
| Blue or black asterisks | A2-type model crystallisation path (depending on the plotting section) |
| Filled colour field | Interpolated temperature field |
| Black contour lines | Temperature contours (isotherms) |

The colour of the A2-type path is set to black in one plotting section and blue in another. The legend and plotted colour should be kept consistent in the final figure.

## Bulk-composition coordinates

The script uses the following fixed coordinates:

- S-type: K2O = 4.9132 wt.% and Na2O = 3.1668 wt.%
- A2-type: K2O = 4.955533981 wt.% and Na2O = 2.992135922 wt.%

If the representative compositions change, update these coordinate values in the `plot` commands.

## Important settings to check

Before running the script, check the following:

- **File paths:** Replace the current computer-specific Windows paths with the correct locations of the input files.
- **Row selection:** The script skips the rows before 134 for S-type and before 136 for A2-type. Confirm that these starting rows are appropriate for the output files being used.
- **Column numbers:** The script assumes that columns 17, 16 and 3 contain K2O, Na2O and temperature, respectively. Check the headers and column order if a different AlphaMELTS output file is used.
- **Pressure:** The current file paths and figure title refer to 12 kbar. For another pressure, select the corresponding AlphaMELTS output files and update the figure title.
- **Axes:** The script contains different axis limits for different versions of the plot. Adjust them depending on the range you want to show.

## Running the script

1. Open `Code.mlx` in MATLAB.
2. Update the input file paths.
3. Check the row numbers and column assignments.
4. Run the Live Script.
5. Select the plotting section that produces the figure you want to use.

## Note on interpretation

The S-type and A2-type paths in this script are plotted from their respective AlphaMELTS liquid-composition output files. They are **separate modelled crystallisation paths**. This plot by itself does not model or prove the formation of A2-type granite from an S-type melt. Demonstrating that possibility would require a separate simulation starting with the S-type composition and tracking its residual liquid towards the A2-type composition.

