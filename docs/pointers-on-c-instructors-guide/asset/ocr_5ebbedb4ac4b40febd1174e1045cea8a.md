```
return m;
}
```

# Solution 7.2b

4. This problem is interesting because the argument list terminates itself, the problem does not require any named arguments, but the `stdarg` macros do. Watch for the limiting case of no arguments at all.

```
/*
** Return the largest value from the argument list. The list is terminated by a
** negative value.
*/
#include <stdarg.h>
int
max_list( int first_arg, ... )
{
	va_list var_arg;
	int max = 0;
	/* Get the first arg if there is one and save it as the max.
	*/
	if( first_arg > 0 ) {
		int this_arg;
		max = first_arg;
		/* Get the remaining arguments and save each one if it is
		** greater than the current max.
		*/
		va_start( var_arg, first_arg );
		while( ( this_arg = va_arg( var_arg, int ) ) >= 0 )
			if( this_arg > max )
				max = this_arg;
		va_end( var_arg );
	}
	return max;
}
```

# Solution 7.4

5. This is ambitious even in its stripped down form, primarily because of the concept of parsing the format string. This solution chooses to ignore undefined format codes. The test in the switch statement takes care of format strings that end with a %.