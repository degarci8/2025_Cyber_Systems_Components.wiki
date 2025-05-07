With both PIN and facial verification systems in place, the next milestone focused on making the final access decision and triggering physical access control. The system was designed to grant access only when both verification steps—PIN and facial match—were successful.

Upon validation, it logs the request/attempt into the cloud and sends a message- access granted or access denied.

` if not user:`
        `print("Access denied: PIN not recognized")`
        `log_access(None, pin, False)`
        `return`

User Story:
As an employee, I want the system to unlock the door when my credentials are valid so that I can enter the secured area easily and securely.

This milestone completed the core functionality of the system by connecting software-based identity verification to a tangible security response.

