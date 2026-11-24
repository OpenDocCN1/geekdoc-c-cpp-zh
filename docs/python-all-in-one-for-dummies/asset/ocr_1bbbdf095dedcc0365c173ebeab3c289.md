correct local time zone is Eastern Daylight Time. When you look at the output of the dates, the first one matches our time zone, as it should, and the times for the remaining dates are adjusted for different time zones.

If you’re thinking “Eek, what a complicated mess,” you won't get any argument from us. None of this strikes us as intuitive, easy, or in the general ballpark of fun. But if you're in a pinch and need some time zone information for your data, the coding techniques you've learned so far should get you want you need.

![](bbox=[0.175, 0.253, 0.235, 0.325])

If you research Python time zones online, you'll probably find that many people recommend using the arrow module rather than the datetime module. We don't get into all that here, because arrow isn't part of your initial Python installation and this book is hefty enough. (If we tried to cover everything, you'd need a wheelbarrow to carry the book around.)