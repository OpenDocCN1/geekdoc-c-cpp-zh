```
arguments: '--configuration $(BuildConfiguration)'

- task: PublishBuildArtifacts@1

inputs:

pathToPublish: '$(Build.SourcesDirectory)/bin'

artifactName: 'build-output'

...
```

# **Performance Testing:**

Performance testing is a crucial aspect of ensuring that an application meets its performance objectives under various load conditions. It involves testing the application's response time, throughput, resource usage, and scalability to identify performance bottlenecks and optimize accordingly.

# **Types of Performance Testing:**

+   1. **Load Testing:** Measures system performance under expected load conditions.
+   2. **Stress Testing:** Evaluates system behavior under extreme load conditions.
+   3. **Endurance Testing:** Tests system stability over an extended period under sustained load.