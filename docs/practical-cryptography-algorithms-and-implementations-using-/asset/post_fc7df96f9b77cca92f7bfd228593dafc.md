
<< " and " << inHexVal
<< ", " << exKeyHexVal.str() << endl << endl << endl;
out.close();
}
else if (Nk > 6 && i % Nk == 4)
{
    ofstream out("keyval.txt", ios::app);
    out << i << " : not ok." << endl;
    out << "temp : " << chex << temp << endl;
    out << " sub : " << chex << SubWord(temp) << endl;
    out << "final : " << chex << ExpandedKey[i] << endl << endl << endl;
    out.close();
}
else
{
    ofstream out("keyval.txt", ios::app);
    out << dec << i << " : not ok : " << endl;
    out << "temp : " << chex << temp << endl;
    out << "W[i-nk] : " << hex << ExpandedKey[i - nk] << endl;
    out << "final : " << chex << ExpandedKey[i] << " and " << inHexVal << ", " << exKeyHexVal.str() << endl << endl << endl;
}
#endif // _DEBUG_
}

#ifdef _DEBUG_
void printState()
{
    ofstream out("enc_step.txt", ios::app);
    for (int i = 0; i < 4; i++)
    {
        for (int j = 0; j < Nb; j++)
        {
            out << hex << (int)state[i][j] << "";
        }
        out << endl;
    }
    out << endl << endl;
}
#endif // _DEBUG_

#ifdef _TEST_STATE_
void testState(int round)
{
    cout << round << endl;
    for (int i = 0; i < 4; i++)
    {
        int x;
        stest_fin >> x;
        for (int j = 0; j < Nb; j++)
        {
            string inpHexVal;
            std::stringstream exKeyHexVal;
            stest_fin >> inpHexVal;
            exKeyHexVal << hex << (int)state[i][j];
            if (x == round && inpHexVal == exKeyHexVal.str())
                cout << " ok";
            else
            {
                cout << " not ok " << inpHexVal << " " << exKeyHexVal.str() << endl;
            }
        }
        cout << endl;
    }
    cout << endl << endl;
}
#endif // _TEST_STATE_

void AES::Encrypt(string plainText)
{
    if ((plainText.length() % (4 * Nb)) != 0)
        plainText.append((4 * Nb) - (plainText.length() % (4 * Nb)), '\0');
    int count = 0;
    while (count < plainText.length())
    {
        // copy one block into state
        for (int c = 0; c < Nb; c++)
        {
            for (int r = 0; r < 4; r++)
                state[r][c] = plainText[count + (c * Nb) + r];
        }
        AddRoundKey(0);

#ifdef _DEBUG_
        cout << "After Add round Key 0" << endl;
        printState();
#endif // _DEBUG_

        int i;
        for (i = 1; i < Nr; i++)
        {
#ifdef _TEST_STATE_
            cout << i << endl;
            testState(i);
#endif // _TEST_STATE_
            SubBytes();
#ifdef _DEBUG_
            cout << "After Subbytes " << dec << i << endl;
            printState();
#endif // _DEBUG_

            ShiftRows();
#ifdef _DEBUG_
            cout << "After ShiftRows " << dec << i << endl;
            printState();
#endif // _DEBUG_

            MixColumns();
#ifdef _DEBUG_
            cout << "After MixColumns " << dec << i << endl;
            printState();
#endif // _DEBUG_

            AddRoundKey(i);
#ifdef _DEBUG_
            cout << "Add round Key " << i << endl;
            printState();
#endif // _DEBUG_
            // exit (1);
        }

        SubBytes();
#ifdef _DEBUG_
        cout << "Round Subbytes" << dec << i << endl;
        printState();
#endif // _DEBUG_

        ShiftRows();
#ifdef _DEBUG_
        cout << "Round ShiftRows" << dec << i << endl;
        printState();
#endif // _DEBUG_
        AddRoundKey(Nr);
#ifdef _DEBUG_
        cout << "Add round Key " << i << endl;
        printState();
#endif // _DEBUG_
#ifdef _TEST_STATE_
        // test(i);
        printState();
#endif // _TEST_STATE_
        cipherText = cipherText + ToString();
        count += 4 * Nb;
    }
}

string AES::GetCipherText()
{
    return cipherText;
}

string AES::ToString()
{
    string str;
    for (int c = 0; c < Nb; c++)
    {
        for (int r = 0; r < Nb; r++)
        {
            str.push_back(state[r][c]);
        }
    }
    return str;
}

