With all major components implemented, extensive testing was conducted to evaluate system reliability, responsiveness, and edge-case behavior. A variety of access scenarios were simulated, including incorrect PINs, invalid or missing facial data, and network outages during cloud operations.

Here is where we tested it all: https://github.com/degarci8/2025_Cyber_Systems_Components/blob/5d18385e22b63b67451e80d28b7abd183d585f64/access_control-test.py

The facial recognition performance was profiled to ensure timely processing, and sync intervals were evaluated for balance between cloud freshness and system overhead. Additional testing confirmed graceful handling of hardware issues, such as disconnected cameras or corrupted sync data.

User Story:
As a developer, I want to test the system under different conditions so that I can ensure it behaves correctly in real-world scenarios and edge cases.

This milestone ensured the system was robust enough for real-world use and could recover gracefully from common failure conditions.