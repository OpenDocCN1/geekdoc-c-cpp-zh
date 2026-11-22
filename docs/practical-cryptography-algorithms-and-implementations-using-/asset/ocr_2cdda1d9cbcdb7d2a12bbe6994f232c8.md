```
// Rotating the second rotor
if (count% 26 == 0) {
Rotor_Pairtrp = second_rotor.front();
second_rotor.erase(second_rotor.begin());
second_rotor.push_back(trp);
}

pos = (first_rotor[index]).second;
index = 0;
// Finding the specific position for each of the
character
for (vector <Rotor_Pair> :: iterator it = first_rotor.
begin(); it != first_rotor.end(); it++) {
if ((*it).first == pos) break;
else index++;
}

// Rotating the first rotor
Rotor_Pairtrp = first_rotor.front();
first_rotor.erase(first_rotor.begin());
first_rotor.push_back(trp);

ch = pos - 1 + 65;//Converting Decimal to ASCII
returntolower(ch);
}

void Enigma :: decrypt ()
{
// Input the data to decrypt
cout<< "Put a text to decrypt" <<endl;
string input, output;
getline(cin, input);
// Initializing the rotor settings
int count = 0;
for (vector < vector <Rotor_Pair> > :: iterator p =
all_rotors.begin(); p ! = all_rotors.end(); p++) {
if (count == 0) first_rotor = *p;
else if (count == 1) second_rotor = *p;
elsethird_rotor = *p;
count++;
}

display_rotors(); //Showing the rotor pairs
//For each input character, call "transpos_de"
function if found in alphabet set
for (string :: iterator it = input.begin(); it !=
input.end(); it++) {
```