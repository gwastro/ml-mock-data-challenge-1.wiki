This page describes the four data sets which are used to test the submitted algorithms. Software to create instances of these data sets is provided in the script `generate_data.py` of this repository. For details on the usage of this script, please refer to the main page about the available software [here]().

There are four distinct data sets labeled by an increasing integer index. The higher the index, the more realistic the data set.

For final evaluation each data set will of 1 month duration. They will be generated using the provided script with an unknown seed. All submission are then applied to these data sets and evaluated as detailed [here]().

## Details
All data sets contain time domain data from the two detectors in Hanford and Livingston sampled at 2048Hz. This data is raw, i.e. no pre-processing like whitening, bandpassing, etc. has been performed on it. Injected waveforms are generated using the waveform approximant IMRPhenomXPHM. The parameters shown in the table below are the same for all four data sets. Other parameters are varied as described in the following sections.
![Fixed parameter distributions: isotropic in sky location, inclination uniform in cosine angle, coalescence phase and polarization uniform from 0 to 2 Pi](https://github.com/gwastro/ml-mock-data-challenge-1/blob/master/wiki/fixed-parameters.png "Parameter distributions")

### Data Set 1

### Data Set 2

### Data Set 3

### Data Set 4