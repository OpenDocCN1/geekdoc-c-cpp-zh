```
ax2.invert_yaxis() # So larger numbers plot toward bottom.
# Plot data:
ax1.plot(time, position, 'go', label='Position')
ax1.legend()
ax2.plot(time, velocity, 'red', label='Velocity')
ax2.legend(loc='lower left');
```

![](bbox=[0.263, 0.203, 0.765, 0.403])

# Chapter 20

+   1. a, b, c d

+   2. False

+   3. import pandas as pd
+   animals = { 'canines': [ 'husky', 'poodle', 'bulldog' ],
+    'felines': [ 'Siamese', 'Persian', 'Maine Coon' ],
+    'cetaceans': [ 'humpback', 'sperm', 'right' ] }
+   df = pd.DataFrame(animals)
+   df.rename(columns={'cetaceans': 'whales'}, inplace=True)
+   df.head()

| canines | felines | whales |
|---|---|---|
| 0 | husky | Siamese | humpback |
| 1 | poodle | Persian | sperm |
| 2 | bulldog | Maine Coon | right |

+   4. df.head(1)

| canines | felines | whales |
|---|---|---|
| 0 | husky | Siamese | humpback |