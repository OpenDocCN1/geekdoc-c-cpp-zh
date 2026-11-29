# Table 3-4. Emulators vs. simulators

| Purpose | Emulator | Simulator |
| :--- | :--- | :--- |
| Coding | Substitutes an actual device | Reveals application behavior |
| Environment being imitated | Both assembler and compiled high-level language code | High-level language using the simulator API |
| Performance | Both software and hardware aspects | End behavior of the software (what the user will experience). However, the timing in the simulator will be emulated time |
| | Can be slow | Typically runs compiled code, hence faster |
| Use cases | Testing at the level of detailed internal behavior | Testing the external (visible/experienced) behavior |

# Simulator Use Cases

+   - Developing software when the target devices have not been decided on or are not available, or are expensive
+   - When evaluating how an application interacts with users or some external environment
+   - Checking effects of using different kinds of peripheral, for example:
+   - Using UI (User Interface) devices with different screen sizes and different screen resolutions