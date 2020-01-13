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

**`lfp_decode_cfg.process_LFP`** - whether to calculate the LFP time frequency spectrograms and noise trial detection. If the time frequency spectrograms for the given sessions were already calculated, it can be reused by setting 'lfp_decode_cfg.proc_lfp_folder' as the folder where the results are stored. In this case, set this variable to false. If this variable is set to false, but the LFP time frequency spectrograms are not available in the specified folder in 'lfp_decode_cfg.proc_lfp_folder', the time frequency spectrograms will be calculated and stored in  lfp_decode_cfg.results_folder.  If the time frequency spectrograms should be computed newly, set this variable to true. 

Examples (use any one):
        
        lfp_decode_cfg.process_LFP = false; %do not compute time frequency histograms, noise detection and baseline power calculation
        lfp_decode_cfg.process_LFP = true; %compute time frequency histograms, noise detection and baseline power calculation

***

**`lfp_decode_cfg.proc_lfp_folder`** - folder where the results of LFP time frequency spectrograms are stored. This need to be filled in if `lfp_decode_cfg.process_LFP = false`. 

Example: 
        
        lfp_decode_cfg.proc_lfp_folder = [];
        if ~lfp_decode_cfg.process_LFP
            lfp_decode_cfg.proc_lfp_folder = ...
                'Y:\Personal\Sarath\Results\LFP_TFA_Results\Linus_inactivation\Processed LFP';
        end

***

**`lfp_decode_cfg.read_decode_LFP`** - whether to read the LFP data for decoding from the processed LFP data. If LFP data has already been read and saved for the given sessions in `lfp_decode_cfg.session_info` (see below) and settings in `lfp_decode_cfg.compare` (see below), this variable can be set to false and the file containing the LFP data for decoding can be specified in `lfp_decode_cfg.decode_lfp_file` (see next setting variable)

Examples (use any one):
        
        lfp_decode_cfg.read_decode_LFP = false; %Read the LFP data to be decoded from lfp_decode_cfg.proc_lfp_folder
        lfp_decode_cfg.read_decode_LFP = true; %Reuse the data in lfp_decode_cfg.decode_lfp_file for decoding

***

**`lfp_decode_cfg.session_info`** - info about sessions to be analysed
should be a 1 x N struct, N = number of sessions to analyse. Each struct element the struct should contain the following fields:

* Monkey:             name of monkey (string)
* Date:               recording date (string of format YYYYMMDD)
* Input:              absolute path to the file(s) containing LFP data for the session (This file should be the one created by the pre-processing pipeline whose name is sites_XXX.mat where XXX is the session name). If more than one file is specified, it should be written as a cell array. 
* Preinj_blocks:      Blocks to be considered for pre-injection, should be integer or array of integers
* Postinj_blocks:     Blocks to be considered for post-injection, should be integer or array of integers
   * 'all' - all post-injection blocks will be combined
   * 'allbutfirst' - all blocks from the second post-injection block will be combined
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

## Settings for lfp decoding

**lfp_decode_cfg.decode.classes** - specify the classes to decode. This should be a struct specifying the classes to be decoded. A class could be a combination of recorded area (target), control/inactivation, instructed/choice, reach hand and reach space (or hand-space label). Each class to be decoded should be specified as one element of the struct array and may contain the following fields:
* target: the area from where LFP is recorded - this could be a string representing the target area. 
* perturbation: whether to consider control or inactivation trials for this class. Set to 1 for inactivation and 0 for control. 
* choice_trial: whether to consider choice or instructed trials for this class. Set to 1 for choice and 0 for instructed. 
* reach_hand: which reach hand to be considered for this class. Could be 'R' for right hand, 'L' for left hand and 'any' for any hand (i.e., ignore hand)
* reach_space: which reach space to be considered for this class. Could be 'R' for right space, 'L' for left space and 'any' for any space (i.e., ignore space)
* hs_label: which hand-space label to be considered for this class. Could be 'IH IS'. 'IH CS', 'CH IS', 'CH CS' or 'any' ('any' to ignore hand-space label)

