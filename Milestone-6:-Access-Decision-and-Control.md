With both PIN and facial verification systems in place, the next milestone focused on making the final access decision and triggering physical access control. The system was designed to grant access only when both verification steps—PIN and facial match—were successful.

Upon validation, it logs the request/attempt into the cloud and sends a message- access granted or access denied.

Here we created a script for the logging and message sending:
https://github.com/degarci8/2025_Cyber_Systems_Components/blob/5d18385e22b63b67451e80d28b7abd183d585f64/access_logger.py

User Story:
As an employee, I want the system to unlock the door when my credentials are valid so that I can enter the secured area easily and securely.

This milestone completed the core functionality of the system by connecting software-based identity verification to a tangible security response.

