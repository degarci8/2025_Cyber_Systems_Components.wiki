## Objective
The primary goal of this project is to design and implement a cloud-synced two factor authentication system using a Raspberry Pi. The system works to combine both keypad PIN authentication and facial recognition to securely. 

## Background
Ideally, all organizations would be sure to incorporate a secure access system. Though in the modern world, putting together such systems are often viewed as expensive and difficult. However, with technology's rapid growth, we are able to find a solution in environments that are constrained on resources. This project helps to show how even by just using affordable hardware you can set up a system that is not only robust but also allows cloud-integration.

## Methodology
* Hardware Setup: Assembled a Raspberry Pi 4 with a 4x4 keypad and Pi Camera.
* Cloud Integration: Synced authorized user data from Google Firestone and logged all access attempt to Google Cloud pub/sub.
* PIN Verification: Developed a secure keypad entry system with local PIN validation against synced credentials.
* Facial Recognition: Used OpenCV to compare a live image against stored facial data (part of two factor verification).
* Testing: Simulated a failure notifications, in theory could add a lockout system, but for project purposes did not.

## Key Findings
* The built system successfully granted access only when both PIN and face data matched the records in the cloud.
* Logs of each attempt, whether successful or denied, were sent to the cloud.
* The design of the script and cloud connectivity enable easy updates every hour from the user data.


## Recommendations
* This type of setup is not a bad idea for small organizations. Though, they should consider hybrid cloud-local access systems to improve physical security affordably.
* A Developer should prioritize modular design for maintainability and system resilience.
* Future enhancements could include a physical unlock using servo, a lockout reaction if wrong password is entered too many times, and offline function.

## Conclusion
This project demonstrates a practical, secure, and cloud-connected two-factor authentication system using a Raspberry Pi. By integrating facial recognition, PIN entry, and cloud logging, the system provides strong physical access control that is both scalable and accessible—offering a compelling model for small-scale secure infrastructure.
