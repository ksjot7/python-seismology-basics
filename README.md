# Python & ObsPy Tutorials

A pair of Jupyter notebooks for learning Python fundamentals and applying them to seismological data analysis with ObsPy.

## Contents

### 1. `PKV_Tutorail4Python.ipynb` — Python Basics Tutorial
An introductory walkthrough of core Python concepts, including:
- Variables and data types (int, float, string, boolean, list, tuple, dict, set)
- Arithmetic, comparison, and logical operators
- Control structures (if/else, for loops, while loops)
- Functions (single and multiple arguments)
- List and dictionary operations, including nested dictionaries
- File handling (read/write)
- Error handling with `try`/`except`
- Python modules (custom and built-in, e.g. `math`)
- An introduction to **pandas** and **matplotlib** for reading a CSV of earthquake data and plotting magnitude/depth over time

### 2. `pkv_tutorial_obspy.ipynb` — Introduction to ObsPy
A hands-on guide to **ObsPy**, a Python library for seismology, covering:
- Installing ObsPy
- Fetching seismic waveform data from IRIS via the FDSN client
- Inspecting `Stream` and `Trace` objects
- Plotting waveforms (built-in and custom matplotlib plots)
- Preprocessing data: detrending, filtering (bandpass), and resampling
- Saving processed data (MiniSEED, SAC formats)
- Fetching seismic event (earthquake) catalogs

## Requirements

```bash
pip install pandas matplotlib obspy
```

## Usage

Clone the repository and open the notebooks in Jupyter:

```bash
git clone <your-repo-url>
cd <your-repo-name>
jupyter notebook
```

## Notes

These notebooks are learning/reference material and include example code snippets for common data analysis and seismology workflows in Python.
