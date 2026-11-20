```
// Fig. 16.21: Validate.java
// Validate user information using regular expressions.
import java.util.Scanner;

public class Validate
{
   public static void main( String[] args )
   {
      // get user input
      Scanner scanner = new Scanner( System.in );
      System.out.print( "Please enter first name:" );
      String firstName = scanner.nextLine();
      System.out.print( "Please enter last name:" );
      String lastName = scanner.nextLine();
      System.out.print( "Please enter address:" );
      String address = scanner.nextLine();
      System.out.print( "Please enter city:" );
      String city = scanner.nextLine();
      System.out.print( "Please enter state:" );
      String state = scanner.nextLine();
      System.out.print( "Please enter zip:" );
      String zip = scanner.nextLine();
      System.out.print( "Please enter phone:" );
      String phone = scanner.nextLine();

      // validate user input and display error message
      System.out.printf( "\nValidate Result:" );

      if ( !ValidateInput.validateFirstName( firstName ) )
         System.out.print( "\nInvalid first name" );
      else if ( !ValidateInput.validateLastName( lastName ) )
         System.out.print( "\nInvalid last name" );
      else if ( !ValidateInput.validateAddress( address ) )
         System.out.print( "\nInvalid address" );
      else if ( !ValidateInput.validateCity( city ) )
         System.out.print( "\nInvalid city" );
      else if ( !ValidateInput.validateState( state ) )
         System.out.print( "\nInvalid state" );
      else if ( !ValidateInput.validateZip( zip ) )
         System.out.print( "\nInvalid zip code" );
      else if ( !ValidateInput.validatePhone( phone ) )
         System.out.print( "\nInvalid phone number" );
      else
         System.out.print( "\nValid input. Thank you." );
   } // end main
} // end class Validate
```

Please enter first name:
Jane
Please enter last name:
Doe
Please enter address:
123 Some Street

Fig. 16.21 | Inputs and validates data from user using the ValidateInput class. (Part 1 of 2).