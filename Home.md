# CUSANI

The CUStom ANnotation’s generator for
the detection of vehicles and pedestrians in synthetically created
Images with the CARLA-Simulator (CUSANI) is a computer vision project that use synthetic images to identify vehicles and persons with 2D bounding box according to its generated annotation file.
<br/>

# Installation
CUSANI __doesn't__ need any installation in order to be launched.

## Requirements
Some prerequisites for the use of the software have already been listed in the [README.md](https://github.com/Ruphus-Leforestier/carla-projekt-2).
Requirements to install the CARLA-simulator (or to run it without being installed) are given in [CARLA Installation](https://autodrive.readthedocs.io/en/latest/chapters/simulator/installation.html).
<br/>

> **Note**: Readers for theis documentation are required to be familiar with Python-programming and the Carla simulator

### Software requirements ###
The following requirements complete those software listed in the [README.md](https://github.com/Ruphus-Leforestier/carla-projekt-2).

* CARLA simulator (v0.9.6)
* pygame 1.9.6
* Python 3.6
* Pycharm 2019.3.3 (Community Edition)
<br/>

### Knowledge requirements ###
* Python
* Image Processing with Python-libraries (OpenCV, PIL, Numpy)
* Git
<br/>

## Testing environment
Running CUSANI to draw 2D bounding box in generated images does not require many resources as running the CARLA-simulator in order to generate the images. Therefore the Project has been tested in following environments

### Environment 1
__OS__: Linux (Xubuntu 18.04) <br/>
__CPU__: Intel(R) Core(TM) i5-6400 CPU @2.70GHz; 4 cores <br/>
__RAM__: 8GB<br/>
__GPU__: NVIDIA GeForce GTX 730 M 4GB<br/>

### Environment 2
_other testing environments will be added later..._

<br/>

# Getting started

1. Clone the Project in your PC.


```console
usr@example:~/Documents$ git clone https://github.com/Ruphus-Leforestier/carla-projekt-2.git
```

2. Cd to the directory **carla-project-2**

```console
usr@example:~/Documents$ cd carla-project-2/
usr@example:~/Documents/carla-project-2$
```

> **Note**: Please make sure that Python 3.0 and the following libraries are properly installed: pygame 1.9.6, opencv-python 4.2.0.32, a current version of Numpy, PIL, and Tkinter.
>Moreover the Carla simulator is mandatory to continue with the step below. Then please ensure that it can be launched before going further. For any problem regarding the simulator, please refer to the [Carla Documentation](https://carla.readthedocs.io/en/latest/) to solve it.

3. Generate images and JSON-files

The Carla simulator must be firstly launched. Once it is running, can the Python-script **_Carla_Client.py_** be executed as shown below. The script contains methods, which are implemented according to the Carla's [Python API reference](https://carla.readthedocs.io/en/latest/python_api/).

``` console

usr@example:~/Documents/carla-project-2$ python Code/Project/CarlaProTest/Carla_Client.py

```
> **Note**: A simpler way would be to open the cloned project in an IDE such as Pycharm or Eclipse for Python.

Running the **_Carla_Client.py_** will spawn pedestrians and vehicles in the server side (Carla simulator), will attach a RGB-camera to the first spawned vehicle in the world then starting taking pictures of that world. Furthermore all vehicles will be set to auto-pilot mode to avoid the effort of manually drive the vehicle.

The Python-script **_Carla_Client.py_** uses custumized methods from the Python-script **_data_file_processing.py_** in order to generate a corresponding JSON-file for each images captured by the RGB-camera. This Python-script (**_data_file_processing.py_**) provides:
- methods to draw 2D-bounding-box in a corresponding image using Carla-actor's coordinates (see [Python API reference](https://carla.readthedocs.io/en/latest/python_api/)).
- color definition for each object class (green color for pedestrians and red vehicles)
-

 
 Carla Client was configured with a default town. But this town can be changed in the code
 <img src="./img//Carla_Client.png" alt="Carla Client" width="550"/>

- add vehicles and pedestrians <br />

By default 50 walker and 50 vehicles are added
```console
usr@example:~/Documents$ cd carla-project-2/
usr@example:~/Documents/carla-project-2$ python PythonAPI/examples/spawn_nc.py
```

Use the following script with the parameter to modify the number of walker and vehicles
```console
usr@example:~/Documents$ cd carla-project-2/
usr@example:~/Documents/carla-project-2$ python PythonAPI/examples/spawn_nc.py -w [number of walker] -n [number of vehicles]
```

- Use the __W-A-S-D__ keys on the keyboard to steer the vehicle in the chosen city to take the images. <br />
   The vehicle can be steered in Manual mode or in automatic mode. Use the __P__ keyboard to 
   change the mode.

- Images are taken by the vehicle after every __5 seconds__. <br />
  Use the __F__ key on the keyboard to take Images at a specific time.

- After taking the images, the JSON-Files containing the position of each object (walker and vehicles) is automatically generated and saved in a directory by defaul
![Carla_Client](https://user-images.githubusercontent.com/46247273/169659741-ff79c2ad-8e1f-40e0-9514-b86d23568134.png)
t