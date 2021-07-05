This project includes parts of the source code for realizing a digital twin based on a [Lego-experiment](https://dgustafsson13.wordpress.com/elevator-concept/).

The Lego elevator is controlled by one Lego-Mindstorm motor. On the platfrom a Bosch XDK Multisensor is positioned. In order to get sensor data an additional magnet is added at the bottom and a light source (here smartphone) is positioned at the top.

<img src="https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/ExperimentalSetup.png" width="400">


The overall toolchain is as follows:

<img src="https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/Toolchain.png" width="600">

The implementation of the Digital Twin can be seen in this [video](https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/Lego_Stand_schnell.mp4).

The repository includes:
- Lego Mindstorm files: [Calibration](https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/Kalibrierfahrt.ev3), [Experiment](https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/Fahrt_langsam.ev3)
- [Bosch XDK Files](https://github.com/VerenaSchmidt11/LegoExperiment/tree/master/LegoStand_XDK) 
- [Edge Computing using Python](https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/EdgeCalculatinsLegoStand.ipynb) - MQTT-Server is not included 
- [Unity Package](https://github.com/VerenaSchmidt11/LegoExperiment/blob/master/ExportUnityTwin.unitypackage) - Azure Services are not included