Example:

    cl = 0;

    cl = cl + 1;
    lfp_decode_cfg.decode.classes(cl).target = 'MIP_R';
    lfp_decode_cfg.decode.classes(cl).perturbation = 0;
    lfp_decode_cfg.decode.classes(cl).choice_trial = 0;
    lfp_decode_cfg.decode.classes(cl).hs_label = 'IH IS';
    lfp_decode_cfg.decode.classes(cl).label = 'Instr control IHIS';

    cl = cl + 1;
    lfp_decode_cfg.decode.classes(cl).target = 'MIP_R';
    lfp_decode_cfg.decode.classes(cl).perturbation = 0;
    lfp_decode_cfg.decode.classes(cl).choice_trial = 0;
    lfp_decode_cfg.decode.classes(cl).hs_label = 'IH CS';
    lfp_decode_cfg.decode.classes(cl).label = 'Instr control IHCS';

    % To add more classes to decode, increment cl by 1, and add a new element
    % into the struct array with the required fields. 
    % For example: 
    %     cl = cl + 1;
    %     lfp_decode_cfg.decode.classes(cl).target = 'MIP_L';
    %     lfp_decode_cfg.decode.classes(cl).perturbation = 0;
    %     lfp_decode_cfg.decode.classes(cl).choice_trial = 0;
    %     lfp_decode_cfg.decode.classes(cl).reach_space = 'R';
    %     lfp_decode_cfg.decode.classes(cl).label = 'MIP_L Instr control RS';

***

**lfp_decode_cfg.decode.timebin_lfp** - flag indicating whether to bin the raw LFP in time domain. Set to true for time binning the raw LFP. 

Example:

        lfp_decode_cfg.decode.timebin_lfp = true;

***

**`lfp_decode_cfg.decode.nsamples_lfp_tbin`** - Number of raw LFP samples to be included in a bin. This has to be set if you selected lfp_decode_cfg.decode.timebin_lfp = true. This field specifies how many timestamps of raw LFP should be included in a bin. A bin will be created by taking the average of all timepoints within a bin and will be assigned a timestamp same as the middle timestamp of the bin. 

Example:

    lfp_decode_cfg.decode.nsamples_lfp_tbin = 1;
    if lfp_decode_cfg.decode.timebin_lfp
        lfp_decode_cfg.decode.nsamples_lfp_tbin = 50; % 1 bin = 50 raw lfp samples
    end

***

**lfp_decode_cfg.decode.timebin_lfp_tfs** - flag indicating whether to bin the LFP time frequency spectrograms in time domain. Set to true for time binning the LFP TFS. 

Example:

        lfp_decode_cfg.decode.timebin_lfp_tfs = true;

***

**lfp_decode_cfg.decode.nsamples_tfs_tbin** - If lfp_decode_cfg.decode.freqbin_lfp_tfs is set to true, this requires the field lfp_decode_cfg.decode.nsamples_tfs_fbin which specifies how many timesteps of LFP TFS should be included in a bin. A bin will be created by taking the average of LFP power of all timesteps within a bin at each frequency and will be assigned a timestamp same as the middle frequency of the bin.

Example:

    lfp_decode_cfg.decode.nsamples_tfs_tbin = 1;
    if lfp_decode_cfg.decode.timebin_lfp_tfs
        lfp_decode_cfg.decode.nsamples_tfs_tbin = 1;
    end

***

**lfp_decode_cfg.decode.freqbin_lfp_tfs** - Flag indicating whether to bin the lfp tfs in frequency domain. Set to true for binning the LFP TFS in frequency domain. 

Example:

    lfp_decode_cfg.decode.freqbin_lfp_tfs = true;

***

**lfp_decode_cfg.decode.nsamples_tfs_fbin** - % If lfp_decode_cfg.decode.freqbin_lfp_tfs is set to true, this requires the field lfp_decode_cfg.decode.nsamples_tfs_fbin which specifies how many frequencies of LFP TFS should be included in a bin. A bin will be created by taking the average of LFP power of all frequencies within a bin at each time point and will be assigned a frequency same as the middle frequency of the bin.

Example:

    lfp_decode_cfg.decode.nsamples_tfs_fbin = 1;
    if lfp_decode_cfg.decode.freqbin_lfp_tfs
        lfp_decode_cfg.decode.nsamples_tfs_fbin = 1;
    end

***

**lfp_decode_cfg.decode.n_cvfolds** - how many folds of cross-validation should be performed. At each fold, half of the trials are randomly selected as train and the other half as test. Both test and train contain approximately same number of trails from each of the classes being decoded. 

Example:

    lfp_decode_cfg.decode.n_cvfolds = 10;

***

**lfp_decode_cfg.decode.window_type**  - type of window to be considered for acquiring the LFP data for decoding at a timepoint. This can be either 'moving' or 'growing'
* 'moving' - At each time bin LFP data from a sliding window containing `lfp_decode_cfg.decode.n_tbins_wnd` bins will be considered. This will consist of the current time bin as well as `lfp_decode_cfg.decode.n_tbins_wnd - 1` previous time bins. At each slide, the window moves by one time bin. 
* 'growing' - At each time bin, LFP data from all the previous and current time bin will be considered for decoding. 

