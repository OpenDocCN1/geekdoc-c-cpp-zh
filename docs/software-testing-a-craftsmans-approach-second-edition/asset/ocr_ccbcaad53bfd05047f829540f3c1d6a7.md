# 13 Integration Testing . . . . . . . . . . . . . . . . . . . . . . . . 205

+   13.1 A Closer Look at the SATM System . . . . . . . . . . . . . . . . 205

+   13.2 Decomposition-Based Integration . . . . . . . . . . . . . . . . . 207

+   13.2.1 Top-down Integration . . . . . . . . . . . . . . . . . . . . . 209

+   13.2.2 Bottom-up Integration . . . . . . . . . . . . . . . . . . . . 211

+   13.2.3 Sandwich Integration . . . . . . . . . . . . . . . . . . . . . 212

+   13.2.4 Pros and Cons . . . . . . . . . . . . . . . . . . . . . . . . 212

+   13.3 Call Graph-Based Integration . . . . . . . . . . . . . . . . . . 212

+   13.3.1 Pair-Wise Integration . . . . . . . . . . . . . . . . . . . . 213

+   13.3.2 Neighborhood Integration . . . . . . . . . . . . . . . . . . 214

+   13.3.3 Pros and Cons . . . . . . . . . . . . . . . . . . . . . . . . 215

+   13.4 Path-Based Integration . . . . . . . . . . . . . . . . . . . . . 216

+   13.4.1 New and Extended Concepts . . . . . . . . . . . . . . . . . . 216

+   13.4.2 MM-Paths in the SATM System . . . . . . . . . . . . . . . . . 219

+   13.4.3 MM-Path Complexity . . . . . . . . . . . . . . . . . . . . . 222

+   13.4.5 Pros and Cons . . . . . . . . . . . . . . . . . . . . . . . . 223

+   13.5 Case Study . . . . . . . . . . . . . . . . . . . . . . . . . . . 224

+   13.5.1 Decomposition Based Integration . . . . . . . . . . . . . . . 228

+   13.5.2 Call Graph Based Integration . . . . . . . . . . . . . . . . 228

+   13.5.3 MM-Path Based Integration . . . . . . . . . . . . . . . . . . 228

+   Reference . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 229

+   Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 229

# 14 System Testing . . . . . . . . . . . . . . . . . . . . . . . . . . 231

+   14.1 Threads . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 231

+   14.1.1 Thread Possibilities . . . . . . . . . . . . . . . . . . . . . 232

+   14.1.2 Thread Definitions . . . . . . . . . . . . . . . . . . . . . 233

+   14.2 Basis Concepts for Requirements Specification . . . . . . . . . 235

+   14.2.1 Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235

+   14.2.2 Actions . . . . . . . . . . . . . . . . . . . . . . . . . . . 236

+   14.2.3 Devices . . . . . . . . . . . . . . . . . . . . . . . . . . . 236

+   14.2.4 Events . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237

+   14.2.5 Threads . . . . . . . . . . . . . . . . . . . . . . . . . . . 237

+   14.2.6 Relationships among Basis Concepts . . . . . . . . . . . . . 237

+   14.2.7 Modeling with the Basis Concepts . . . . . . . . . . . . . . 238

+   14.3 Finding Threads . . . . . . . . . . . . . . . . . . . . . . . . 240

+   14.4 Structural Strategies for Thread Testing . . . . . . . . . . . . 242

+   14.4.1 Bottom-up Threads . . . . . . . . . . . . . . . . . . . . . . 244

+   14.4.2 Node and Edge Coverage Metrics . . . . . . . . . . . . . . . 245

+   14.5 Functional Strategies for Thread Testing . . . . . . . . . . . . 246

+   14.5.1 Event-Based Thread Testing . . . . . . . . . . . . . . . . . 246

+   14.5.2 Port-Based Thread Testing . . . . . . . . . . . . . . . . . . 248

+   14.5.3 Data-Based Thread Testing . . . . . . . . . . . . . . . . . . 248

+   14.6 SATM Test Threads . . . . . . . . . . . . . . . . . . . . . . . 250

+   14.7 System Testing Guidelines . . . . . . . . . . . . . . . . . . . 255

+   14.7.1 Pseudostructural System Testing . . . . . . . . . . . . . . . 255

+   14.7.2 Operational Profiles . . . . . . . . . . . . . . . . . . . . . 256

+   14.7.3 Progression vs. Regression Testing . . . . . . . . . . . . . . 258

+   References . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 258

+   Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 258

# 15 Interaction Testing . . . . . . . . . . . . . . . . . . . . . . . . 261

+   15.1 Context of Interaction . . . . . . . . . . . . . . . . . . . . . 261