![](bbox=[0.1, 0.1, 0.85, 0.34])

Figure 6.2: Illustration of the first NIF stage involving the feature generator training. Left: An emphasis on the specific locations where feature statistics are collected through the utilization of data watchers. Right: A depiction of the generator training pipeline and the relevant architectural details.

# Gathering Base Statistics

Considering the frozen state of the BN layers in G-FSOD models, an alternative method is required to obtain meaningful statistics, such as running means and variances, for the base RoI features. Instead of class-agnostic statistics, class-wise statistics are gathered to provide finer control over the number and class of generated features. This design choice compensates the sparser and harder classes in the base dataset through class conditional generation. To achieve this, the introduction of a data watcher block is proposed. Specifically, the data watcher block performs average pooling on the spatial dimensions of the input feature maps and records class-wise mean \(\mu_c\) and variance \(\sigma_c^2\) vectors, along with the sample size \(n_c\). The statistics are updated using combined mean and corrected variance operations as follows:

```
\(\hat{\mu}_{c,t} = \frac{\hat{n}_{c,t-1}\hat{\mu}_{c,t-1} + n_{c,t}\mu_{c,t}}{\hat{n}_{c,t-1} + n_{c,t}},\) (6.2)
```