# # 10
# MESSAGE DIGEST
# ALGORITHM 5
# BAYZID ASHIK HOSSAIN

# ## Contents

+   - Keywords 183
+   - 10.1 General Properties and Vulnerabilities 184
+   - 10.2 Design Principle 185
+   - 10.3 Algorithm Description 185
+     - 10.3.1 Add Padding Bits behind the Input Message 186
+     - 10.3.2 Add a 64-Bit Binary String That Is the Representation of the Message's Length 187
+     - 10.3.3 Initialize Four 32-Bit Values 187
+     - 10.3.4 Compress Every 512-Bit Block 188
+     - 10.3.5 Generate the 128-Bit Output 189
+   - 10.4 An Example 190
+   - 10.5 Implementation 1 191
+   - 10.6 Implementation 2 196
+   - 10.7 Conclusion 204
+   - References 205

# ## Keywords

+   - Authentication check
+   - Hash function
+   - Integrity check
+   - Message digest

A message digest algorithm such as MD5 is also known as a hash function or a cryptographic hash function. It takes a message as input and generates a fixed-length output in response, which is generally less than the length of the input message. The output is known as a hash value or message digest. A message digest is also known as a compact digital signature for an arbitrarily long stream of binary data [1].