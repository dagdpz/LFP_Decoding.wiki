Welcome to the LFP_Decoding wiki!

This page contains relevant information for running the lfp decoding pipeline. 

# Software requirements: 

1. MATLAB 2014b or later
2. LFP time frequency analysis pipeline
    * Download LFP analysis pipeline from [here](https://github.com/dagdpz/LFP_timefrequency_analysis), and add it to the path using 

            addpath(<path_to_lfp-analysis-pipeline>)

3. Fieldtrip toolbox 
    * Download [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and add it to path. Please be aware that you should not add FieldTrip with all subdirectories to your path. Therefore, do 

            addpath(<path_to_fieldtrip>)

            ft_defaults
 
            [ftver, ftpath] = ft_version;
            rmpath(fullfile(ftpath, 'external', 'signal'))
            rmpath(fullfile(ftpath, 'external', 'stats'))
            rmpath(fullfile(ftpath, 'external', 'images'))

      `<path_to_fieldtrip>` is the absolute path to the folder to which Fieldtrip toolbox was downloaded

4. LIBSVM library v3.24
    * This is already included in the \external folder and added into the path. Therefore, no action is required. Please check [here](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) for more information about this library. In case you want to add it yourself to the path, download the libsvm library for MATLAB from [here](http://www.csie.ntu.edu.tw/~cjlin/cgi-bin/libsvm.cgi?+http://www.csie.ntu.edu.tw/~cjlin/libsvm+zip), unzip the file and add the folder containing .mex files to path

        addpath(<path_to_libsvm>\libsvm-3.24\windows)

    `<path_to_libsvm>` is the absolute path to the folder to which Libsvm library was downloaded

# Running the LFP decoding pipeline

The main script for lfp decoding is **`lfp_decode_main.m`**. Here you should specify the settings files for running the decoding. This can be done using the following variables : 

* `cfg_folderpath` : path to the folder containing the settings file
* `settings_filenames`: filenames of the settings files. You can either specify a cell array containing multiple filenames which are present inside the `cfg_folderpath` or specify a string '*.m' to read all the settings files in the `cfg_folderpath`. 

The main script will loop through all the specified settings file and run the lfp decoding analysis for each of them. To see how to create a setting file, please see the next section. 

# Creating a settings file

This section explains the settings to be configured for running the LFP decoding. All settings which can be configured are saved inside a structure called `lfp_decode_cfg` which is set by the function **lfp_tfa_decode_define_settings.m**. An example settings file can be found in 