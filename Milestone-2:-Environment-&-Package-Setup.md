With the hardware in place, the next step is to prepare the Raspberry Pi's software environment to be able to integrate and develop the Google Cloud services. 

Essential Python packages for this:
* opencv-python (for the facial scanning & comparison)
* pad4pi (allowing the keypad inputs to be recognized correctly)
* scikit-image (to work in junction with OpenCV for image processing)

User Story:
As a developer, I want the Raspberry Pi to be properly configured with all necessary packages and cloud tools so that I can build and deploy authentication scripts smoothly.

This is where we work to get the Google Cloud SDK configured- and getting the Pi to be authenticated to access the cloud resources. There were also additional system configurations to ensure that the Python scripts worked seamlessly, i.e. camera configuration & GPIO access.

This environment and package setup is meant to establish a stable, cloud connected system to be able to complete the rest of the project. Finishing this means we are done with the setup phase.
