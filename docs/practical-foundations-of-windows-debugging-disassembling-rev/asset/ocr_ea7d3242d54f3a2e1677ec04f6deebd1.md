| | |
| :--- | :--- |
| `[a] := 1`<br>`[b] := 1`<br>`[b] := [b] + [a] ; [b] = 2`<br>`; eax = 1`<br>`; ecx = 2`<br><br>`eax := eax + 1 ; eax = 2`<br>`[b] := [b] * 2 ; [b] = 4` | `mov dword ptr [a], 1`<br>`mov dword ptr [b], 1`<br>`mov eax, dword ptr [a]`<br>`mov ecx, dword ptr [b]`<br>`add ecx, eax`<br>`mov dword ptr [b], ecx`<br>`add eax, 1` |