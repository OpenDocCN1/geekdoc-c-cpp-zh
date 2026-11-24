```
## Defines an immutable rational number with common arithmetic operations.

class Fraction :
    ## Constructs a rational number initialized to zero or a user specified value.
    # @param numerator the numerator of the fraction (default is 0)
    # @param denominator the denominator of the fraction (cannot be 0)
    #
    def __init__ ( self, numerator = 0, denominator = 1 ) :
        # The denominator cannot be zero.
        if denominator == 0 :
            raise ZeroDivisionError( "Denominator cannot be zero." )

        # If the rational number is zero, set the denominator to 1.
        if numerator == 0 :
            self._numerator = 0
            self._denominator = 1

        # Otherwise, store the rational number in reduced form.
        else :
            # Determine the sign.
            if ( numerator < 0 and denominator > 0 ) or \
               numerator > 0 and denominator < 0 ) :
                sign = -1
            else :
                sign = 1

            # Reduce to smallest form.
            a = abs( numerator )
            b = abs( denominator )
            while a % b != 0 :
                temp = a
                a = b
                b = temp % b

            self._numerator = abs( numerator ) // b * sign
            self._denominator = abs( denominator ) // b

    # Adds a fraction to this fraction.
    # @param rhsValue the right-hand side fraction
    # @return a new Fraction object resulting from the addition
    def __add__ ( self, rhsValue ) :
        num = ( self._numerator * rhsValue._denominator +
                self._denominator * rhsValue._numerator )
        den = self._denominator * rhsValue._denominator
        return Fraction( num, den )

    # Subtracts a fraction from this fraction.
    # @param rhsValue the right-hand side fraction
    # @return a new Fraction object resulting from the subtraction
    def __sub__ ( self, rhsValue ) :
        num = ( self._numerator * rhsValue._denominator -
                self._denominator * rhsValue._numerator )
        den = self._denominator * rhsValue._denominator
        return Fraction( num, den )
```