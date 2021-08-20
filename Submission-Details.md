This page lists information on the submission procedure, algorithm and data formats, as well as the evaluation metrics.

## Submission procedure
If you and/or your group want to participate in the mock data challenge, we kindly ask you to contact us at [marlin.schaefer@aei.mpg.de](mailto:marlin.schaefer@aei.mpg.de) by December 31st, 2021. As all evaluation is done manually and we aim to be in close correspondence with any participants, we limit the number of submissions to roughly 30.

Once registered, you have time to work on your final submission until Feburary 28th, 2022 which is the final submission deadline. To submit your algorithm we ask you to send us a mail with the required code attached or to share a git-repository. In case files are too large to be transferred via standard e-mail we offer the use of Cryptshare to transfer large files. If neither of these options work, feel free to get in contact with us at [marlin.schaefer@aei.mpg.de](mailto:marlin.schaefer@aei.mpg.de).

We will evaluate each submission on a smaller validation set and return the metrics derived on this validation set to the submitting group. We then ask the group to verify that we are able to reproduce the expected search behavior within margin of error. This allows groups to make sure that the submitted algorithm was the correct version and that no unexpected error occurred. We explicitly ask groups to not use this as a means to optimize their code and only view it as a verification step.

If the results on the validation set are signed off by the submitting group as correct, the algorithm will then be applied to a secret data set that is the same for all groups. Results on this set will not be communicated back to the group prior to the submission deadline.

The submission may be retracted at any point prior to final publication of the paper.

## Algorithm input/output format
### Input
Each algorithm is expected to process a [HDF5 file](https://www.hdfgroup.org/solutions/hdf5/) containing the raw detector data. Details on this data can be found [[here|Data-Sets]]. It is expected that any required pre-processing is done by the algorithm itself.

The input file contains two groups `H1` and `L1` which store one or multiple datasets for the detectors Hanford and Livingston, respectively. The datasets are named by their integer start times. The exact start time is stored in the attributes of each of these datasets under the key `start_time`.

The file structure may look something like this
```
root
├── H1
│   ├── 0
│   │   └── attrs
│   │        ├── start_time
│   │        └── delta_t
│   ├── 7200
│   │   └── attrs
│   │        ├── start_time
│   │        └── delta_t
│   └── ...
└── L1
    ├── 0
    │   └── attrs
    │        ├── start_time
    │        └── delta_t
    ├── 7200
    │   └── attrs
    │        ├── start_time
    │        └── delta_t
    └── ...
```
In this case there are (at least) two datasets per detector with the start times 0 and 7200 (in seconds). Additional datasets may be present, as indicated by `...`. The start times are always the same in both detectors. To view the available datasets you can use `h5py`
```Python
import h5py

file_path = "" #Insert path to file

with h5py.File(file_path, 'r') as file:
    print(file['H1'].keys())
```

The data can be easily loaded into a PyCBC TimeSeries using the following code:
```Python
from pycbc.types import load_timeseries

file_path = "" #Insert path to file here
start_time = "" #Insert integer start-time here

h1_ts = load_timeseries(file_path, group=f'H1/{start_time}')
l1_ts = load_timeseries(file_path, group=f'L1/{start_time}')
```

### Output
The algorithm is expected to output a single [HDF5 file](https://www.hdfgroup.org/solutions/hdf5/) for a given input file. This file is expected to contain exactly 3 datasets all of equal length. The datasets are supposed to be named and contain the data as detailed in the table below
| Key  | Data description                                                                                                                                                                                                                                                                                                                                     |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| time | The GPS times at which the algorithm expects an injection to be present. This must be a 1D array containing all suspected event times, concatenated over all analyzed input segments.                                                                                                                                                                |
| stat | A ranking-statistic like quantity, meaning that a larger value corresponds to a higher certainty of the algorithm to have found a true signal.                                                                                                                                                                                                       |
| var  | The timing accuracy of the prediction. The returned `time` may not coincide with an injection perfectly. This number gives the allowed tolerance around an injection time to accept true positives, i.e. the maximum allowed separation between an injection and the recovered event time. Note, this value may be constant for all returned events. |

## Algorithm format
You may either submit an executable that can be run via `./` using the [installed software stack]() or a singularity image if you have further software dependencies. In case of any problems or questions feel free to contact us directly or join our [monthly support calls]().

Either way the program needs to accept to positional arguments, where the first is the absolute path to the [input file](#Input) and the second is the absolute path at which the [output file](#Output) should be stored.

Example:
```
./script.py input_path.hdf output_path.hdf
```
```
singularity run singularity_image.sif input_path.hdf output_path.hdf
```

## Evaluation metrics
