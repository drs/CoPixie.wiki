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

Typical analysis are described in the manuscript supplementary material. To replicate this analysis, download the [Beads tracking dataset](https://doi.org/10.6084/m9.figshare.25246036). This dataset contains the metadata, configuration files and the input files. Before running CoPixie, the path in the Metadata must be changed to the full path of the `CoPixie-Beads/Input` directory (ex. `C:\Users\Username\Downloads\CoPixie-Beads\Input`). Analysis can then be run using the CoPixie GUI with the provided configuration files. The expected results for each configuration files are also available in the `Output` directories. 

# Contact

For questions, suggestions, comments, or bug reports, please use [the GitHub Issues](https://github.com/drs/CoPixie/issues) page. We appreciate your feedback and contributions!