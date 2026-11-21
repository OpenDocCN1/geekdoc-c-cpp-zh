```
{
    double midDiagX1, midDiagY1; // data for determining the
    new subregions
    double midDiagX2, midDiagY2;
    int subImageX, subImageY;
    subImageX = pixelsX / 2; // concern the upper left quad.
    subImageY = pixelsY / 2;
    midDiagX1 = upperX + (subImageX - 1) * ownerFrame->stepx;
    midDiagY1 = upperY - (subImageY - 1) * ownerFrame->stepy;
    midDiagX2 = midDiagX1 + ownerFrame->stepx;
    midDiagY2 = midDiagY1 - ownerFrame->stepy;

    unique_ptr<unique_ptr<MandelRegion[]> > sub = make_unique<
    unique_ptr<MandelRegion[]>[]>(4);
    sub[UPPER_LEFT] = make_unique<MandelRegion>(upperX, upperY,
    midDiagX1, midDiagY1, imageX, imageY, subimageX, subimageY,
    ownerFrame);
    sub[UPPER_LEFT]->cornersiter[UPPER_LEFT] = cornersiter{
    UPPER_LEFT};
    sub[UPPER_RIGHT] = make_unique<MandelRegion> (midDiagX2,
    upperY, lowerX, midDiagY1, imageX + subimageX, imageY,
    pixelsX - subimageX, subimageY, ownerFrame);
    sub[UPPER_RIGHT]->cornersiter[UPPER_RIGHT] = cornersiter{
    UPPER_RIGHT};
    sub[LOWER_LEFT] = make_unique<MandelRegion>(upperX, midDiagY2,
    midDiagX1, lowerY, imageX, imageY + subimageY, subimageX,
    pixelsY - subimageY, ownerFrame);
    sub[LOWER_LEFT]->cornersiter[LOWER_LEFT] = cornersiter{
    LOWER_LEFT};
    sub[LOWER_RIGHT] = make_unique<MandelRegion> (midDiagX2,
    midDiagY2, lowerX, lowerY, imageX + subimageX, imageY +
    subimageY, pixelsX - subimageX, pixelsY - subimageY,
    ownerFrame);
    sub[LOWER_RIGHT]->cornersiter[LOWER_RIGHT] = cornersiter{
    LOWER_RIGHT};

    for (int i = 0; i < 4; i++)
    q.append(move(sub[i]));
    ownerFrame->regionSplit ();
}
...
```

The CPU code is a straightforward nested loop, iterating over all the possible pixels of a region in sequence. The GPU code, administered by the hostFE() function shown in Listing 11.9, is nearly identical to the code shown in Listing 6.45. The single most significant difference between the two programs is in device memory management: whereas in Listing 6.45, a single allocation and deallocation are required for the one-time kernel launch, in this section, multiple kernel