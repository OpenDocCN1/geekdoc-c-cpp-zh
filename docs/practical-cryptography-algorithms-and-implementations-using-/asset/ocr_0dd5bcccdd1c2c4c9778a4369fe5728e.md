```
ExpandedKey.resize(Nk*(Nr+1));

#ifdef _TEST_STATE_
stest_fin.open("128_enc_test.txt", ios::in);
if(!stest_fin )
{
    cout << "Cannot not open" << endl;
    exit(1);
}
#endif//_Debug_

#ifdef _KEY_TEST_
in.open("128_key_test.txt", ios::in);
if(!in )
{
    cout << "Cannot not open" << endl;
    exit(1);
}
#endif//_Debug_
KeyExpansion(key);
}

void AES::KeyExpansion(string key)
{
    word temp;
    for(int i = 0; i < Nk; i ++)
    {
        ExpandedKey [i] = ((unsigned char) key[4*i]
        < 24 ) |
        ((unsigned char)
        key[4*i+1] << 16 ) |
        ((unsigned char)
        key[4*i+2]<8 ) |
        ((unsigned char)
        key[4*i+3]);
        cout << hex << ExpandedKey[i] << endl;
    }
    for(int i = Nk; i < Nb*(Nr+1); i++)
    {
        temp = ExpandedKey[i-1];
        if(i% Nk == 0)
        {
            temp = SubWord(RotWord(temp)) ^
            (Rcon[i/Nk] << 24 );
        }
        else if(Nk > 6 && i%Nk == 4)
```