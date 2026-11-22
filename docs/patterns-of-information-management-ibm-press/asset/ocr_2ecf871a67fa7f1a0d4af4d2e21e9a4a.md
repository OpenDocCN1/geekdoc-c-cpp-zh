+   - Identify the days and weeks that require smoothing across prior and subsequent days and weeks.
+   - Define and store algorithms to smooth data based on the targeted results.
+   - Smooth the data utilizing the established algorithms.
+   - Save the smoothed data in an information node if this is to be a regular process or in a report if this is a periodic request.

# Known Uses

Information smoothing is useful in monitoring of sensor data. Smoothing may also be used on data stored in the information warehouse or data marts to improve business intelligence and analytics results.

# Related Patterns

The INFORMATION STREAMING NODE may use this type of information reengineering. INFORMATION PATTERN DISCOVERY PROCESS and INFORMATION PATTERN DETECTION PROCESS patterns may require smoothing to resolve outliers or normalize the data sufficiently to identify patterns against background noise.

# Sample Data

![](bbox=[0.225, 0.525, 0.31, 0.59])

# Context

An organization is designing how information collected for one purpose can be used for new purposes.

# Problem

The volume of data is large, which requires a lot of capacity to process.

# Example

MCHS Trading needs a representative sample of its customer details to support its INFORMATION PATTERN DETECTION PROCESS to create a predictive analytics model for its NEXT BEST ACTION solution.

# Forces

+   - Timeliness of information is important—More data results in longer processing time.
+   - Difficult to identify a good sample—What is a representative sample of an information collection?