void AES::Decrypt(string cipherText)
{
    if ((cipherText.length() % (4 * Nb)) != 0)
        cipherText.append((4 * Nb) - (cipherText.length() % (4 * Nb)), '\0');
    int count = 0;
    while (count < cipherText.length())
    {
        // copy one block into state
        for (int c = 0; c < Nb; c++)
        {
            for (int r = 0; r < 4; r++)
                state[r][c] = cipherText[count + (c * Nb) + r];
        }
        AddRoundKey(Nr);
#ifdef _DEBUG_D_
        cout << "After Add round Key 0" << endl;
        printState();
#endif // _DEBUG_D_

        int i;
        for (i = Nr - 1; i > 0; i--)
        {
#ifdef _TEST_STATE_
            cout << i << endl;
            testState(i);
#endif // _TEST_STATE_
            InvShiftRows();
#ifdef _DEBUG_D_
            cout << "After ShiftRows " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
            InvSubBytes();
#ifdef _DEBUG_D_
            cout << "After Subbytes " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
            AddRoundKey(i);
#ifdef _DEBUG_D_
            cout << "Add round Key " << i << endl;
            printState();
#endif // _DEBUG_D_
            InvMixColumns();
#ifdef _DEBUG_D_
            cout << "After MixColumns " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
        }
        InvSubBytes();
#ifdef _DEBUG_D_
        cout << "Round Subbytes" << dec << i << endl;
        printState();
#endif // _DEBUG_D_
        InvShiftRows();
#ifdef _DEBUG_D_
        cout << "Round ShiftRows" << dec << i << endl;
        printState();
#endif // _DEBUG_D_
        AddRoundKey(0);
#ifdef _DEBUG_D_
        cout << "Add round Key " << i << endl;
        printState();
#endif // _DEBUG_D_
#ifdef _TEST_STATE_
        // testState(i);
        printState();
#endif // _TEST_STATE_
        count += 4 * Nb;
    }
}

const byte AES::LogTable[256] = {
    0, 0, 25, 1, 50, 2, 26, 198, 75, 199, 27, 104, 51,
    238, 223, 3,
    100, 4, 224, 14, 52, 141, 129, 239, 76, 113, 8,
    200, 248, 105, 28, 193,
    125, 194, 29, 181, 249, 185, 39, 106, 77, 228, 166,
    114, 154, 201, 9, 120,
    101, 47, 138, 5, 33, 15, 225, 36, 18, 240, 130, 69,
    53, 147, 218, 142,
    150, 143, 219, 189, 54, 208, 206, 148, 19, 92, 210,
    241, 64, 70, 131, 56,
    102, 221, 253, 48, 191, 6, 139, 98, 179, 37, 226,
    152, 34, 136, 145, 16,
    126, 110, 72, 195, 163, 182, 30, 66, 58, 107, 40,
    84, 250, 133, 61, 186,
    43, 121, 10, 21, 155, 159, 94, 202, 78, 212, 172,
    229, 243, 115, 167, 87,
    175, 88, 168, 80, 244, 234, 214, 116, 79, 174, 233,
    213, 231, 230, 173, 232,
    44, 215, 117, 122, 235, 22, 11, 245, 89, 203, 95,
    176, 156, 169, 81, 160,
    127, 12, 246, 111, 23, 196, 73, 236, 216, 67, 31,
    45, 164, 118, 123, 183,
    204, 187, 62, 90, 251, 96, 177, 134, 59, 82, 161,
    108, 170, 85, 41, 157,
    151, 178, 135, 144, 97, 190, 220, 252, 188, 149,
    207, 205, 55, 63, 91, 209,
    83, 57, 132, 60, 65, 162, 109, 71, 20, 42, 158, 93,
    86, 242, 211, 71,
    68, 17, 146, 217, 35, 32, 46, 137, 180, 124, 184,
    38, 119, 153, 227, 165,
    103, 74, 237, 222, 197, 49, 254, 24, 13, 99, 140,
    128, 192, 247, 112, 7
};

