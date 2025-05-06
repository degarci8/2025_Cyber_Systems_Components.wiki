This milestone worked to implement the first layer of two-factor authentication process by enabling secure PIN code entry. We began with a Python script to capture 4 digit pins entered via the 4x4 matrix keypad. 

Here is the initial keypad input code:

` def main():
    try:
        setup()
        print("Press keys on the keypad (CTRL+C to exit)...")
        while True:
            read_keypad()
            time.sleep(0.1)
    except KeyboardInterrupt:
        print("\nExiting...") 
`

Upon getting a basic code running, we worked for the system to compare it against the locally stored dataset of authorized users- retrieved from the cloud. 

User Story:
As an employee, I want to enter a secure 4-digit PIN to identify myself before access is granted, so that only authorized users can proceed to facial verification.

Logic was added to handle invalid entries, including retry limits and potential lockout scenarios to mitigate brute-force attempts. This milestone laid the groundwork for secure, user-specific access checks, forming the initial authentication barrier before facial verification.
