# Summary

Single-particle imaging and tracking can be combined with colocalization analysis to study the dynamic interactions between macromolecules in living cells. CoPixie is a software that identifies colocalization events between single-particle tracks in multiple channels. CoPixie handles image processing in batch of multiple datasets, each containing two or more image channels, according to a configuration file provided by the user. Input files can be movies with tracking information or still images. The output of CoPixie consists of tables of colocalization events for each dataset. Notably, CoPixie identifies which segments of the particles tracks colocalize and also ouputs information on gaps in colocalization and absence of colocalisation. 

# Download and installation

## Requirements

Ensure you have Python 3 installed (version >= 3.7) along with the required Python modules. On Linux or macOS, a recent Python version is expected. For Windows OS, you can download the latest Python 3 version from [Python](https://www.python.org/). To manage module installations and avoid conflicts, it's recommended to use a [virtual environment](https://docs.python.org/3/tutorial/venv.html).

```
pip install psutil configobj pandas ansi2html scikit-image
```

To use CoPixie graphical user interface, PyQt6 is also required. 

``` 
pip install PyQt6
```

## Installation

Download the latest version of CoPixie from [this GitHub repository](https://github.com/drs/DCTracker/releases) and unpack it into any directory.

# Running CoPixie 

CoPixie offers both command line and graphical user interface options. 

## Graphical mode

Run the CoPixie script (`CoPixie/bin/CoPixie`) from the operating system interface or execute it from the terminal without arguments on any system with a graphical interface.

## Command line mode

To run CoPixie in command line mode, use the following syntax:

```
CoPixie -c CONFIG -m METADATA [-o OUTPUT]
```

Parameters:

`-c`: Path to the configuration file specifying analysis settings.  
`-m`: Path to the metadata file (CSV format) containing information about the imaging movies.  
`-o`: Optional parameter to specify the output directory for the analysis results.  

Example:

```
CoPixie -c path/to/config.cfg -m path/to/metadata.csv -o path/to/output_directory
```

### Example dataset

The procedures for typical analyses are detailed in the supplementary material of the manuscript. To replicate these analyses, you can download the [Beads tracking dataset](https://doi.org/10.6084/m9.figshare.25246036). This dataset contains metadata, configuration files, and input files necessary for the analysis.

Before executing CoPixie, it is essential to update the path in the Metadata to the full directory path of the `CoPixie-Beads/Input` directory (e.g., `C:\Users\Username\Downloads\CoPixie-Beads\Input`). Following this adjustment, the CoPixie GUI can be utilized to run the analysis, utilizing the provided configuration files.

The anticipated results for each configuration file can be found in the corresponding `Output` directories. These directories contain the outcome of the analysis based on the specified configurations.

# Citation

A preprint for this work is available on bioRxiv : Prince S., Maguemoun K., Ferdebouh M., Querido E., Derumier A., Chartrand P. Single-particle track colocalization using CoPixie reveals the impact of cancer-associated POT1 mutations on telomerase-telomere interactions. https://doi.org/10.1101/2024.02.19.580537

# Contact

For questions, suggestions, comments, or bug reports, please use [the GitHub Issues](https://github.com/drs/CoPixie/issues) page. We appreciate your feedback and contributions!