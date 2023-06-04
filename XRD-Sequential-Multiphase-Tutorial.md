# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples -e 3`

This will copy the folder "sequential_refinement" into your working directory. Inside, there is data folder containing all the powder .chi files. Note that due to the way MILK is installed, scripts inside the MILK/bin folder does not need ".py" in the call to be recognized. But in instances where a local python script is needed, we will see the use of the full command `python script.py`.

# The template setup
MILK can be used to setup an analysis from a refined template created manually in the MAUD GUI or from scratch. The [HIPPO Texture Tutorial](https://github.com/lanl/MILK/wiki/HIPPO-Texture-Tutorial) demonstrates the latter, but the former is often a more time efficient method for one off analyses. A template is provided in this example where a basic Rietveld is done on a Ti6Al4V diffraction pattern taken at the CHESS synchrotron source. The dataset is from a cyclic heating process in which initially only alpha and steel phases are present. During heating, the beta phase increases until at the hold temperature no alpha is present. On cooling, alpha, beta, and steel phases re-appear. The pattern containing the three phases at the end of the cycle is chosen for the template and will be the start of the sequential refinement. A sequential refinement often makes sense for temperature histories since the variation is small from sequential diffraction histograms. To shorten the example, ~1000 data frames are removed and key phase transitions are included.

The initial refinement added the detector, instrument calibration, phases, texture model, etc... so MILK will only need to handle swapping data, and performing a sequential refinement in which lattice parameters are copied from one analysis to another. The starting pattern fit is:
<img width="994" alt="image" src="https://user-images.githubusercontent.com/7084261/183079566-30450c7a-7999-4c9b-bfc7-c34372154c0a.png">

# Input json setup
There are two input sets defined milk.json and dataset.json.

* milk.json: is a set of input options that are used to initialize the MILK editor and maudText objects. These options can be overwritten as needed during python scripting. The description of these variables is given in-line

```json
    "folders": {                                            
        "work_dir": "",                                   # Work directory (empty string unless different from this file)
        "run_dirs": "run(wild)",                          # Run directory defined with a wild key 
        "sub_dir": "",                                    # Sub directory to the Run directory (empty string unless needed)
        "wild": [],                                       # Wild is a list of run numbers to be used during the analysis
        "wild_range": [[0,27]]                            #  Wild_range is a list of list of wilds to generate (e.g. [[0,2]] gives wild=[0,1,2] 
    },
    "compute": {
        "maud_path": "",                                  # The MAUD application folder if different from the $MAUD_PATH variable
        "n_maud": 8,                                      # The number of parallel MAUD instances to allow
        "java_opt": "mx8G",                               # Java options
        "clean_old_step_data": false,                     # Removes step data higher than the current step
        "cur_step": 1,                                    # The current step number
        "log_consol": false                               # Dumps the output on the console to a log file
    },
    "ins": {
        "riet_analysis_file": "After_setup.par",            # Input file to Rietveld analysis
        "riet_analysis_fileToSave": "Analysis.par",         # Output file to Rietveld analysis
        "section_title": "Ti64_test_data",                  # Title given to Rietveld analysis
        "analysis_iteration_number": 4,                     # Number of Rietveld iterations
        "LCLS2_detector_config_file": "",                   # LCLS2 detector file
        "LCLS2_Cspad0_original_image": "",                  # LCLS2 CSPAD bright field image
        "LCLS2_Cspad0_dark_image": "",                      # LCLS2 CSPAD dark field image
        "output_plot2D_filename": "plot_",                  # Prefix for 2D diffraction plot
        "output_summed_data_filename": "all_spectra",       # Prefix for raw data export
        "maud_output_plot_filename": "plot1d_",             # Prefix for summed 1D diffraction plot
        "output_PF_filename": "PF_",                        # Prefix for pole figure output
        "output_PF": "",                                    # Polefigures to output
        "append_simple_result_to": "simple_results.txt",    # MAUD batch simple results filename
        "append_result_to": "results.txt",                  # MAUD batch custom results filename
        "import_phase": [],                                 # Phases to import (Note: need to generate with MAUD!)
        "ins_file_name": "MAUDText.ins",                    # Name of MAUD text file for batchprocessing
        "maud_remove_all_datafiles": false,                 # Removes all data using MAUD text
        "verbose": 0                                        # Outputs less (0) or more (>0) information about the ins
    },
    "interface": {
        "verbose": 0                                      # Exports information about changes made by the editor
    }
```

* dataset.json: is a set of input options that are defined by the user for wrangling data and getting diffraction data into a database format MILK can work with. The following set of options is sufficient for this synchrotron dataset and utilizes MILK's data preparation scheme. More complicated dataset handling needs further scripting and other parameters can be added to this json without issue.
```json
    "2theta": [3.4,11.1],                   # 2theta data range to consider
    "data_dir": "data/",                    # The relative path to the data
    "data_ext": ".chi",                     # The extension of the data (used when searching for data)
    "data_group_size": 1,                   # The number of rotations to group 
    "template_name": "template.par"         # The template file to copy data into
```


# Building the MILK database
To build the database run `python 1_build_database.py`. In this python script we load the two jsons milk.json and dataset.json. We first format the list of .chi files in the data directory into a (unique sample) X (rotations) numpy array. This is passed into a MILK helper class called generate group.
```python
from pathlib import Path
import MILK
import numpy as np


def get_data(data_path: str, ext: str) -> list:
    """Walk the data directory looking for files with the data ext."""
    if not Path(data_path).is_dir():
        raise FileNotFoundError(f"Directory {Path(data_path)} was not found.")
    files = Path(data_path).glob(f"*{ext}")
    files = sorted([file.name for file in files])
    if files==[]:
        raise FileNotFoundError(f"Directory /{Path(data_path)} contains no files of *{ext}.")
    else:
        return files

def group_data(data_files: list, groupsz: int) -> list:
    """Group data by group size assuming increasing run number."""
    data_files.sort()
    return np.reshape(data_files, (-1, groupsz))

def user_data(ds: dict, n_run: int, config: dict) -> dict:
    """Add user data from dataset.json to a dataset with n_runs."""
    # metadata
    for key,val in config["meta_data"].items():
        ds[key] = val

    # Add phase parameters to initialize
    for key,vals in config["phase_initialization"].items():
        for i, val in enumerate(vals):
            ds[f"{key}_{i}"] = [val]*n_run
    
    # Validate the dictionary
    for key,val in ds.items():
        assert len(val)==n_run, f"Error: key: {key} has length: {len(val)} but should be length: {n_run}"

    return ds

if __name__ == '__main__':
    # import config files
    #===================================================#
    config_dataset = MILK.load_json('dataset.json')
    config = MILK.load_json('milk.json')

    # Format input into an (analysis x rotation) numpy array
    #===================================================#
    data_files = get_data(config_dataset["data_dir"], config_dataset["data_ext"])
    data_files = group_data(data_files, config_dataset["data_group_size"])

    # Use generateGroup class to build the dataset and setup the parameter file
    #===================================================#
    group = MILK.generateGroup.group()
    group.parseConfig(
        config,
        config_dataset,
        data_fnames=data_files,
        ifile=config_dataset["template_name"],
        ofile=config["ins"]["riet_analysis_file"])
    group.buildDataset()
    group.dataset = user_data(group.dataset, group.nruns, config_dataset)
    group.writeDataset()
    group.prepareData(keep_intensity=False)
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
Run the `python 2_analysis.py` script. This should take ~15 minutes. In this script a sequence of refinements are specified that improve the fit quality. The sequence of refinements should be familiar from manually doing Rietveld analysis in MAUD i.e before refinements we initialize parameters to good estimates. To do this in an automated way we use the principle that the change in peak position is not too substantial between sequentially collected diffraction patterns.

During the analysis you will see on your terminal a summary of the progress including the Rwp, tracked variables, and MAUD's batch simple output. We see after step 1 that all of the data is apparently modeled with the scheme based on the Rwp. The terminal information is also saved for each step in the working directory. 

The simple_results02.txt contains run number, fit quality, phase fractions, lattice parameters, and broadening.
```
+-------------------------+------------+------------+-----------+------------+-----------+------------+--------------------+--------------------+----------------+--------------+------------+-----------+------------+-----------+------------+--------------------+----------------+--------------+------------+-----------+-----------+-----------+------------+--------------------+----------------+--------------+--+
|          Title          |   Rwp(%)   | Phase_Name |  Vol.(%)  |  error(%)  |   Wt.(%)  |  error(%)  | Cell_Par(Angstrom) | Cell_Par(Angstrom) | Size(Angstrom) | Microstrain  | Phase_Name |  Vol.(%)  |  error(%)  |   Wt.(%)  |  error(%)  | Cell_Par(Angstrom) | Size(Angstrom) | Microstrain  | Phase_Name |  Vol.(%)  |  error(%) |   Wt.(%)  |  error(%)  | Cell_Par(Angstrom) | Size(Angstrom) | Microstrain  |  |
+-------------------------+------------+------------+-----------+------------+-----------+------------+--------------------+--------------------+----------------+--------------+------------+-----------+------------+-----------+------------+--------------------+----------------+--------------+------------+-----------+-----------+-----------+------------+--------------------+----------------+--------------+--+
| run000/Ti64_test_data02 | 11.465535  |   alpha    |  82.7632  | 0.6124622  | 75.957466 | 0.56209856 |     2.9305642      |     4.6764164      |    998.8264    | 0.0024957743 |   steel    | 17.236801 | 0.2416946  | 24.042532 | 0.33712462 |     3.5991237      |    999.6199    | 0.0021392328 |    beta    |    0.0    |    0.0    |    0.0    |    0.0     |     3.2768476      |     1000.0     | 0.0029512863 |  |
| run001/Ti64_test_data02 | 11.534829  |   alpha    |  82.73144 | 0.6154787  |  75.91648 | 0.5647789  |     2.9305608      |      4.676414      |    998.8586    | 0.002492945  |   steel    | 17.268564 | 0.24250335 |  24.08352 | 0.33820614 |     3.5990982      |   999.63153    | 0.0021345888 |    beta    |    0.0    |    0.0    |    0.0    |    0.0     |     3.2768476      |     1000.0     | 0.0029512863 |  |
| run002/Ti64_test_data02 | 11.577828  |   alpha    |  82.49794 | 0.61361074 | 75.617485 | 0.5624347  |      2.930561      |      4.676405      |    998.8322    | 0.0024930162 |   steel    |  17.50206 | 0.24283876 | 24.382513 | 0.33830413 |     3.5990632      |    999.6491    | 0.0021089388 |    beta    |    0.0    |    0.0    |    0.0    |    0.0     |     3.2768476      |     1000.0     | 0.0029512863 |  |
| run003/Ti64_test_data02 | 12.082252  |   alpha    |  82.56671 | 0.63500434 | 75.705666 | 0.5822374  |     2.9305642      |     4.6764154      |   998.52216    | 0.0024914988 |   steel    |  17.43329 | 0.25429496 | 24.294336 | 0.3543753  |     3.5990903      |    999.2763    | 0.0021751232 |    beta    |    0.0    |    0.0    |    0.0    |    0.0     |     3.2768476      |     1000.0     | 0.0029512863 |  |
| run004/Ti64_test_data02 | 12.841604  |   alpha    | 70.958206 | 0.8744653  | 70.166504 | 0.8647087  |     2.9544203      |     4.7209783      |   1003.7256    | 0.001391079  |   steel    |  16.92861 | 0.3223919  | 24.929201 | 0.47475678 |     3.6547744      |    999.0581    | 0.002303163  |    beta    | 12.113185 | 5.8805323 |  4.904293 | 2.3808649  |     3.2748718      |    999.8303    | 0.0019080526 |  |
| run005/Ti64_test_data02 | 12.822537  |   alpha    |  69.12178 | 0.7966619  |  68.9848  | 0.7950831  |     2.9548612      |      4.721857      |   1003.84143   | 0.0013586123 |   steel    | 17.076351 | 0.31952736 | 25.382332 | 0.47494626 |     3.6552577      |    999.0645    | 0.0022704643 |    beta    | 13.801868 | 5.7222157 | 5.6328683 | 2.3353715  |     3.2767525      |    999.8449    | 0.001662616  |  |
| run006/Ti64_test_data02 | 12.561159  |   alpha    |  64.42622 | 0.7913809  |  65.9089  | 0.8095934  |     2.9557061      |      4.723617      |   1003.5439    | 0.0013262291 |   steel    | 17.391146 | 0.30987734 |  26.50108 | 0.47219917 |     3.6562514      |    999.2202    | 0.002273316  |    beta    | 18.182632 |  5.460931 |  7.590024 | 2.2795708  |     3.2801707      |    999.8648    | 0.0013292902 |  |
| run007/Ti64_test_data02 | 12.136417  |   alpha    | 59.678658 | 0.7153698  | 63.030373 | 0.7555469  |     2.9563794      |     4.7251077      |   1003.5449    | 0.0012964024 |   steel    | 17.166994 | 0.28718427 | 27.005907 | 0.45177805 |     3.6572483      |    999.0901    | 0.002416681  |    beta    | 23.154348 |  4.846171 |  9.96372  |  2.085392  |     3.2826433      |    999.9676    | 0.0010279568 |  |
| run008/Ti64_test_data02 | 11.8198805 |   alpha    |  58.50522 | 0.6754913  |  61.7125  | 0.71252203 |     2.9570477      |      4.726472      |   1007.9366    | 0.0012905045 |   steel    | 17.938103 | 0.27598014 | 28.176195 | 0.4334946  |     3.6584501      |    996.3871    | 0.0026479966 |    beta    | 23.556679 | 4.2726917 | 10.111303 | 1.8339802  |     3.2848241      |    1000.478    | 7.964519E-4  |  |
| run009/Ti64_test_data02 | 14.443556  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    |  7.116617 | 0.13716933 | 21.982231 | 0.4236968  |     3.6702483      |    558.2715    |  0.00206451  |    beta    | 92.883385 | 1.6143175 |  78.01777 | 1.3559524  |     3.3008091      |   2412.6765    | 0.0013765799 |  |
| run010/Ti64_test_data02 | 14.101942  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    |  7.626932 | 0.15569794 |  23.29419 | 0.47553292 |     3.6704726      |    616.207     | 0.002217612  |    beta    |  92.37307 | 1.6574819 |  76.70581 | 1.3763589  |     3.3011937      |    2095.043    | 0.0013027164 |  |
| run011/Ti64_test_data02 | 12.822209  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    |  9.763992 | 0.17791826 | 28.464918 | 0.5186842  |     3.6702929      |   979.10406    | 0.0027482403 |    beta    |  90.23601 | 1.8297644 |  71.53508 | 1.4505556  |     3.3008509      |   1028.9713    | 3.7314044E-7 |  |
| run012/Ti64_test_data02 | 12.060182  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 13.031514 | 0.21983199 | 35.516495 | 0.59913695 |      3.670034      |   926.10925    | 0.0026898189 |    beta    |  86.96849 | 1.9854265 | 64.483505 |  1.472111  |     3.3001246      |    975.6765    | 2.876194E-6  |  |
| run013/Ti64_test_data02 | 11.746395  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 16.372158 | 0.26537684 | 41.838783 | 0.6781662  |     3.6700342      |   925.35425    | 0.0026643486 |    beta    | 83.627846 | 2.2552886 | 58.161217 | 1.5685005  |     3.2997246      |   920.89417    | 5.343134E-6  |  |
| run014/Ti64_test_data02 | 11.780923  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 14.775169 | 0.23857091 |  38.90193 | 0.6281397  |     3.6698709      |   607.66547    | 0.002146338  |    beta    |  85.22483 | 2.6593585 |  61.09807 | 1.9065062  |      3.299038      |    284.5008    |  2.94791E-4  |  |
| run015/Ti64_test_data02 | 11.733294  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 14.474344 | 0.23173024 | 38.333965 | 0.6137162  |     3.6697996      |    614.8073    | 0.0021741935 |    beta    |  85.52566 | 2.6517382 | 61.666035 | 1.9119664  |     3.2991204      |    285.5932    | 4.8739344E-4 |  |
| run016/Ti64_test_data02 | 11.703559  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 14.424822 | 0.23295125 | 38.241386 | 0.61757284 |     3.6696482      |   648.46747    | 0.0022501964 |    beta    |  85.57518 | 2.9142027 | 61.758614 | 2.1031463  |      3.299081      |   226.37605    | 6.311254E-5  |  |
| run017/Ti64_test_data02 | 11.684481  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 14.427727 | 0.23391782 | 38.248447 |  0.620125  |     3.6697273      |    587.8257    | 0.0020986386 |    beta    |  85.57227 |  2.744048 | 61.751553 | 1.9801885  |     3.2992222      |   235.96092    | 7.637466E-4  |  |
| run018/Ti64_test_data02 | 11.691963  |   alpha    |    0.0    |    0.0     |    0.0    |    0.0     |     2.9534812      |     4.7209306      |     1000.0     | 1.2628998E-5 |   steel    | 14.536664 | 0.2344709  | 38.461613 | 0.62037134 |      3.669574      |    617.8981    | 0.0021569692 |    beta    |  85.46334 | 3.1288433 | 61.538387 | 2.2529423  |      3.299326      |    208.4025    | 4.2528892E-4 |  |
| run019/Ti64_test_data02 | 15.151126  |   alpha    |  60.3113  | 0.8453928  | 61.879795 | 0.8673786  |     2.9538445      |     4.7199936      |   1006.5797    | 6.069423E-4  |   steel    | 19.273762 | 0.36894554 | 29.521778 | 0.5651169  |     3.6510568      |    993.7766    | 0.0029061455 |    beta    | 20.414938 |  4.844028 |  8.598429 | 2.0402231  |      3.27138       |   1000.2678    | 9.615587E-6  |  |
| run020/Ti64_test_data02 | 15.181376  |   alpha    |  58.5785  | 0.8033479  |  61.09481 | 0.8378567  |     2.9538422      |      4.720132      |   1004.2387    | 7.5209927E-4 |   steel    |  18.75138 | 0.3605575  |  29.19738 | 0.5614165  |     3.6510382      |   996.88293    | 0.0029322843 |    beta    | 22.670122 |  4.22442  |  9.707809 |  1.808983  |     3.2712083      |   1000.1212    | 1.6544884E-4 |  |
| run021/Ti64_test_data02 | 15.2515955 |   alpha    |  61.3144  | 0.85647804 | 62.287315 | 0.8700683  |     2.9539695      |      4.719875      |   1006.9681    | 0.0010412416 |   steel    | 19.622948 | 0.37914878 | 29.761936 | 0.57505137 |      3.651034      |   992.37787    | 0.002937467  |    beta    | 19.062654 | 5.1656284 |  7.95075  | 2.1545067  |     3.2712774      |   1000.0834    | 2.1769495E-4 |  |
| run022/Ti64_test_data02 |  15.18494  |   alpha    | 58.491932 | 0.8260887  | 61.030556 |  0.861942  |     2.9538274      |     4.7201447      |   1003.7437    | 5.6528347E-4 |   steel    | 18.761131 | 0.36036775 |  29.2257  | 0.5613734  |     3.6510012      |   996.37823    | 0.0029320018 |    beta    | 22.746935 | 4.2928395 |  9.743744 | 1.8388556  |      3.271325      |   1000.0884    | 8.245755E-5  |  |
| run023/Ti64_test_data02 | 15.123234  |   alpha    |  60.25124 |  0.846639  | 61.766827 | 0.8679357  |      2.953855      |      4.719988      |   1006.34326   | 6.215506E-4  |   steel    | 19.381262 | 0.3680737  |  29.66166 | 0.5633109  |      3.651069      |    993.8813    | 0.0028997806 |    beta    | 20.367496 |  4.829949 |  8.571516 | 2.0326495  |     3.2713618      |   1000.24896   | 1.2108105E-4 |  |
| run024/Ti64_test_data02 |  13.17304  |   alpha    |  63.29763 | 0.54629076 |  67.03311 | 0.57852983 |     2.9306948      |     4.6817646      |   1000.00055   | 1.7151077E-6 |   steel    | 14.435285 | 0.20921046 | 23.181427 | 0.33596823 |     3.6033044      |   999.99994    | 0.0020085133 |    beta    | 22.267084 | 2.0193193 |  9.785459 | 0.88740695 |     3.2337816      |     1000.0     | 0.0029502981 |  |
| run025/Ti64_test_data02 |  13.19723  |   alpha    |  63.20228 | 0.54194176 | 66.885605 | 0.57352525 |      2.930681      |     4.6817327      |   1000.00006   | 1.5974994E-6 |   steel    | 14.544728 | 0.2248233  | 23.341835 | 0.36080346 |      3.603239      |     1000.0     | 0.0020087757 |    beta    | 22.252993 | 2.0235903 |  9.772559 |  0.888674  |      3.233754      |     1000.0     | 0.0029511445 |  |
| run026/Ti64_test_data02 |  13.54237  |   alpha    |  62.69587 | 0.55564874 |  65.96505 | 0.5846222  |      2.930641      |     4.6817303      |   1000.00006   | 6.256023E-7  |   steel    | 15.310748 | 0.23538879 |  24.43216 | 0.37562215 |     3.6030369      |     1000.0     | 0.0020087862 |    beta    | 21.993382 | 2.0707386 |  9.60279  | 0.9041296  |      3.233698      |     1000.0     | 0.002951137  |  |
| run027/Ti64_test_data02 |  13.6566   |   alpha    |  62.85756 | 0.53822047 |  66.05625 | 0.5656094  |     2.9306538      |     4.6817646      |   1000.00006   | 1.4728859E-7 |   steel    | 15.318896 | 0.21911769 | 24.423626 | 0.3493495  |     3.6026807      |     1000.0     |  0.00200878  |    beta    | 21.823542 |  1.978782 |  9.520119 | 0.8632073  |      3.233392      |     1000.0     | 0.0029509864 |  |
+-------------------------+------------+------------+-----------+------------+-----------+------------+--------------------+--------------------+----------------+--------------+------------+-----------+------------+-----------+------------+--------------------+----------------+--------------+------------+-----------+-----------+-----------+------------+--------------------+----------------+--------------+--+

```

The typical fit quality is quite good e.g. Run000:

<img width="597" alt="image" src="https://user-images.githubusercontent.com/7084261/183128798-3096eaaa-3bb9-43b5-8011-cbd5fec78ad7.png">

There could be some improvement of the background for the high temperature Beta regions. This would improve the broadening extraction which is clearly off for Beta.

<img width="597" alt="image" src="https://user-images.githubusercontent.com/7084261/183128885-d458d763-5251-42a1-8f51-ec126325bc9c.png">

In addition there are some systematic issues that are interesting. 1) it looks like the Size broadening parameter is not well constrained and could be fixed during step 2 (you can see this based on the ratio of Size the mustrain), 2) There is a change in the volume of Steel, even though there is actually no change. This could be from Biso being temperature dependent or texturing effects in the Beta. Steel in this experiment was just used for a temperature standard and it's volume fraction was not of significance. 3) Though we initially assumed a pure Beta region at high temperature, there are small alpha peaks. To capture these we would need to model the background better. For this tutorial we will stop here, since we have effectively performed a sequential analysis and the lattice parameters are retrieved from the sequential fitting. 

# Cinema visualization

MILK has the ability to format the output of this tutorial into a Cinema database for visualization. You can follow the visualization tutorial at [Cinema Debye Sherrer](https://github.com/lanl/MILK/wiki/Cinema-Debye-Scherrer) to learn more. For this tutorial, the Cinema-related commands are at the bottom of 2_setup.py and 3_analysis.py. The resulting browser looks like:

![image](https://github.com/lanl/MILK/assets/26676287/44dd220f-5ddc-42ca-a81e-f5f4c3ab120f)

And we can filter the results by selecting a data range in the top figure:

![image](https://github.com/lanl/MILK/assets/26676287/770513da-d90d-408c-bd0e-58f9fd56f625)

It provides a very robust way of directly selecting data and data ranges from the top graph and show them in comparison in the bottom.

Note that if you are running this in Visual Studio Code, there seems to be an issue of unable to use control+c to kill the Cinema server task, so you will have to kill the whole terminal and start a new command prompt anaconda terminal. Remember to check that the interpreter is Anaconda each time at bottom right of the VS code screen.