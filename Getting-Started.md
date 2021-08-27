## **Getting Started**

### **Installation**

To install crspy into your python envrionment it is possible through pypi using the below command:

```
pip install crspy
```
If you wish to directly install the most current version from the github this can be done using the below code:

```
pip install --upgrade git+https://github.com/danpower101/crspy.git
```

#### **Initialise the Working Directory**

Once the above step has been done we can initialise the working directory 

Run the following code from within the working directory in your Python IDE:

```python
import crspy
import os

crspy.initial(os.getcwd())

```
This will create a data folder, the structure of this folder is:

```
├───data
│   ├───calibration_data
│   ├───crns_data
│   │   ├───dupe_check
│   │   ├───final
│   │   ├───level1
│   │   ├───raw
│   │   ├───simple
│   │   ├───theta
│   │   └───tidy
│   ├───era5land
│   ├───global_biomass_tiff
│   ├───land_cover_data
│   ├───n0_calibration
│   └───qa
└───__pycache__
```

It will write a base `meta_data.csv` file which should be filled in as described in the Meta Data section. It will also write out the `config.ini` file which stores the global variables.

One last important step is to open the `config.ini` file and change the defaultdir to the path of your working directory.

#### **nmdb_stations**

If you wish to have the option to use the intensity correction where the station with the nearest cut-off ridgidity is used as opposed to using Jungrfraujoch with an additional correction (RcCorr) then you need to move the file `nmdb_stations.csv` into the data folder of you working directory. This is a list of station codes and their respective GV based on the information on NMDB.eu. With this you can now turn on:

`intentype = "nearestGV"`

when processing the data (see [**Processing Data**](https://github.com/danpower101/crspy/wiki/Processing-the-data) ) . The default is to use the Jungfraujoch station with the additional correction.