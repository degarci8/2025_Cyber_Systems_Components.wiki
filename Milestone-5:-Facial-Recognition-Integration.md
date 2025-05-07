Building on the PIN verification step, the second layer of identity confirmation was added using facial recognition. Upon successful PIN entry, the Raspberry Pi camera was triggered to capture a real-time image of the user. 

This image was then processed and compared to stored facial data or image embeddings corresponding to the entered PIN. OpenCV and related libraries were used for facial detection and comparison, with a configurable confidence threshold determining the match outcome.

Here we have the facial recognition integration:
https://github.com/degarci8/2025_Cyber_Systems_Components/blob/5d18385e22b63b67451e80d28b7abd183d585f64/keypad_pictureTEST.py

User Story: 
As an employee, I want the system to verify my face after entering my PIN so that access is only granted when both my PIN and identity match.

By integrating real-time image capture with facial analysis, this milestone ensured a higher level of authentication accuracy and made impersonation significantly more difficult.