Example:

    lfp_decode_cfg.decode.window_type = 'moving';

***

**lfp_decode_cfg.decode.n_tbins_wnd** - number of timebins to be considered in the window if the window type is moving. Each trail will be divided into moving windows of specified length (in time bins) and each window forms a sample. In case of LFP TFS, each window contains (nfreq*n_tbins_wnd) values in each window and each of them forms a feature. The moving window moves by one timebin. 

Example:

    lfp_decode_cfg.decode.n_tbins_wnd = 5; % one window = 5 time bins

***

## Setting for analysis

***

**lfp_decode_cfg.analyses** - which type of LFP data should be used for decoding. This should be a cell array indicating the types of data to be used. Currently supported data are the 'lfp_tfs' and 'raw_lfp'. 

* 'lfp_tfs'  - LFP time frequency spectrogram for given  classes and time windows are used as input data for decoding
* 'raw_lfp' - Raw LFP for given  classes and time windows are used as input data for decoding

Example (use any one): 

    lfp_decode_cfg.analyses = {'lfp_tfs'};
    lfp_decode_cfg.analyses = {'raw_lfp'};
    lfp_decode_cfg.analyses = {'lfp_tfs', 'raw_lfp'};

*** 
**`lfp_decode_cfg.ref_hemisphere`** - reference hemisphere for hand-space labelling. This field can take values 'R' (for right hemisphere) or 'L' (for left hemisphere). `lfp_decode_cfg.ref_hemisphere` is used for labeling contra- and ipsi- hand and space. This field is not used in analysis for now, but kept for compatibility with the LFP pipeline. Please see LFP analysis pipeline wiki for more information on this setting and how it is used in LFP analysis. 

Example:

        lfp_decode_cfg.ref_hemisphere = 'R'; 

***
**`lfp_decode_cfg.random_seed`** - random seed for random number generator for reproducibility (for future use)

Example:

        lfp_decode_cfg.random_seed = rng; %random number generator used to set random seed

***

**`lfp_decode_cfg.analyse_states`** - define the time windows arounds the state onsets from where LFP data has to be used for decoding

  This field must be a Nx4 cell array, N = number of windows to analyse. Each row corresponds to one state and contain 
  following elements

  * ID of state around whose onset the window is referenced, see lfp_tfa_global_states, Example:  lfp_tfa_states.CUE_ON
  * Name of the reference state (window) - string (used for labeling purposes in plots) eg: 'Cue'
  * Start time offset - offset in seconds from reference state onset for the start of time window. i.e., start time = 
    Reference state onset time + Start time offset
  * End time offset - offset in seconds from ref. state onset for end of time window. i.e., end time = Ref. state onset 
    time + end time offset

  Example usage: 

        lfp_decode_cfg.analyse_states = {lfp_tfa_states.CUE_ON,    'Cue',      -0.5,   0.9; ...
                                      lfp_tfa_states.REA_INI,   'Reach',    -0.4,   0.5};

***

### Settings for trial conditions

Note: By condition, we mean a combination of choice/instruscted, pre/post-injection, type and effector, reach hand, and reach space

***

**`lfp_decode_cfg.compare.types`** - trial types to be included in the analysis
 This field should be a vector of integers specifying the types to be analysed. 
 Entries should be same as one of the values available in the 'type' field in the input LFP data
 
Examples (use any one): 
   
       lfp_decode_cfg.compare.types = [4]; % only analyse trials with type = 4
       lfp_decode_cfg.compare.types = [4, 2]; % analyse trials with type = 4 and type = 2 separately
       lfp_decode_cfg.compare.types = inf; % Ignore trial type (trials with any type value are combined)

***

**`lfp_decode_cfg.compare.effectors`** - effectors to be included in the analysis
 This field should be a vector of integers specifying the effectors to be included in analysis. 
 Entries should be same as one of the type specified in the 'effector' field in the input LFP data
 
 Examples (use any one): 
 
        lfp_decode_cfg.compare.effectors = [4]; % analyse only trials with effector = 4 
        lfp_decode_cfg.compare.effectors = [4, 6]; % analyse trials with effector = 4 and effector = 6 separately  
        lfp_decode_cfg.compare.effectors = inf; % Ignore effector (trials with any effector value are combined)

***

**`lfp_decode_cfg.compare.choice_trials`** - which type of choice trials are to be included in the analysis

