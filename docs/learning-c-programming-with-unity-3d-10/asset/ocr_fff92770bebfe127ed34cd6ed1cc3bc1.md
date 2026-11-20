# 6.12.2 Component Execution Order

The execution of classes becomes a bit more confusing when they're attached to a gameObject as a prefab. In the scene, adding Second and Third classes to the Main Camera will show us some unexpected results.

![](bbox=[0.296, 0.188, 0.703, 0.5])

Once all three MonoBehaviours have been attached to the Main Camera, we can observe the execution order of the functions found in each class.

![](bbox=[0.296, 0.575, 0.703, 0.86])

The Third Awake() and OnEnable() are called before the Second and the First even though the components look like they've been reordered in the opposite order on the Main Camera. However, this isn't always the case.