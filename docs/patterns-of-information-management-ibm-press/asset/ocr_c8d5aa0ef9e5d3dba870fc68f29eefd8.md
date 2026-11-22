# Forces

+   - Retrieval adds delay—Retrieving information from a remote system each time you use it introduces a delay and puts extra load on the system hosting the information.
+   - Local copies reduce delay, but require synchronization—Copying information so it is local to the processing reduces latency in retrieving information but adds a requirement to synchronize the copies.
+   - Information collections have differing structures—The structure of the information that needs to be deployed is not necessarily the same as the destination(s).
+   - Quality may be an issue—The level of quality of the information may not be sufficient for the destination information collection(s).
+   - Not all information is needed—A destination might only need a subset of the information that is available.

# Solution

Create a process that is able to extract the required information, perform any necessary reengineering on it, and send it to the destination information collection(s).

This process is implemented using the following steps:

+   - The information to be deployed is copied into some form of staging area.
+   - Working from the staging area, it performs the following types of INFORMATION REENGINEERING STEPS where required:
+       1. STANDARDIZE DATA—For the complex structures such as addresses
+       2. VALIDATE DATA—Using lookups to ensure values conform to known values
+       3. ENRICH DATA—To add values that are missing
+       4. RESTRUCTURE DATA—To modify the structure of the information to match the destination
+   - Finally, the reengineered information is saved into the destination.

# Consequences

# Benefits:

+   - The information deployment process provides the mechanism to provide information to new processes by transforming it and placing it in a more convenient location.

# Liabilities:

+   - This process has created one or more copies of the information. These copies need to be managed in an appropriate manner. This includes updating it at appropriate points and deleting it when it is no longer needed.