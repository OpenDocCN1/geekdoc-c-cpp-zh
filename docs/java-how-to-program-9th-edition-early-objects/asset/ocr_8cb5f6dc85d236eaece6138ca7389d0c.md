```
```java
// control thread's execution
public void run()
{
   // send client its mark (X or O), process messages from client
   try
   {
      displayMessage( "Player " + mark + " connected\n" );
      output.format( "%s\n", mark ); // send player's mark
      output.flush(); // flush output

      // if player X, wait for another player to arrive
      if ( playerNumber == PLAYER_X )
      {
         output.format( "%s\n%s", "Player X connected",
            "Waiting for another player\n" );
         output.flush(); // flush output

         gameLock.lock(); // lock game to wait for second player

         try
         {
            while ( suspended )
            {
               otherPlayerConnected.await(); // wait for player 0
            } // end while
         } // end try
         catch ( InterruptedException exception )
         {
            exception.printStackTrace();
         } // end catch

         finally
         {
            gameLock.unlock(); // unlock game after second player
         } // end finally

         // send message that other player connected
         output.format( "Other player connected. Your move.\n" );
         output.flush(); // flush output
      } // end if

      else
      {
         output.format( "Player O connected, please wait\n" );
         output.flush(); // flush output
      } // end else

      // while game not over
      while ( !isGameOver() )
      {
         int location = 0; // initialize move location

         if ( input.hasNext() )
            location = input.nextInt(); // get move location
```
```