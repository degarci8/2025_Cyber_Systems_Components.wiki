With the hardware in place, the next step is to prepare the Raspberry Pi's software environment to be able to integrate and develop the Google Cloud services. 

Essential Python packages for this:
* opencv-python (for the facial scanning & comparison)
* pad4pi (allowing the keypad inputs to be recognized correctly)
* scikit-image (to work in junction with opencv for image processing)

This is where we work to get the Google Cloud SDK configured- and getting the Pi to be authenticated to access the cloud resources. There were also additional system configurations to ensure that the Python scripts worked seamlessly, i.e. camera configuration & GPIO access.

Here we were able to put the keypad and the photo together, starting a basic TEST code for what we'll need in the future:
https://github.com/degarci8/2025_Cyber_Systems_Components/blob/584fb1561a8ef7a287bb20cc2ebc287800dd4c5d/keypad_pictureTEST.py

This environment and package setup is meant to establish a stable, cloud connected system to be able to complete the rest of the project. Finishing this means we are done with the setup phase.
