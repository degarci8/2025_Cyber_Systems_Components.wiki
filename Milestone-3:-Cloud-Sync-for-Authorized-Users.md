In an effort to support dynamic authentication, the system was configured to retrieve the list of authorized users from a Google Firestore database. We developed a Python script to secure the user data, such as the employee ID and access result (granted or denied.)

The data is stored locally in the JSON format, allowing for offline verification. A recurring sync mechanism was implemented to try and update on an interval.

User Story:
As a system admin, I want the device to regularly sync with a cloud-based list of authorized users so that updates to user credentials are reflected automatically on the Pi.

Through error handling and logging, we tracked sync results to ensure the reliable bridge between the cloud-stored credentials and the Pi's authentication system.