![](bbox=[0.26, 0.08, 0.72, 0.34])

FIGURE 5.30: Raw time course (gray) and time course after nuisance removal, smoothing, and temporal band pass filtering (black).The Y-axis is in arbitrary units.

and a signal outside this band may play a significant role if sampled at better resolutions in time and space. A simple zero-phase bandpass filter is typically used to band-limit rs-fMRI signals. A zero-phase effect in the filter is obtained by filtering the signal in a forward direction once and filtering the signal in the reverse direction, essentially offsetting any phase effects caused by the forward filter. Transient effects at boundaries are minimized by using the mirror technique (padding the reverse signal at the boundaries). A typical signal after nuisance removal, smoothing, and temporal filtering is shown in Figure 5.30.

At this point, the fMRI signals are “preprocessed” and ready for estimating connectivity or correlation between signals from different regions.

# 5.6.2 Methods to Study Connectivity

Two regions in the brain are assumed to be functionally connected, if the temporal synchrony between the neural signals is high. In rs-fMRI, connectivity is measured as the synchrony of a BOLD signal between regions. Synchrony can be estimated by several methods including correlation and coherence. The most popular method to compute synchrony in fMRI is using the Pearsons correlation coefficient (PCC). PCC between two signals x and y is given by

```
C(x,y) = \frac{\sum(x-\bar{x}) \cdot (y-\bar{y})}{\sqrt{\sum(x-\bar{x})^2 \sqrt{\sum(y-\bar{y})^2}}} (5.61)
```

PCC is 1 between two signals that are identical; –1 between two signals that are identical but sign reversed and 0 between two signals that are purely unrelated. Figure 5.31 shows example signals for each of the above cases. Several properties of this correlation coefficient need to be considered for appropriate usage

+   1. Origin invariant, PCC(x,y) = PCC(x+c2,y+c1).
+   2. Scale invariant, PCC(x,y) = PCC(c1x,c2y).