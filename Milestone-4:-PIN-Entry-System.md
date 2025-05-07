This milestone worked to implement the first layer of two-factor authentication process by enabling secure PIN code entry. We began with a Python script to capture 4 digit pins entered via the 4x4 matrix keypad. 

Here is the initial keypad input code:
https://github.com/degarci8/2025_Cyber_Systems_Components/blob/5d18385e22b63b67451e80d28b7abd183d585f64/keypadtest.py

Upon getting a basic code running, we worked for the system to compare it against the locally stored dataset of authorized users- retrieved from the cloud. 

User Story:
As an employee, I want to enter a secure 4-digit PIN to identify myself before access is granted, so that only authorized users can proceed to facial verification.

Logic was added to handle invalid entries, including retry limits and potential lockout scenarios to mitigate brute-force attempts. This milestone laid the groundwork for secure, user-specific access checks, forming the initial authentication barrier before facial verification.
