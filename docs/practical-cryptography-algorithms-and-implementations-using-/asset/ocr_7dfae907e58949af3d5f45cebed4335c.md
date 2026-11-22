```
for(int r = 0; r < 4; r ++)
{
    temp[r] = Mul(InvColMixMatrix[r] [0],
    (state[0] [c]) )
    ^ Mul(InvColMixMatrix[r]
    [1], (state[1] [c]))
    ^ Mul(InvColMixMatrix[r]
    [2], (state[2] [c]))
    ^ Mul(InvColMixMatrix[r]
    [3],(state[3] [c]));
}

state[0] [c] = temp[0];
state[1] [c] = temp[1];
state[2] [c] = temp[2];
state[3] [c] = temp[3];
}
```

```
void AES::MixColumns()
{
byte temp[4];
for(int c = 0; c < Nb; c ++)
{
//4 rows and Nb columns to store temp mix
//col value
for(int r = 0; r < 4; r ++)
{
    temp[r] = Mul(ColMixMatrix[r] [0],
    (state[0] [c]) )
    ^ Mul(ColMixMatrix[r]
    [1], (state[1] [c]))
    ^ Mul(ColMixMatrix[r]
    [2], (state[2] [c]))
    ^ Mul(ColMixMatrix[r]
    [3],(state[3] [c]));
}

state[0] [c] = temp[0];
state[1] [c] = temp[1];
state[2] [c] = temp[2];
state[3] [c] = temp[3];
}
}
```

```
void AES::InvShiftRows()
```