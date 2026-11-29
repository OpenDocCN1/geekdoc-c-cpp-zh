| Operation | Yields | Effect |
|---|---|---|
| `timepoint t` | `timepoint` | Default constructor; creates a timepoint representing the epoch |
| `timepoint t(tp2)` | `timepoint` | Creates a timepoint equivalent to tp2 (the duration unit might be finer grained) |
| `timepoint t(d)` | `timepoint` | Creates a timepoint having duration d after the epoch |
| `time_point_cast<C,D>(tp)` | `timepoint` | Converts tp into a timepoint with clock C and duration D (which might be more coarse grained) |
| `tp += d`<br>`tp -= d` | `timepoint`<br>`timepoint` | Adds duration d to the current timepoint tp<br>Subtracts duration d from the current timepoint tp |
| `tp + d` | `timepoint` | Returns a new timepoint of tp with duration d added |
| `d + tp` | `timepoint` | Returns a new timepoint of tp with duration d added |
| `tp - d` | `timepoint` | Returns a new timepoint of tp with duration d subtracted |
| `tp1 - tp2` | `duration` | Returns the duration between timepoints tp1 and tp2 |
| `tp1 == tp2` | `bool` | Returns whether timepoint tp1 is equal to timepoint tp2 |
| `tp1 != tp2` | `bool` | Returns whether timepoint tp1 differs from timepoint tp2 |
| `tp1 < tp2` | `bool` | Returns whether timepoint tp1 is before timepoint tp2 |
| `tp1 <= tp2` | `bool` | Returns whether timepoint tp1 is not after timepoint tp2 |
| `tp1 > tp2` | `bool` | Returns whether timepoint tp1 is after timepoint tp2 |
| `tp1 >= tp2` | `bool` | Returns whether timepoint tp1 is not before timepoint tp2 |
| `tp.time_since_epoch()` | `duration` | Returns the duration between the epoch and timepoint tp |
| `timepoint::min()` | `timepoint` | Returns the first possible timepoint of type timepoint |
| `timepoint::max()` | `timepoint` | Returns the last possible timepoint of type timepoint |