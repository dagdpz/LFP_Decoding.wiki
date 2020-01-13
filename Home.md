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

Example:

        

The main script will loop through all the specified settings file and run the lfp decoding analysis for each of them. To see how to create a setting file, please see the next section. 

# Creating a settings file

This section explains the settings to be configured for running the LFP decoding. All settings which can be configured are saved inside a structure called `lfp_decode_cfg` which is set by the function **lfp_tfa_decode_define_settings.m**. An example settings file can be found [here](https://github.com/dagdpz/LFP_Decoding/blob/master/settings/lfp_decoding_settings_example.m)

## Settings for data folders

***

**lfp_decode_cfg.results_folder** - absolute path to the folder where the results of decoding should be stored. 

Example:
        
        lfp_decode_cfg.results_folder = 'Y:\Personal\Sarath\Results\LFP_Decoding_Results';

***

**`lfp_decode_cfg.version`** - a version to be defined for the decoding. This can be a user defined string to indicate the version of the decoding. The analysis results will be stored in different folders for different versions. Therefore, if same settings has to be applied for two analyses, a different value can be set as `lfp_decode_cfg.version`. 

Example: 
        
        lfp_decode_cfg.version = 'LFP_decoding_MIPR_Instr_Control_IH_ISvsCS';

The results of the analyses will be stored under a sub folder `[lfp_decode_cfg.results_folder/lfp_decode_cfg.version]`. For example, if 
`lfp_decode_cfg.results_folder = 'Y:\Personal\Sarath\Results\LFP_Decoding_Results'` and 
`lfp_decode_cfg.version = 'LFP_decoding_MIPR_Instr_Control_IH_ISvsCS'` then results will be stored under `'Y:\Personal\Sarath\Results\LFP_Decoding_Results\LFP_decoding_MIPR_Instr_Control_IH_ISvsCS'`

***

**`lfp_decode_cfg.info_filepath`** - absolute path to the sorted neurons excel file, from which information about sessions and individual sites can be obtained (for future use, ignore now)

Example: 
        
        lfp_decode_cfg.info_filepath = 'Y:\Projects\PPC_pulv_body_signals\ephys\MIP_inactivation_20190314\Mag_sorted_neurons.xls';

***

**`lfp_decode_cfg.use_datasets`** - dataset to be used for analysis, see entry **Set** in the sorted neurons excel file
 only those sessions belonging to **Set** = `ecg_bna_cfg.use_datasets` will be used for analysis (for future use, ignore now)

Example:
        
        lfp_decode_cfg.use_datasets = [31];

***

**`lfp_decode_cfg.session_info`** - info about sessions to be analysed
should be a 1 x N struct, N = number of sessions to analyse. Each struct element the struct should contain the following fields:

* Monkey:             name of monkey (string)
* Date:               recording date (string of format YYYYMMDD)
* Input:              absolute path to the file(s) containing LFP data for the session (This file should be the one created by the pre-processing pipeline whose name is sites_XXX.mat where XXX is the session name). If more than one file is specified, it should be written as a cell array. 
* Preinj_blocks:      Blocks to be considered for pre-injection, should be integer or array of integers
* Postinj_blocks:     Blocks to be considered for post-injection, should be integer or array of integers
   * integer - only one block (whose block number is specified by the given integer) is considered for post-injection
   * integer array - all blocks from integer array are considered as post-injection

Example:

        lfp_decode_cfg.session_info(1) = ...
    struct('Monkey',        'Lin', ...
           'Date',          '20170622', ...
           'Input',         'Y:\Projects\PPC_pulv_eye_hand\ephys\MIP_dPul_inj_working_post_sfn\sites_Linus_20170622.mat', ...
           'Preinj_blocks',  0, ...
           'Postinj_blocks', 'allbutfirst', ...
           'sites_idx',      []);
            
***