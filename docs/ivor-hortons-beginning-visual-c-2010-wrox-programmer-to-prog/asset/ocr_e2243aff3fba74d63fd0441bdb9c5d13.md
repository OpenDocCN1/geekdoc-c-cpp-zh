```
// Lambda expression to create an image row
std::function<void(HDCs, int)> rowCalc = [&] (HDC& memDC, int yLocal)
{
    double zReal(0.0), cReal(0.0);
    double zImaginary(imaginaryMax - yLocal*imaginaryScale);
    double cImaginary(zImaginary);
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
        zReal = cReal = minReal + x*realScale;
        // Set current pixel color based on n
        SetPixel(memDC, x, 0, Color(IteratePoint(zReal, zImaginary, cReal, cImaginary)));
    }
    for(int y = 1 ; y < imageHeight ; y += 2)    // Iterate over image rows
    {
        Concurrency::parallel_invoke([&] {rowCalc(memDC1, y-1);}, [&] {rowCalc(memDC2, y);});
        // Transfer pixel rows to client area device context
        BitBlt(hdc, 0, y-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
        BitBlt(hdc, 0, y, imageWidth, 1, memDC2, 0, 0, SRCCOPY);
    }
    // If there's an odd number of rows, take care of the last one
    if(imageHeight%2 == 1)
    {
        rowCalc(memDC1, imageHeight-1);
        BitBlt(hdc, 0, imageHeight-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
    }
    SelectObject(memDC1, oldBmp1);
    SelectObject(memDC2, oldBmp2);
    DeleteObject(bmp1);    // Delete bitmap 1
    DeleteObject(bmp2);    // Delete bitmap 2
    DeleteDC(memDC1);    // and our working DC 1
    DeleteDC(memDC2);    // and our working DC 2
    ReleaseDC(hWnd, hdc);    // Release client area DC
}
```

The bits that are new or changed from the DrawSet() function are shown in bold. You can see that there's quite a lot that's different from the original version of the function. You now create two memory DCs and two bitmaps, one for each of two parallel tasks. If you have four cores in your computer, you can create four of each of these.

The code for each task to run in parallel is the same, so rather than repeating the code in each of the arguments to parallel_invoke, you define a function variable, rowCalc, to encapsulate it. This uses the function template that I introduced in Chapter 10, defined in the functional header. The arguments to the rowCalc object are a memory DC and a value for yLocal, which will be the row index for the row to be calculated. The variables storing the components of Z and c are now inside the rowCalc function because these cannot be shared between parallel processes. The rowCalc function iterates over the pixels in a row, as before, and sets the pixel color in the memory DC that is passed to it, using the value returned by IteratePoint().

In the loop over rows that is indexed by y, y now starts at 1 and proceeds in steps of 2 because you are going to compute rows y and y–1 in parallel. You do this with the call to the parallel_invoke algorithm. The arguments to the algorithm are lambda expressions that call rowCalc with arguments that select the DC and the y value to be used. When the parallel_invoke algorithm returns, you transfer the pixels from each memory DC to the window DC, hdc, serially.