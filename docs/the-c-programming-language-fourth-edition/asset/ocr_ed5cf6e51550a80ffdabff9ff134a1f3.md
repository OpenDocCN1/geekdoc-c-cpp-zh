Arithmetic involving durations with different representations is allowed as long as the combination makes sense (§35.2.4):

# duration<Rep,Period> (continued) (§iso.20.11.5)

r is a Rep; arithmetic is done in the common_type of the representations
d3=d+d2
contexpr
d3=d-d2
contexpr
d3=d%d2
contexpr
d2=d%r d2=d%.r.count(); contexpr
d2=d*x
x is a duration or a Rep; contexpr
d2=r*d
contexpr
d2=d/x x is a duration or a Rep; contexpr

Comparisons between and explicit conversion between durations with compatible representations are supported:

# duration<Rep,Period> (continued) (§iso.20.11.5)

d=zero()

The 0 for Rep: d=duration{duration_values<rep>::z ero()}; ptg10564057