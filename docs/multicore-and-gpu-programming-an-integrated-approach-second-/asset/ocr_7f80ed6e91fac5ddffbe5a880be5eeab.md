If the condition is satisfied, the pixels of the regions are calculated by calling the `MandelRegion::compute()` method. Otherwise, the region is split into four equally sized subregions (lines 269–296) which are appended into the work queue. The information for the four corners of the parent region is preserved in the new `MandelRegion` instances via lines 282, 285, 288, and 291.

The `MandelRegion::compute()` method (lines 186–228) performs the calculation on either the GPU (lines 194–212) or the CPU (lines 214–227), according to a thread-supplied parameter (`onGPU`).

# Listing 11.8: The core part of the `MandelRegion` class, which is responsible for carrying out the computations.

```
// File : mandelbrot_hybrid/mandelregion.cpp
...
void MandelRegion::compute (bool onGPU)
{
	double stepX = ownerframe->stepX;
	double stepY = ownerframe->stepY;
	QImage *img = ownerframe->img;
	int MAXRAY = ownerframe->MAXITER;

	if (onGPU)
	{
		unsigned int *h_res;
		pitch;

		hostFE (upperY, upperY, lowerX, lowerY, pixelsX, pixelsY, &
			h_res, &pitch, MAXRAY);

		pitch /= sizeof (int);

		// copy results into QImage object
		for (int i = 0; i < pixelsX; i++)
			for (int j = 0; j < pixelsY; j++)
			{
				int color = h_res[i * pitch + i];
				if (color == MAXRAY)
					img->setPixel (imageX + i, imageY + j, qRgb (0, 0, 0));
				else
					img->setPixel (imageX + i, imageY + j, colormap[color]);
			}
	}
	else // CPU execution
	{
		for (int i = 0; i < pixelsX; i++)
			for (int j = 0; j < pixelsY; j++)
			{
				double tempx, tempy;
				tempx = upperX + i * stepX;
				tempy = upperY - j * stepY;
			}
	}

```