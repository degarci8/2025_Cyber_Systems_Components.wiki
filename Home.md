# Welcome to the 2025_Cyber_Systems_Components wiki!

This wiki presents a project that is meant to showcase a secure two-factor authentication system designed for physical access control. Using a Raspberry Pi 4, we combine a 4-digit PIN entry and a real-time facial recognition to verify an "employee's" identity before granting access to a set of information. 

Upon that successful code input via the Official Pi GPIO keypad, the Pi captures a photo with the Official Pi camera and compares it to authorized facial data retrieved from Google cloud Firestore. 

If both the entered PIN and facial match are verified, the system actuates a servo to unlock a mechanism, simulating this verification, while also sending information about the employee to the pi.

This project works to emphasize cloud integration, modular design, authentication, and access logging to simulate a simple but effective prototype for a secure access environment.