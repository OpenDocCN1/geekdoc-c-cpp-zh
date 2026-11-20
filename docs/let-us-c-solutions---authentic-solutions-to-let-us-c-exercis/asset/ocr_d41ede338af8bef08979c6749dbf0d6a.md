```
float red, green, blue ;
float white, cyan, magenta, yellow, black ;
float max ;
printf ( "\nEnter Red, Green, Blue values (0 to 255): " ) ;
scanf ( "%f %f %f", &red, &green, &blue ) ;
if ( red == 0 && green == 0 & blue == 0 )
{
cyan = magenta = yellow = 0 ;
black = 1 ;
}
else
{
red = red / 255 ;
green = green / 255 ;
blue = blue / 255 ;
max = red ;
if ( green > max )
if ( blue > max )
max = blue ;
max = blue ;
white = max ;
cyan = ( white - red ) / white ;
magenta = ( white - green ) / white ;
yellow = ( white - blue ) / white ;
black = 1 - white ;
}
printf ( "CMYK = %f %f %f %f\n", cyan, magenta, yellow, black ) ;
return 0 ;
}
```

(c) A certain grade of steel is graded according to the following conditions:

+   (i) Hardness must be greater than 50
+   (ii) Carbon content must be less than 0.7
+   (iii) Tensile strength must be greater than 5600

The grades are as follows:

+   Grade is 10 if all three conditions are met
+   Grade is 9 if conditions (i) and (ii) are met
+   Grade is 8 if conditions (ii) and (iii) are met
+   Grade is 7 if conditions (i) and (iii) are met