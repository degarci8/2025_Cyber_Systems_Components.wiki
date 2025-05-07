Building on the PIN verification step, the second layer of identity confirmation was added using facial recognition. Upon successful PIN entry, the Raspberry Pi camera was triggered to capture a real-time image of the user. 

This image was then processed and compared to stored facial data or image embeddings corresponding to the entered PIN. OpenCV and related libraries were used for facial detection and comparison, with a configurable confidence threshold determining the match outcome.

`def take_photo():`
    `print("Correct code entered. Taking a picture in:")`
    `for i in range(3, 0, -1):`
        `print(f"{i}...")`
        `time.sleep(1)`
    `timestamp = time.strftime("%Y%m%d-%H%M%S")`
    `filename = f"/home/raspberrypi/picture_{timestamp}.jpg"`
    `print("Taking photo...")`
    `try:`
        `subprocess.run(["libcamera-still", "-o", filename], check=True)`
        `print(f"Photo saved to {filename}")`
    `except subprocess.CalledProcessError:`
        `print("Failed to take photo. Is the camera enabled and working?")`
    `finally:`
        `cleanup_and_exit()`

User Story: 
As an employee, I want the system to verify my face after entering my PIN so that access is only granted when both my PIN and identity match.

By integrating real-time image capture with facial analysis, this milestone ensured a higher level of authentication accuracy and made impersonation significantly more difficult.