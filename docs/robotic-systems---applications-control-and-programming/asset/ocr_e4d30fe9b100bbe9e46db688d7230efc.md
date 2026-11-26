# 6. Assessment of reconfiguration concepts

As pointed out before the reconfiguration of robotic systems should not be considered as an end itself. It should rather follow an aim and should be subject of a systematic analysis. According to Steiner ([Steiner (1998), Steiner (1999))] changeability (reconfiguration) may not be cost efficient for systems which:

+   - are highly expedient, short life systems without needed product variety,
+   - are highly precedent systems in slowly changing markets and no customer variety,
+   - are insensitive to change over time, and
+   - are developed for ultrahigh performance markets with no performance loss allows.

However, different use cases within the life time (e.g. handling muffins, packing croissants) and specific secondary functions (e.g. gripping principle) call for reconfiguration of robotic systems. Demands of high life-cycle times emphasize this need. In order to support the assessment of the before mentioned reconfiguration concepts a set of distinguishing aspects was derived. These aspects point out for which type of requirement spread a static or dynamic reconfiguration should be considered. Furthermore, the complexity of each reconfiguration approach is taken into account considering:

+   - Duration time characterizes the period needed to adapt the robotic systems performance, both manually and automatically.
+   - Mechanical complexity indicates the complexity of mechanical modifications and additional components, including costs to realize a reconfigurable robotic system.
+   - Computational complexity indicates the complexity of computational modifications and additional algorithms, including costs to realize a reconfigurable robotic system.
+   - Parameter range characterizes the potential of a reconfiguration approach to change several system properties e.g. workspace dimension in a wide range.
+   - Robustness indicates the vulnerability of a reconfiguration concept due to unforeseen operating conditions e.g. varying payload

The matrix in Figure 18 indicates which reconfiguration strategy is contributing to what reconfiguration-relevant requirement, see section 4.2. In applying the different approaches it is important to show up more detailed realizations. For this reason different reconfiguration concepts are stated following the introduced concepts. For instance, static reconfiguration can be realized by different strut kits and varying fixture distances. Relevant reconfiguration concepts are given for each approach.

While static reconfiguration concepts do not demand specific computational adaption and have high potencies to change several system properties such as workspace and accuracy, long time is needed to carry out the reconfiguration. The system has to be switched off, in order to rearrange several components. Thus, static reconfigurations approaches offer robust solutions since the configurations are changed manually. Regarding to dynamic reconfiguration concepts duration time is the essential advantage. However, to realize dynamic reconfiguration of a parallel robotic system specific components (DR II) have to developed or challenging control tasks have to be solved (DR I). Besides this in particular DR II features high potential to affect system properties.

This brief assessment of the introduced reconfiguration approaches should not be seen as a strict selecting tool. It rather helps to reason different concepts in early design phases of parallel robotic systems.