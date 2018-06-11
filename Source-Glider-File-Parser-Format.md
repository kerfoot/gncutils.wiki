> [Wiki](https://github.com/kerfoot/gncutils/wiki) ▸ [Writing NetCDF Files](https://github.com/kerfoot/gncutils/wiki/Writing-NetCDF-Files) ▸ **Source Glider File Parser Format**

# Contents
+ [Background](#background)
+ [Parser Output Format](#parser-output-fornat)
    + [Slocum Example]()
    + [NAVOCEANO Example]()

## Background

## Parser Output Format

The basic format of a raw glider file parser is a dictionary with the following keys:

    {
        "data": [],
        "file_metadata": {},
        "sensors": [
            {
                "attrs": {},
                "sensor_name": " "
            },
            ...
        }
    }

where:

+ <b>data</b>: a [numpy.ndarray](https://docs.scipy.org/doc/numpy-1.14.0/reference/generated/numpy.ndarray.html) containing columns of data dimensioned on the (unlimited) record dimension.
+ <b>file_metadata</b>: a dictionary containing source file metadata.
+ <b>sensors</b>: an array of dictionaries in which each dictionary contains the source variables metadata.

### Slocum Example

Here's an example of the parser output of a raw Slocum glider ASCII data file:

    {
        "data": [],
        "file_metadata": {
            "all_sensors": "0",
            "dbd_label": "DBD_ASC(dinkum_binary_data_ascii)file",
            "encoding_ver": "2",
            "file_size_bytes": 4507845,
            "filename": "ru29-2017-004-2-89-sf",
            "filename_extension": "dbd",
            "filename_label": "ru29-2017-004-2-89-dbd(02480089)",
            "fileopen_time": "Sun_Jan_29_19:46:38_2017",
            "mission_name": "1K_N.MI",
            "num_ascii_tags": "14",
            "num_label_lines": "3",
            "num_segments": "1",
            "segment_filename_0": "ru29-2017-004-2-89",
            "sensors_per_cycle": "43",
            "source_file": "/Users/kerfoot/dev/gncutils/tests/ru29-20161105T0131/data/in/ascii/dbd/ru29_2017_004_2_89_dbd.dat",
            "the8x3_filename": "02480089"
        },
        "sensors": [
            {
                "attrs": {
                    "bytes": 4,
                    "units": "rad"
                },
                "sensor_name": "c_fin"
            },
            ...
        }
    }