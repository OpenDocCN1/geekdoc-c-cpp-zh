```
```java
class SerializeSensorData {
public static void main(String[] args) throws IOException {
ObjectOutputStream out = null;
try {
out = new ObjectOutputStream(
new BufferedOutputStream(new FileOutputStream("ser.dat")));
while (SensorData.isAvailable()) {
// note that each SensorData object is 1 MB in size
SensorData sd = SensorData.readSensorData();
out.writeObject(sd);
out.reset(); // reset the stream
}
} finally {
if (out != null) {
out.close();
}
}
}
}
```
```

# Risk Assessment

Memory and resource leaks during serialization can result in a resource exhaustion attack or crash the JVM.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| SER10-J | low | unlikely | low | P3 | L3 |

# Related Guidelines

+   - MITRE CWE CWE-400. Uncontrolled resource consumption (aka “resource exhaustion”)
+   - CWE-770. Allocation of resources without limits or throttling

# Bibliography

+   - [API 2006]
+   - [Harold 2006] 13.4, Performance
+   - [Sun 2006] Serialization Specification