* Please ensure you have a Franka Panda robot connected (at least the FCI - Franka Control Interface) to the computer, brakes are unlocked and it is ready to receive command (generally blue colour/color light at the robot base). Instructions for Panda installation can be found here [https://frankaemika.github.io/docs/overview.html](https://frankaemika.github.io/docs/overview.html) Building from source highly recommended.


* Please ensure you have our SL repository cloned and installed. Instructions can be found here [https://github.com/LCAS/CLAS_wiki/wiki](https://github.com/LCAS/CLAS_wiki/wiki) under SL for Pandas tab/page. Additional instructions for getting Realsense and Kinect cameras working can be found under Allegro tab/page. 

* Launch ./xrpanda from the sl_panda folder in the build folder of sl on all the computers intended to run panda arms. One dedicated computer per arm is recommended. 

* Configure the ethernet ip address if locally (wired) connecting the two computers controlling the two panda arms or run vpn script to connect the computer locally (without physical wires). Note down the ips.

* Enter appropriate ip address for addressBrokerLocal variable in the config/ParameterPool.cf file in sl_panda (build folder) folder in each computer and chose unique robotName

* Run the python script, zeroTorque_multi_threading.py (found in python/SLexamples folder inside the sl_panda in build folder) to control/run a master-slave teleoperation.
> ensure that correct ip addressess are given in python file (zeroTorque_multi_threading.py)

> It is assumed that libfranka 0.4.0/0.5.0 is used and firmware of the Franka Panda arm is 2.1.1 These version are super important to have a successful demo. Libfranka 0.6.0 does not work neither does firmware version 1.3.2!!
