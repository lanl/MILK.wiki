To follow this tutorial you will need to install MILK according to LINK HERE.

# Setup the folder
* Create a working directory to run the analysis in. 
* Download the files to a sub folder (.e.g /working directory/data) 
* In a terminal activate the MILK conda environment and navigate to the working directory.

# Input json setup
There are three input sets defined milk.json, hippo.json, and dataset.json.

* milk.json: is a set of input options that are used to initialize the MILK editor and maudText objects. These options can be overwritten as needed during python scripting. It's advantageous to define one milk.json for setting up the data and one for the Rietveld analysis. The description of these variables is given in-line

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

* dataset.json: is a set of input options that are defined by the user for wrangling data and getting diffraction data into a database format MILK can work with. The following set of options is sufficient for this HIPPO dataset and utilizes MILK's data preparation scheme. We'll leverage that our hippo data all has three rotations and data was taken sequentially. More complicated dataset handling needs further scripting and other parameters can be added to this json without issue.
```json   
    "data_group_size": 3,                   #The number of rotations to group 
    "data_dir": "data/",                    #The relative path to the data
    "data_ext": ".gda",                     #The extension of the data
    "template_name": "3_rotation.par"       #The template file to copy data into
```

* hippo.json: Hippo has several detectors and with sample rotations there is a lot of data. The following variablts are defined for the three rotations in your dataset

```json
{
    "omega_meas": [0.0,67.5,90.0],                            # Omega measurement rotations (i.e robot rotations)
    "chi_meas": [0.0,0.0,0.0],                                # Chi measurement rotations
    "phi_meas": [0.0,0.0,0.0],                                # Phi measurement rotations
    "rot_names": ["Omega 0.0","Omega 67.5","Omega 90.0"],     # rotation names (from detector names in MAUD)
    
    "omega_samp": 0.0,                                        # Omega sample rotations
    "chi_samp": -90.0,                                        # Chi sample rotations
    "phi_samp": 0.0,                                          # Phi sample rotations
    
    "detectors": [144,90,39,120,60],                          # HIPPO detector ring angles
    "banks": [[0,8],[8,18],[18,30],[30,38],[38,45]],          # List of banks associated with each ring
    "banks_remove": [14,21,36,45],                            # Banks that should be excluded during analysis (no or bad data, etc..)
    "dspacing": [[0.5,3],[0.5,3],[0.5,3],[0.5,3],[0.5,3]]     # D-spacing range to use for each detector ring
    
}
```

# Building the MILK database
To build the database run build_database.py. In this python script we load the two jsons milk.json and dataset.json. We first format the list of .gda files in the data directory into a (unique sample) X (rotations) numpy array. This is passed into a MILK help class called generate group.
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
    dataset = MILK.load_json('dataset.json')
    config = MILK.load_json('milk.json')

    # Format input into a analysis X rotation numpy array
    data_files = get_data(dataset["data_dir"], dataset["data_ext"])
    data_files = group_data(data_files, dataset["data_group_size"])

    # Use generateGroup class to build the dataset and setup the parameter file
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
data/ run000 3_rotation.par Initial.par 36014.gda 36015.gda 36016.gda 
data/ run001 3_rotation.par Initial.par 36017.gda 36018.gda 36019.gda 
data/ run002 3_rotation.par Initial.par 36026.gda 36027.gda 36028.gda 
```
The line `group.prepareData()` copies the data to the run folder and by default attempts to replace the name reference to data in the MAUD parameter file. 