const byte AES::ALogTable[256] = {
    1, 3, 5, 15, 17, 51, 85, 255, 26, 46, 114, 150,
    161, 248, 19, 53,
    95, 225, 56, 72, 216, 115, 149, 164, 247, 2, 6, 10,
    30, 34, 102, 170,
    229, 52, 92, 228, 55, 89, 235, 38, 106, 190, 217,
    112, 144, 171, 230, 49,
    83, 245, 4, 12, 20, 60, 68, 204, 79, 209, 104, 184,
    211, 110, 178, 205,
    76, 212, 103, 169, 224, 59, 77, 215, 98, 166, 241,
    8, 24, 40, 120, 136,
    131, 158, 185, 208, 107, 189, 220, 127, 129, 152,
    179, 206, 73, 219, 118, 154,
    181, 196, 87, 249, 16, 48, 80, 240, 11, 29, 39,
    105, 187, 214, 97, 163,
    254, 25, 43, 125, 135, 146, 173, 236, 47, 113, 147,
    174, 233, 32, 96, 160,
    251, 22, 58, 78, 210, 109, 183, 194, 93, 231, 50,
    86, 250, 21, 63, 65,
    195, 94, 226, 61, 71, 201, 64, 192, 91, 237, 44,
    116, 156, 191, 218, 117,
    159, 186, 213, 100, 172, 239, 42, 126, 130, 157,
    188, 223, 122, 142, 137, 128,
    155, 182, 193, 88, 232, 35, 101, 175, 234, 37, 111,
    177, 200, 67, 197, 84,
    252, 31, 33, 99, 165, 244, 7, 9, 27, 45, 119, 153,
    176, 203, 70, 202,
    69, 207, 74, 222, 121, 139, 134, 145, 168, 227, 62,
    66, 198, 81, 243, 14,
    18, 54, 90, 238, 41, 123, 141, 140, 143, 138, 133,
    148, 167, 242, 13, 23,
    57, 75, 221, 124, 132, 151, 162, 253, 28, 36, 108,
    180, 199, 82, 246, 1
};

const byte AES::Si_Box[256] = {
    82, 9, 106, -43, 48, 54, -91, 56, -65, 64, -93,
    -98, -127, -13, -41, -5,
    124, -29, 57, -126, -101, 47, -1, -121, 52, -114,
    67, 68, -60, -34, -23, -53,
    84, 123, -108, 50, -90, -62, 35, 61, -18, 76, -107,
    11, 66, -6, -61, 78,
    8, 46, -95, 102, 40, 39, 36, -78, 118, 91, -94,
    73, 109, -117, -47, 37,
    114, -8, -10, 100, -122, 104, -104, 22, -44, -92,
    92, -52, 93, 101, -74, -110,
    108, 112, 72, 80, -3, -19, -71, -38, 94, 21, 70,
    87, -89, -115, -99, -124,
    -112, -40, -85, 0, -116, -68, -45, 10, -9, -28, 88,
    5, -72, -77, -69, 6,
    -48, 44, 30, -113, -54, 63, 15, 2, -63, -81, -67,
    3, 1, 19, -118, 107,
    58, -111, 17, 65, 79, 103, -36, -22, -105, -14,
    -49, -50, -16, -76, -26, 115,
    -106, -84, 116, 34, -25, -83, 53, -123, -30, -7,
    55, -24, 28, 117, -33, 110,
    71, -15, 26, 113, 29, 41, -59, -119, 111, -73, 98,
    14, -86, 24, -66, 27,
    -4, 86, 62, 75, -58, -46, 121, 32, -102, -37, -64,
    -2, 120, -51, 90, -12,
    31, -35, -88, 51, -120, 7, -57, 49, -79, 18, 16,
    89, 39, -128, -20, 95,
    96, 81, 127, -87, 25, -75, 74, 13, 45, -27, 122,
    -97, -109, -55, -100, -17,
    -96, -32, 59, 77, -82, 42, -11, -80, -56, -21, -69,
    60, -125, 83, -103, 97,
    23, 43, 4, 126, -70, 119, -42, 38, -31, 105, 20,
    99, 85, 33, 12, 125
};

const byte AES::S_Box[256] = {
    99, 124, 119, 123, -14, 107, 111, -59, 48, 1, 103,
    43, -2, -41, -85, 118,
    -54, -126, -55, 125, -6, 89, 71, -16, -83, -44,
    -94, -81, -100, -92, 114, -64,
    -73, -3, -109, 38, 54, 63, -9, -52, 52, -91, -27,
    -15, 113, -40, 49, 21,
    4, -57, 35, -61, 24, -106, 5, -102, 7, 18, -128,
    -30, -21, 39, -78, 117,
    9, -125, 44, 26, 27, 110, 90, -96, 82, 59, -42,
    -77, 41, -29, 47, -124,
    83, -47, 0, -19, 32, -4, -79, 91, 106, -53, -66,
    57, 74, 76, 88, -49,
    -48, -17, -86, 5, 67, 77, 51, -123, 69, -7, 2,
    127, 80, 60, -97, -88,
    81, -93, 64, -113, -110, -99, 56, -11, -68, -74,
    -38, 33, 16, -1, -13, -46,
    -51, 12, 19, -20, 95, -105, 68, 23, -60, -89, 126,
    61, 100, 93, 25, 115,
    96, -127, 79, -36, 34, 42, -112, -120, 70, -18,
    -72, 20, -34, 94, 11, -37,
};
