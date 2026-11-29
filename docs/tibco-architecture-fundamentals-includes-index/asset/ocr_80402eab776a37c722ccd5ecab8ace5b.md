![](bbox=[0.28, 0.09, 0.72, 0.48])

# Figure 19-3: Membership Validation Architecture Pattern

| Service Consumer | Membership Validation Service | Issuer System |
| :--- | :--- | :--- |
| submit membership validation request | determine issuer to answer query | issuer-system x-ref |
| | transform request to issuer format and submit | perform query and return answer |
| | wait for answer | |
| wait for response | transform answer into standard format and return | |
| | return SOAP fault | any exception |

# Figure 19-4: Membership Validation Process-Pattern Mapping