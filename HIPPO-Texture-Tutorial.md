To follow this tutorial you will need to install MILK according to LINK HERE.

# Setup the folder
* Create a working directory to run the analysis in. 
* Download the files to a sub folder (.e.g /working directory/data) 
* In a terminal activate the MILK conda environment and navigate to the working directory.

# Input setup
There are two input sets defined in milk.json and dataset.json.

* milk.json: is a set of input options that are used to initialize the MILK editor and maudText objects. These options can be overwritten as needed during analysis. The description of these variables is given in-line

```json
    "folders": {                                            
        "work_dir": "",                                   #Work directory (empty string unless different from this file)
        "run_dirs": "run(wild)",                          #Run directory defined with a wild key 
        "sub_dir": "",                                    #Sub directory to the Run directory (empty string unless needed)
        "wild": [],                                       #Wild is a list of run numbers to be used during the analysis
        "wild_range": [[0,2]]                             #Wild_range is a list of list of wilds to generate (e.g. [[0,2]] gives wild=[0,1,2] 
    },
    "compute": {
        "maud_path": "",                                  #The MAUD application folder if different from the $MAUD_PATH variable
        "n_maud": 1,                                      #The number of parallel MAUD instances to allow
        "clean_old_step_data": false,                     #Removes step data higher than the current step
        "cur_step": 1,                                    #The current step number
        "log_consol": false                               #Dumps the output on the console to a log file
    },
    "ins": {
        "riet_analysis_file": "Initial.par",                            #Input file to Rietveld analysis
        "riet_analysis_fileToSave": "Analysis.par",                     #Output file to Rietveld analysis
        "section_title": "Steel_test_data",                             #Title given to Rietveld analysis
        "analysis_iteration_number": 4,                                 #Number of Rietveld iterations
        "LCLS2_detector_config_file": "",                               #LCLS2 detector file
        "LCLS2_Cspad0_original_image": "",                              #LCLS2 CSPAD bright field image
        "LCLS2_Cspad0_dark_image": "",                                  #LCLS2 CSPAD dark field image
        "output_plot2D_filename": "plot_",                              #Prefix for 2D diffraction plot
        "output_summed_data_filename": "all_spectra",                   #Prefix for raw data export
        "maud_output_plot_filename": "plot1d_",                         #Prefix for summed 1D diffraction plot
        "output_PF_filename": "PF_",                                    #Prefix for pole figure output
        "output_PF": "p0 0 0 1 0 1 1 1 1 1",                            #Polefigures to output
        "append_simple_result_to": "simple_results.txt",                #MAUD batch simple results filename
        "append_result_to": "results.txt",                              #MAUD batch custom results filename
        "import_phase": ["cif/steel_alpha.cif","cif/steel_gamma.cif"],  #Phases to import (Note: need to generate with MAUD!)
        "ins_file_name": "MAUDText.ins",                                #Name of MAUD text file for batchprocessing
        "maud_remove_all_datafiles": false,                             #Removes all data using MAUD text
        "verbose": 0                                                    #Outputs less (0) or more (>0) information about the ins
    },
    "interface": {
        "verbose": 0                                      #Exports information about changes made by the editor
    }
```


* dataset.json: is a set of input options that are defined by the user for wrangling data and whatever else the user finds useful. 
  * If the MILK data preperation scheme provided in MILK is to be used, the following should be defined in dataset.json:
`    "data_group_size": 3,`
    `"data_dir": "data/",`
    `"data_ext": ".gda",`
    `"template_name": "3_rotation.par"`

