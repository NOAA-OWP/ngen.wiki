# NGen Tutorial

This Tutorial will walk through the steps to build NGen and execute several formulations on a small example catchment.
We will use a terminal to download, compile, and run the NGen framework.

# Building NGen

A few dependencies are required to build and run NGen, those are documented in the [dependencies document](https://github.com/NOAA-OWP/ngen/blob/master/doc/DEPENDENCIES.md).  For this tutorial, the minium required depdnencies are C/C++ compiler, CMake, and Boost.  Additionally, to use the Fortran BMI adapter, a Fortran Compiler is required to to build the middleware, gfortran should be sufficient.

The first step after ensuring your environment has the required dependencies is to clone the NGen repository.

```sh
git clone https://github.com/noaa-owp/ngen
cd ngen
```

## Setting up the external components

For this tutorial, we are going to use several external components, and we need to make sure they are properly set up.

Note:
Patch the .gitmodules.  Edit the file `.gitmodules` and make the following changes (+).
```diff
--- a/.gitmodules
+++ b/.gitmodules
@@ -15,8 +15,9 @@
        branch = master
 [submodule "extern/topmodel/topmodel"]
        path = extern/topmodel/topmodel
-       url = git@github.com:NOAA-OWP/topmodel.git
+       url = https://github.com/NOAA-OWP/topmodel.git
        branch = master
 [submodule "extern/noah-mp-modular/noah-mp-modular"]
        path = extern/noah-mp-modular/noah-mp-modular
        url = https://github.com/noaa-owp/noah-mp-modular
+       branch = main
```

1. First, make sure the google test framework is ready, we will use it to verify our build passes expected tests
   ```sh
   git submodule update --init --recursive -- test/googletest
   ```
2. Initialize the external model repositories.  The `--remote` flag here ensures the code is pulled from the remote source, not from the NGen cached commit.  Note we don't use `--remote` with topmodel.
This is due to a bug with the latest version (the example data causes a memory corruption).
   ```sh
   git submodule update --init --remote --progress -- extern/cfe/cfe
   git submodule update --init --progress -- extern/topmodel/topmodel
   git submodule update --init --remote --progress -- extern/noah-mp-modular/noah-mp-modular
   ```
   If the git command fails, you may be using an older git version.  Remove the `--progress` flag and try again.
3. Compile the external libraries.  Note on some systems you may need to use `cmake3` insteand of `cmake`.
   ```sh
   cmake -B extern/cfe/cmake_build -S extern/cfe
   make -C extern/cfe/cmake_build
   cmake -B extern/topmodel/cmake_build -S extern/topmodel
   make -C extern/topmodel/cmake_build
   cmake -B extern/noah-mp-modular/cmake_build -S extern/noah-mp-modular
   make -C extern/noah-mp-modular/cmake_build
   ```
4. To use the noah-mp-modular fortran library, we need to build the iso_c_fortran_bmi middleware
   ```sh
   cmake -B extern/iso_c_fortran_bmi/cmake_build -S extern/iso_c_fortran_bmi
   make -C extern/iso_c_fortran_bmi/cmake_build
   ```

## Configuring the NGen build
For this tutorial there are a few optional features of NGen that we need to enable and one we need to disable.
This is all managed by the CMake build system.  To compile NGen for this tutorial, use the following build command
```sh
cmake -B cmake_build -S . -DNGEN_ACTIVATE_PYTHON:=Off -DBMI_C_LIB_ACTIVE:=On -DBMI_FORTRAN_ACTIVE:=On
```
This configures NGen to not require Python support, as well as enabling support for C and Fortran BMI libraries,
needed for Topmodel and Noah-MP respectively.

Now we can compile NGen
```sh
make -j 8 -C cmake_build
```

## Testing the NGen build
Before continuing, it might be a good idea to run the unit tests for NGen.
To test the BMI features, we need to build the external test models

```sh
   cmake -B extern/test_bmi_c/cmake_build -S extern/test_bmi_c
   make -C extern/test_bmi_c/cmake_build
   cmake -B extern/test_bmi_fortran/cmake_build -S extern/test_bmi_fortran
   make -C extern/test_bmi_fortran/cmake_build
```

```sh
./cmake_build/test/test_all
```

Then we can test C and Fortran BMI

```sh
./cmake_build/test/test_bmi_c
./cmake_build/test/test_bmi_fortran
```

### TL;DR;
Copy and paste the following into your shell.  If you are on a system with both cmake and cmake3, set an alias to make sure you use cmake3.

```sh
alias cmake=cmake3
```

For MacOS
```sh
git clone https://github.com/noaa-owp/ngen &&
cd ngen &&
sed -i '' 's%git@github.com:NOAA-OWP/topmodel.git%https://github.com/NOAA-OWP/topmodel.git%g' .gitmodules && 
echo -e "\tbranch = main" >> .gitmodules &&
git submodule update --init --recursive -- test/googletest && 
git submodule update --init --remote -- extern/cfe && 
git submodule update --init -- extern/topmodel && 
git submodule update --init --remote -- extern/noah-mp-modular &&
cmake -B extern/cfe/cmake_build -S extern/cfe && 
make -C extern/cfe/cmake_build && 
cmake -B extern/topmodel/cmake_build -S extern/topmodel && 
make -C extern/topmodel/cmake_build && 
cmake -B extern/noah-mp-modular/cmake_build -S extern/noah-mp-modular && 
make -C extern/noah-mp-modular/cmake_build &&
cmake -B extern/iso_c_fortran_bmi/cmake_build -S extern/iso_c_fortran_bmi &&
make -C extern/iso_c_fortran_bmi/cmake_build &&
cmake -B cmake_build -S . -DNGEN_ACTIVATE_PYTHON:=Off -DBMI_C_LIB_ACTIVE:=On -DBMI_FORTRAN_ACTIVE:=On &&
make -j 8 -C cmake_build &&
cmake -B extern/test_bmi_c/cmake_build -S extern/test_bmi_c && 
make -C extern/test_bmi_c/cmake_build && 
cmake -B extern/test_bmi_fortran/cmake_build -S extern/test_bmi_fortran && 
make -C extern/test_bmi_fortran/cmake_build &&
./cmake_build/test/test_all && 
./cmake_build/test/test_bmi_c && 
./cmake_build/test/test_bmi_fortran
```
For Linux
```sh
git clone https://github.com/noaa-owp/ngen &&
cd ngen &&
sed -i 's%git@github.com:NOAA-OWP/topmodel.git%https://github.com/NOAA-OWP/topmodel.git%g' .gitmodules && 
echo -e "\tbranch = main" >> .gitmodules &&
git submodule update --init --recursive -- test/googletest && 
git submodule update --init --remote -- extern/cfe && 
git submodule update --init -- extern/topmodel && 
git submodule update --init --remote -- extern/noah-mp-modular &&
cmake -B extern/cfe/cmake_build -S extern/cfe && 
make -C extern/cfe/cmake_build && 
cmake -B extern/topmodel/cmake_build -S extern/topmodel && 
make -C extern/topmodel/cmake_build && 
cmake -B extern/noah-mp-modular/cmake_build -S extern/noah-mp-modular && 
make -C extern/noah-mp-modular/cmake_build &&
cmake -B extern/iso_c_fortran_bmi/cmake_build -S extern/iso_c_fortran_bmi &&
make -C extern/iso_c_fortran_bmi/cmake_build &&
cmake -B cmake_build -S . -DNGEN_ACTIVATE_PYTHON:=Off -DBMI_C_LIB_ACTIVE:=On -DBMI_FORTRAN_ACTIVE:=On &&
make -j 8 -C cmake_build &&
cmake -B extern/test_bmi_c/cmake_build -S extern/test_bmi_c && 
make -C extern/test_bmi_c/cmake_build && 
cmake -B extern/test_bmi_fortran/cmake_build -S extern/test_bmi_fortran && 
make -C extern/test_bmi_fortran/cmake_build &&
./cmake_build/test/test_all && 
./cmake_build/test/test_bmi_c && 
./cmake_build/test/test_bmi_fortran
```
Get a quick coffee...Then you should see

```sh
[       OK ] Bmi_Fortran_Formulation_Test.determine_model_time_offset_0_c (33 ms)
[----------] 11 tests from Bmi_Fortran_Formulation_Test (520 ms total)

[----------] Global test environment tear-down
[==========] 74 tests from 2 test suites ran. (676 ms total)
[  PASSED  ] 74 tests.
```

Everything built correctly!

# Running Formulations with NGen

Now that NGen is compiled, we can run some simple formulation tests.  The input to ngen looks like 
```sh
ngen <catchment_data_path> <catchment subset ids> <nexus_data_path> <nexus subset ids> <realization_config_path>
```

## Running CFE

The following commands create a space to store the simulation outputs
and then links the relevant directories needed for forcing and libraries.
Run `ngen`, pointing it to the hydrofabric files and selecting just cat-27 to run.  
The [realization file](../data/example_realization_config_w_bmi_c__linux>.json) configures the relevant BMI settings required to connect to the CFE fomulation.  Note that there are two possible configs, one for linux and one for macos, since these two systems name shared library files slightly different. Pick the file based on your platform, and replace the `<linux/macos>` in the command below with just the name,
e.g. `example_realization_config_w_bmi_c__linux.json`

```sh
mkdir cfe
cd cfe
ln -s ../data
ln -s ../extern

../cmake_build/ngen data/catchment_data.geojson cat-27 data/nexus_data.geojson nex-26 data/example_realization_config_w_bmi_c__<linux/macos>.json
```

Now you should see in your directory the outfiles `cat-27.csv` and `nex-26_output.csv`.  The `cat-27.csv` file contains a table
of the model's `OUTPUT_VARS` for each time step.  `nex-26_output.csv` contains the nexus output, which is the modules `main_output_variable` (as defined in the realization configuration file).  This is currently multiplied by the catchments area (meters squared) as determined from the hydrofabric.

Note, this is using a generic [config file](../data/bmi/c/cat_27_bmi_config.txt) to initialize the model.

## Running Topmodel

For this model run, we will repeat the basic steps above:
```sh
mkdir topmod
cd topmod
ln -s ../data
ln -s ../extern
```

But this time, we need to edit the config file, so copy it to this directory:

```sh
cp data/example_realization_config_w_bmi_c__<linux/macos>.json ./realization_config.json
```

Now copy some test data for topmodel

```sh
cp ./extern/topmodel/topmodel/data/* data
```

Edit the config file `realization_config.json`, specifically the formulation for cat-27.

Set the following variables to these values:
- `"model_type_name": "bmi_c_topmodel"`
- `"library_file": "./extern/topmodel/cmake_build/libtopmodelbmi.<dylib/so>"`
- `"init_config": "./data/topmod.run"`
- `"main_output_variable": "Qout"`
- `"registration_function": "register_bmi_topmodel"`

Now run the model
```sh
../cmake_build/ngen data/catchment_data.geojson cat-27 data/nexus_data.geojson nex-26 realization_config.json
```

Once again, you can check the outputs in `cat-27.csv` and `nex-26_output.csv`.

## Running Noah-MP

Setup a space to run the model:
```sh
mkdir noahmp
cd noahmp
ln -s ../data
ln -s ../extern
```

Copy the bmi fortran realization config to the directory:

```sh
cp data/example_realization_config_w_bmi_c__<linux/macos>.json ./realization_config.json
```

Now copy some test data for topmodel

```sh
cp extern/noah-mp-modular/noah-mp-modular/modules/surface_bmi/run/bondville.dat .
cp extern/noah-mp-modular/noah-mp-modular/modules/surface_bmi/run/namelist.input .
```

Edit the config file `realization_config.json`, specifically the formulation for cat-27.

Set the following variables to these values:
- `"name": "bmi_fortran",`
- `"model_type_name": "bmi_fortran_noahmp"`
- `"library_file": "./extern/noah-mp-modular/cmake_build/libsurfacebmi.<dylib/so>"`
- `"init_config": "namelist.input"`
- `"main_output_variable": "QINSUR"`
- `"registration_function": "register_bmi"`
- And replace the entire `variables_names_map` with
    ```json
    "variables_names_map" : {
        "water_potential_evaporation_flux" : "potential_evapotranspiration",
        "PRCPNONC" : "atmosphere_water__liquid_equivalent_precipitation_rate",
        "Q2" : "atmosphere_air_water~vapor__relative_saturation",
        "SFCTMP" : "land_surface_air__temperature",
        "UU" : "land_surface_wind__x_component_of_velocity",
        "VV" : "land_surface_wind__y_component_of_velocity",
        "LWDN" : "land_surface_radiation~incoming~longwave__energy_flux",
        "SOLDN" : "land_surface_radiation~incoming~shortwave__energy_flux",
        "SFCPRS" : "land_surface_air__pressure"
    }```

Now run the model
```sh
../cmake_build/ngen data/catchment_data.geojson cat-27 data/nexus_data.geojson nex-26 realization_config.json
```

Once again, you can check the outputs in `cat-27.csv` and `nex-26_output.csv`.
