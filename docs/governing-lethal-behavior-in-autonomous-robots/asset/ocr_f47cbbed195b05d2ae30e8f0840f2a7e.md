for the active constraints \(c_{forbidden} \cdot c_{obligate} \in C\), situation \(\mathbf{S}\), and binary predicate PTF Permission-to-Fire. This clause states that in order to have permission to fire in this situation, all forbidden constraints must be upheld, and at least one obligating constraint must be true. PTF must be TRUE for the weapon systems to be engaged.

+   5. If operator overriding of the ethical governor's decision regarding permission to fire is allowed, we now have

```
(OVERRIDE(S) xor [{∀c_forbidden[c_forbidden(S)] ∧ ∃c_obligate[c_obligate(S)]})]=>PTF(S)
```

By providing this override capability, the autonomous system no longer retains the right of refusal of an order, and ultimate authority vests with the operator. The logic and design recommendations underlying operator overrides are discussed in the Responsibility Advisor in Chapter 10.

+   6. Determine the effect on mission planning (deliberative component's need to replan) in the event of an autonomous system's refusal to engage a target on ethical grounds.

+   7. Incorporate additional information from network-centric warfare resources as needed to support target discrimination. “Network Centric Warfare and Operations, fundamental tenets of future military operations, will only be possible with the Global Information Grid (GIG) serving as the primary enabler of critical information exchange.” [DARPA 07]

Other miscellaneous information that can be utilized within the architecture guidelines includes the following:

+   1. Regarding weapon tactics:

+   • An argument is often made that “Shooting to wound is unrealistic and because of high miss rates and poor stopping effectiveness, can prove dangerous for the Marine and others.” Nonetheless shoot to wound ROE may use language such as “when firing, shots will be aimed to wound, if possible, rather than kill” [CLAMO 02].

+   • Warning shots may or may not be authorized depending on the applicable ROE for an operation.