Examples (use any one):

        lfp_decode_cfg.compare.choice_trials = 0;  % analyse only instructed trials
        lfp_decode_cfg.compare.choice_trials = 1;  %analyse only choice trials
        lfp_decode_cfg.compare.choice_trials = [0, 1]; %analyse choice and instructed trials separately
        lfp_decode_cfg.compare.choice_trials = inf; %ignore choice (both choice and instructed trials are combined)

***

**`lfp_decode_cfg.compare.reach_hands`** - reach hands to be included for analysis. This field can contain only values 'R', 'L' or 'any'. 

Examples (use any one): 

        lfp_decode_cfg.compare.reach_hands = {'L'}; %include only those trials in which reach hand is left  
        lfp_decode_cfg.compare.reach_hands = {'R'}; %include only those trials in which reach hand is right
        lfp_decode_cfg.compare.reach_hands = {'L', 'R'}; %analyse the trials in which reach hand is left and right separately
        lfp_decode_cfg.compare.reach_hands = {'any'}; %ignore hand label (trial with any hand label is combined)

***

**`lfp_decode_cfg.compare.reach_spaces`** - reach space to be included for analysis. This field should be inf or a cell array that contain only values 'R', 'L', or 'any'.

 Examples:
 
        lfp_decode_cfg.compare.reach_spaces = {'L'}; %include only those trials in which acquired target is on left  
        lfp_decode_cfg.compare.reach_spaces = {'R'}; %include only those trials in which acquired target is on right  
        lfp_decode_cfg.compare.reach_spaces = {'L', 'R'}; %analyse the trials in which acquired target is on left and on right separately 
        lfp_decode_cfg.compare.reach_spaces = {'any'}; %ignore space label (trial with any acquired target position is combined)

***

**`lfp_decode_cfg.compare.exclude_handspace`** - hand space combinations to be excluded from analysis. This field should be a cell array with each element containing the hand and space label to be excluded. If no hand-space conditions are to be excluded, leave empty

 Examples (use any one):

        lfp_decode_cfg.compare.exclude_handspace = {'LR', 'RL'}; %exclude left hand right space and right hand left space trials
        lfp_decode_cfg.compare.exclude_handspace = {'LL', 'RR'}; %exclude left hand left space and right hand right space trials
        lfp_decode_cfg.compare.exclude_handspace = {'RL', 'RR'}; %exclude right hand left space and right hand right space trials
        lfp_decode_cfg.compare.exclude_handspace = {}; %no hand-space labels excluded from analysis

***

**`lfp_decode_cfg.compare.perturbations`** - perturbations to be included in the analysis. This field should be inf, 0, 1 or [0, 1]

 Examples (use any one):

        lfp_decode_cfg.compare.perturbations = 0; % analyse only pre-injection trials
        lfp_decode_cfg.compare.perturbations = 1; % analyse only post-injection trials
        lfp_decode_cfg.compare.perturbations = [0, 1]; % consider the pre-injection and post-injection trials separately
        lfp_decode_cfg.compare.perturbations = inf; % combine the trials with any perturbation value 

***

## Settings for power spectrogram calculations, noise rejection, and baseline calculation

If ´lfp_decode_cfg.process_LFP´ is true, following fields are required for the calculation of power spectrograms, noise detection and baseline calculation

* lfp_decode_cfg.tfr.method
* lfp_decode_cfg.tfr.foi
* lfp_decode_cfg.tfr.timestep
* lfp_decode_cfg.tfr.width
* lfp_decode_cfg.tfr.taper
* lfp_decode_cfg.tfr.tapsmofrq
* lfp_decode_cfg.tfr.t_ftimwin

* lfp_decode_cfg.noise.detect
* lfp_decode_cfg.noise.methods
* lfp_decode_cfg.noise.amp_thr
* lfp_decode_cfg.noise.amp_N
* lfp_decode_cfg.noise.std_thr
* lfp_decode_cfg.noise.diff_thr
* lfp_decode_cfg.noise.diff_N
* lfp_decode_cfg.noise.pow_thr
* lfp_decode_cfg.noise.plottrials

* lfp_decode_cfg.baseline_ref_state
* lfp_decode_cfg.baseline_ref_period
* lfp_decode_cfg.baseline_perturbation
* lfp_decode_cfg.baseline_use_choice_trial
* lfp_decode_cfg.baseline_method

* lfp_decode_cfg.trialinfo.start_state
* lfp_decode_cfg.trialinfo.ref_tstart
* lfp_decode_cfg.trialinfo.end_state
* lfp_decode_cfg.trialinfo.ref_tend

The information about these settings can be found on [LFP time frequency analysis wiki](https://github.com/dagdpz/LFP_timefrequency_analysis/wiki)