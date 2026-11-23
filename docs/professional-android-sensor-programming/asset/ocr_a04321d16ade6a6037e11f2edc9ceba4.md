with individual location providers directly. Once instantiated, an app can set/unset attributes on a Criteria class to reflect the characteristics of the location providers that it is interested in. Table 2-1 provides the list of the attributes on the Criteria class that can be used to select a location provider.

# TABLE 2-1: Location Criteria Attributes

| ATTRIBUTE | EXPLANATION | POSSIBLE VALUES |
| :--- | :--- | :--- |
| accuracy | Indicates the overall level of accuracy for a location provider. | Criteria.ACCURACY_FINE or Criteria.ACCURACY_COARSE |
| altitudeRequired | Indicates whether a location provider needs to provide altitude information. | True or false |
| bearingRequired | Indicates whether a location provider needs to provide bearing (the direction being traveled) information. | True or false |
| bearingAccuracy | Required accuracy for bearing information. | Criteria.ACCURACY_HIGH or Criteria.ACCURACY_LOW |
| costAllowed | Indicates whether the location provider is allowed to cost the user money. | True or false |
| horizontalAccuracy | Required accuracy for latitude and longitude values. | Criteria.ACCURACY_LOW, Criteria.ACCURACY_MEDIUM, or Criteria.ACCURACY_HIGH |
| powerRequirement | Amount of battery power required by the location provider. | Criteria.POWER_LOW, Criteria.POWER_MEDIUM, or Criteria.POWER_LOW |
| speedRequired | Indicates whether a location provider needs to provide speed information. | True or false |
| speedAccuracy | Required accuracy for speed information. | Criteria.ACCURACY_HIGH or Criteria.ACCURACY_LOW |
| verticalAccuracy | Required accuracy for altitude information. | Criteria.ACCURACY_HIGH or Criteria.ACCURACY_LOW |