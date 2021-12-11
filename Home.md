# Neuropixels Toolkit

## Usecase Diagram
![Here should be a usecase diagram](https://github.com/Yambottle/neuropixels-toolkit/blob/main/docs/usecase_diagram.drawio.png)

## Class Diagram
![Here should be a class diagram](https://github.com/Yambottle/neuropixels-toolkit/blob/main/docs/class_diagram.drawio.png)

## For future development:
To reduce/remove python dependencies:
There are three major parts that currently(Dec 10, 2021) still depending on python. 
- `createInputJson` [here](https://github.com/jenniferColonell/ecephys_spike_sorting/blob/master/ecephys_spike_sorting/scripts/create_input_json.py)
- `tPrime_helper` [here](https://github.com/jenniferColonell/ecephys_spike_sorting/tree/master/ecephys_spike_sorting/modules/tPrime_helper)
- `kilosort_helper` [here](https://github.com/jenniferColonell/ecephys_spike_sorting/tree/master/ecephys_spike_sorting/modules/kilosort_helper)
     - There are several post-kilosort submodules that written in python as well.(large amount of translation required) [here](https://github.com/jenniferColonell/ecephys_spike_sorting/tree/master/ecephys_spike_sorting/modules)

The work that translates python code to MATLAB code is straight forward, but it is complex to translate the code that depends on other python-only util packages directly or indirectly, like:
- `tk in createInputJson if traceback the import from SpikeGLX_utils` [here](https://github.com/jenniferColonell/ecephys_spike_sorting/blob/348a23d97663ae4f94afd434bb5d1041cc1080f4/ecephys_spike_sorting/scripts/create_input_json.py#L5)
- `fnmatch in tPrime_helper` [here](https://github.com/jenniferColonell/ecephys_spike_sorting/blob/348a23d97663ae4f94afd434bb5d1041cc1080f4/ecephys_spike_sorting/modules/tPrime_helper/__main__.py#L6)

The solution will be either find a similar util package in MATLAB, or reproduce the similar logic such as `fnmatch`, `ArgSchema`. The worst case would be we only provide limited functionalities.


