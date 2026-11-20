The definitions of the functions of the class candidateType are given next.

To set the votes of a particular region, the region number and the number of votes are passed as parameters to the function setVotes. Because an array index starts at 0, region 1 corresponds to the array component at position 0, and so on. Therefore, to set the value of the correct array component, 1 is subtracted from the region. The definition of the function setVotes is:

```
void candidateType::setVotes(int region, int votes)
{
    votesByRegion[region - 1] = votes;
}
```

To update the votes for a particular region, the region number and the number of votes for that region are passed as parameters. The votes are then added to the region's previous value. The definition of the function updateVotesByRegion is:

```
void candidateType::updateVotesByRegion(int region, int votes)
{
    votesByRegion[region - 1] = votesByRegion[region - 1] + votes;
}
```

The definitions of the functions calculateTotalVotes, getTotalVotes, printData, and the default constructor are quite straightforward and are given next.

```
void candidateType::calculateTotalVotes()
{
    int i;
    totalVotes = 0;
    for (i = 0; i < NO_OF_REGIONS; i++)
        totalVotes += votesByRegion[i];
}
```

```
int candidateType::getTotalVotes() const
{
    return totalVotes;
}
```

```
void candidateType::printData() const
{
    cout << left
         << setw(8) << firstName << " "
         << setw(8) << lastName << " ";
    cout << right;
    for (int i = 0; i < NO_OF_REGIONS; i++)
        cout << setw(8) << votesByRegion[i] << " ";
    cout << setw(7) << totalVotes << endl;
}
```