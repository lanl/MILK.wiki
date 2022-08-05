To follow this tutorial you will need to install MILK according to [Installing MILK](https://github.com/lanl/MILK/wiki/Installation).

# Setup the folder 
* Create a working directory to run the analysis in. 
* Download the files to a sub folder (.e.g /working directory/data) 
* In a terminal activate the MILK conda environment and navigate to the working directory.

# The template setup
MILK can be used to setup an analysis from a refined template created manually in the MAUD GUI or from scratch. The [HIPPO Texture Tutorial](https://github.com/lanl/MILK/wiki/HIPPO-Texture-Tutorial) demonstrates the latter, but the former is often a more time efficient method for one off analyses. A template is provided for this example in which a basic Rietveld is done on a Ti6Al4V diffraction pattern taken at the CHESS synchrotron source. The dataset is from a heating cycling in which initially only alpha and steel phases are present. Upon heating the beta phase increases until at the hold temperature no alpha is present. On cooling alpha, beta, and steel phases are present. The pattern containing the three phases at the end of the cycle is chosen for the template and will be the start of the sequential refinement. A sequential refinement often makes sense for temperature histories since the variation is small from sequential diffraction histograms. To shorten the example ~1000 data frames are removed and key phase transitions are included.

The initial refinement added the detector, instrument calibration, phases, texture model, etc... so MILK will only need to handle swapping data, and performing a sequential refinement in which lattice parameters are copied from one analysis to another. The starting pattern fit is:
<img width="994" alt="image" src="https://user-images.githubusercontent.com/7084261/183079566-30450c7a-7999-4c9b-bfc7-c34372154c0a.png">

# Input json setup
There are two input sets defined milk.json and dataset.json.

* milk.json: is a set of input options that are used to initialize the MILK editor and maudText objects. These options can be overwritten as needed during python scripting. The description of these variables is given in-line

```json
    "folders": {                                            
        "work_dir": "",                                   #Work directory (empty string unless different from this file)
        "run_dirs": "run(wild)",                          #Run directory defined with a wild key 
        "sub_dir": "",                                    #Sub directory to the Run directory (empty string unless needed)
        "wild": [],                                       #Wild is a list of run numbers to be used during the analysis
        "wild_range": [[0,27]]                            #Wild_range is a list of list of wilds to generate (e.g. [[0,2]] gives wild=[0,1,2] 
    },
    "compute": {
        "maud_path": "",                                  #The MAUD application folder if different from the $MAUD_PATH variable
        "n_maud": 3,                                      #The number of parallel MAUD instances to allow
        "clean_old_step_data": false,                     #Removes step data higher than the current step
        "cur_step": 1,                                    #The current step number
        "log_consol": false                               #Dumps the output on the console to a log file
    },
    "ins": {
        "riet_analysis_file": "After_setup.par",                            #Input file to Rietveld analysis
        "riet_analysis_fileToSave": "Analysis.par",                     #Output file to Rietveld analysis
        "section_title": "Ti64_test_data",                             #Title given to Rietveld analysis
        "analysis_iteration_number": 4,                                 #Number of Rietveld iterations
        "LCLS2_detector_config_file": "",                               #LCLS2 detector file
        "LCLS2_Cspad0_original_image": "",                              #LCLS2 CSPAD bright field image
        "LCLS2_Cspad0_dark_image": "",                                  #LCLS2 CSPAD dark field image
        "output_plot2D_filename": "plot_",                              #Prefix for 2D diffraction plot
        "output_summed_data_filename": "all_spectra",                   #Prefix for raw data export
        "maud_output_plot_filename": "plot1d_",                         #Prefix for summed 1D diffraction plot
        "output_PF_filename": "PF_",                                    #Prefix for pole figure output
        "output_PF": "",                                                #Polefigures to output
        "append_simple_result_to": "simple_results.txt",                #MAUD batch simple results filename
        "append_result_to": "results.txt",                              #MAUD batch custom results filename
        "import_phase": [],                                             #Phases to import (Note: need to generate with MAUD!)
        "ins_file_name": "MAUDText.ins",                                #Name of MAUD text file for batchprocessing
        "maud_remove_all_datafiles": false,                             #Removes all data using MAUD text
        "verbose": 0                                                    #Outputs less (0) or more (>0) information about the ins
    },
    "interface": {
        "verbose": 0                                      #Exports information about changes made by the editor
    }
```

* dataset.json: is a set of input options that are defined by the user for wrangling data and getting diffraction data into a database format MILK can work with. The following set of options is sufficient for this synchrotron dataset and utilizes MILK's data preparation scheme. More complicated dataset handling needs further scripting and other parameters can be added to this json without issue.
```json
    "2theta": [3.4,11.1],                   #2theta data range to consider
    "data_dir": "data/",                    #The relative path to the data
    "data_ext": ".chi",                     #The extension of the data (used when searching for data)
    "data_group_size": 1,                   #The number of rotations to group 
    "template_name": "template.par"         #The template file to copy data into
```


# Building the MILK database
To build the database run 1_build_database.py. In this python script we load the two jsons milk.json and dataset.json. We first format the list of .chi files in the data directory into a (unique sample) X (rotations) numpy array. This is passed into a MILK helper class called generate group.
```python
import MILK
import glob
import numpy as np


def get_data(data_path, ext):
    """Walk the data directory looking for files with the data ext."""
    files = list(set(glob.glob(data_path+'*'+ext)))
    return [file.replace(data_path, "") for file in files]


def group_data(data_files, groupsz):
    """Group data by group size assuming increasing run number."""
    data_files.sort()
    return np.reshape(data_files, (-1, groupsz))


if __name__ == '__main__':

    # import config files
    #===================================================#
    dataset = MILK.load_json('dataset.json')
    config = MILK.load_json('milk.json')

    # Format input into an (analysis x rotation) numpy array
    #===================================================#
    data_files = get_data(dataset["data_dir"], dataset["data_ext"])
    data_files = group_data(data_files, dataset["data_group_size"])

    # Use generateGroup class to build the dataset and setup the parameter file
    #===================================================#
    group = MILK.generateGroup.group()
    group.parseConfig(
        config,
        dataset,
        data_fnames=data_files,
        ifile=dataset["template_name"],
        ofile=config["ins"]["riet_analysis_file"])
    group.writeDataset()
    group.prepareData()
```
The line `group.writeDataset()` outputs an editable groupDataset.txt file which has data directory, proposed run directory, the template and input MAUD parameter file and the datasets that should be grouped together. 
```
DataDir RunDir template.par output.par dataset1 dataset2 datasets3...
data/ run000 template.par After_setup.par PWDR_ff_004329_sum_norm_dc_0_tif_A352_fxye_Bank_1.chi 
data/ run001 template.par After_setup.par PWDR_ff_004331_sum_norm_dc_0_tif_A352_fxye_Bank_1.chi  
~
data/ run027 template.par After_setup.par PWDR_ff_004768_sum_norm_dc_0_tif_A352_fxye_Bank_1.chi 
```
The line `group.prepareData()` copies the data to the run folder and by default attempts to replace the name reference to data in the MAUD parameter file. 

Your MILK analysis folder should now have data in "runXXX" folders and the data names should be changed out in After_setup.par. 
<img width="475" alt="image" src="https://user-images.githubusercontent.com/7084261/183084386-8862efff-8337-407c-986c-7d4408565a9a.png">


# The Rietveld analysis
Run the 2_analysis.py script. This should take 5-10 minutes. In this script a sequence of refinements are specified that improve the fit quality. The sequence of refinements should be familiar from manually doing Rietveld analysis in MAUD i.e before refinements we initialize parameters to good estimates. To do this in an automated way we use the principle that the change in peak position is not too substantial.

