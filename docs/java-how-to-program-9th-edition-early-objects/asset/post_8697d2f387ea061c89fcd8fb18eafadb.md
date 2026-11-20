
// Fig. 31.18: BlackjackGameJFrame.java
// Blackjack game that uses the Blackjack Web Service.
package com.deitel.blackjack.client;

import com.deitel.blackjack.Blackjack;
import com.deitel.blackjack.BlackjackService;

import java.awt.Color;
import java.util.ArrayList;
import javax.swing.ImageIcon;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.xml.ws.BindingProvider;

public class BlackjackGameJFrame extends javax.swing.JFrame
{
   private String playerCards;
   private String dealerCards;
   private ArrayList<JLabel> cardboxes; // list of card image JLabels
   private int currentPlayerCard; // player's current card number
   private int currentDealerCard; // blackjackProxy's current card number
   private BlackjackService blackjackService; // used to obtain proxy
   private Blackjack blackjackProxy; // used to access the web service

   // enumeration of game states
   private enum GameStatus
   {
      PUSH, // game ends in a tie
      LOSE, // player loses
      WIN, // player wins
      BLACKJACK // player has blackjack
   } // end enum GameStatus

   // no-argument constructor
   public BlackjackGameJFrame()
   {
      initComponents();

      // due to a bug in NetBeans, we must change the JFrame's background
      // color here rather than in the designer
      getContentPane().setBackground( new Color( 0, 180, 0 ) );

      // initialize the blackjack proxy
      try
      {
         // create the objects for accessing the Blackjack web service
         blackjackService = new BlackjackService();
         blackjackProxy = blackjackService.getBlackjackPort();

         // enable session tracking
         ( (BindingProvider) blackjackProxy ).getRequestContext().put(
            BindingProvider.SESSION_MAINTAIN_PROPERTY, true );
      } // end try
      catch ( Exception e )
      {
         e.printStackTrace();
      } // end catch

      // add JLabels to cardBoxes ArrayList for programmatic manipulation
      cardboxes = new ArrayList<JLabel>() ;
      cardboxes.add( dealerCard1Label );
      cardboxes.add( dealerCard2Label );
      cardboxes.add( dealerCard3Label );
      cardboxes.add( dealerCard4Label );
      cardboxes.add( dealerCard5Label );
      cardboxes.add( dealerCard6Label );
      cardboxes.add( dealerCard7Label );
      cardboxes.add( dealerCard8Label );
      cardboxes.add( dealerCard9Label );
      cardboxes.add( dealerCard10Label );
      cardboxes.add( dealerCard11Label );
      cardboxes.add( playerCard1Label );
      cardboxes.add( playerCard2Label );
      cardboxes.add( playerCard3Label );
      cardboxes.add( playerCard4Label );
      cardboxes.add( playerCard5Label );
      cardboxes.add( playerCard6Label );
      cardboxes.add( playerCard7Label );
      cardboxes.add( playerCard8Label );
      cardboxes.add( playerCard9Label );
      cardboxes.add( playerCard10Label );
      cardboxes.add( playerCard11Label );
   } // end constructor

   // play the dealer's hand
   private void dealerPlay()
   {
      try
      {
         // while the value of the dealers' hand is below 17
         // the dealer must continue to take cards
         String[] cards = dealerCards.split( " " );

         // display dealer's cards
         for ( int i = 0; i < cards.length; i++ )
         {
            displayCard( i, cards[ i ] );
         }

         while ( blackjackProxy.getHandValue( dealerCards ) < 17 )
         {
            String newCard = blackjackProxy.dealCard(); // deal new card
            dealerCards += " " + newCard; // deal new card
            displayCard( currentDealerCard, newCard );
            ++currentDealerCard;
            JOptionPane.showMessageDialog( this, "Dealer takes a card",
               "Dealer's turn", JOptionPane.PLAIN_MESSAGE );
         } // end while

         int dealersTotal = blackjackProxy.getHandValue( dealerCards );
         int playersTotal = blackjackProxy.getHandValue( playerCards );

         // if dealer busted, player wins
         if ( dealersTotal > 21 )
         {
            gameOver( GameStatus.WIN );
            return;
         } // end if

         // if dealer and player are below 21
         // higher score wins, equal scores is a push
         if ( dealersTotal > playersTotal )
         {
            gameOver( GameStatus.LOSE );
         }
         else if ( dealersTotal < playersTotal )
         {
            gameOver( GameStatus.WIN );
         }
         else
         {
            gameOver( GameStatus.PUSH );
         }
      } // end try
      catch ( Exception e )
      {
         e.printStackTrace();
      } // end catch
   } // end method dealerPlay

   // displays the card represented by cardValue in specified JLabel
   private void displayCard( int card, String cardValue )
   {
      try
      {
         // retrieve correct JLabel from cardBoxes
         JLabel displayLabel = cardboxes.get( card );

         // if string representing card is empty, display back of card
         if ( cardValue.equals( "" ) )
         {
            displayLabel.setIcon( new ImageIcon( getClass().getResource(
               "/com/deitel/java/blackjackclient/" +
               "blackjack_images/cardback.png" ) ) );
            return;
         } // end if

         // retrieve the face value of the card
         String face = cardValue.substring( 0, cardValue.indexOf( " " ) );
         // retrieve the suit of the card
         String suit =
            cardValue.substring( cardValue.indexOf( " " ) + 1 );
         char suitLetter; // suit letter used to form image file
         switch ( Integer.parseInt( suit ) )
         {
            case 0: // hearts
               suitLetter = 'h';
               break;
            case 1: // diamonds
               suitLetter = 'd';
               break;
            case 2: // clubs
               suitLetter = 'c';
               break;
            default: // spades
               suitLetter = 's';
               break;
         } // end switch
         // set image for displayLabel
         displayLabel.setIcon( new ImageIcon( getClass().getResource(
            "/com/deitel/java/blackjackClient/blackjack_images/" +
            face + suitLetter + ".png" ) ) );
      } // end try
      catch ( Exception e )
      {
         e.printStackTrace();
      } // end catch
   } // end method displayCard

   // displays all player cards and shows appropriate message
   private void gameOver( GameStatus winner )
   {
      String[] cards = dealerCards.split( "\\t" );
      // display blackjackProxy's cards
      for ( int i = 0; i < cards.length; i++ )
      {
         displayCard( i, cards[ i ] );
      }
      // display appropriate status image
      if ( winner == GameStatus.WIN )
      {
         statusLabel.setText( "You win!" );
      }
      else if ( winner == GameStatus.LOSE )
      {
         statusLabel.setText( "You lose." );
      }
      else if ( winner == GameStatus.PUSH )
      {
         statusLabel.setText( "It's a push." );
      }
      else // blackjack
      {
         statusLabel.setText( "Blackjack!" );
      }

      // display final scores
      int dealersTotal = blackjackProxy.getHandValue( dealerCards );
      int playersTotal = blackjackProxy.getHandValue( playerCards );
      dealerTotalLabel.setText( "Dealer: " + dealersTotal );
      playerTotalLabel.setText( "Player: " + playersTotal );

      // reset for new game
      standButton.setEnabled( false );
      hitButton.setEnabled( false );
      dealButton.setEnabled( true );
   } // end method gameOver

   // The initComponents method is autogenerated by NetBeans and is called
   // from the constructor to initialize the GUI. This method is not shown
   // here to save space. Open BlackjackGameFrame.java in this
   // example's folder to view the complete generated code

   // handles dealButton click
   private void dealButtonActionPerformed(
      java.awt.event.ActionEvent evt )
   {
      String card; // stores a card temporarily until it's added to a hand

      // clear card images
      for ( int i = 0; i < cardboxes.size(); i++ )
      {
         cardboxes.get( i ).setIcon( null );
      }

      statusLabel.setText( "" );
      dealerTotalLabel.setText( "" );
      playerTotalLabel.setText( "" );

      // create a new, shuffled deck on remote machine
      blackjackProxy.shuffle();


      // deal two cards to player
      playerCards = blackjackProxy.dealCard( 0 ); // add first card to hand
      displayCard( 11, playerCards ); // display first card
      card = blackjackProxy.dealCard(0); // deal second card
      displayCard( 12, card ); // display second card
      playerCards += "\t" + card; // add second card to hand

      // deal two cards to blackjackProxy, but only show first
      dealerCards = blackjackProxy.dealCard(); // add first card to hand
      displayCard( 0, dealerCards ); // display first card
      card = blackjackProxy.dealCard(); // deal second card
      displayCard( 1, "\t" ); // display back of card
      dealerCards += "\t" + card; // add second card to hand

      standButton.setEnabled( true );
      hitButton.setEnabled( true );
      dealButton.setEnabled( false );

      // determine the value of the two hands
      int dealersTotal = blackjackProxy.getHandValue( dealerCards );
      int playersTotal = blackjackProxy.getHandValue( playerCards );

      // if hands both equal 21, it is a push
      if ( playersTotal == dealersTotal && playersTotal == 21 )
      {
         gameOver( GameStatus.PUSH );
      }
      else if ( dealersTotal == 21 ) // blackjackProxy has blackjack
      {
         gameOver( GameStatus.LOSE );
      }
      else if ( playersTotal == 21 ) // blackjack
      {
         gameOver( GameStatus.BLACKJACK );
      }

      // next card for blackjackProxy has index 2
      currentDealerCard = 2;

      // next card for player has index 13
      currentPlayerCard = 13;
   } // end method dealButtonActionPerformed

   // handles standButton click
   private void hitButtonActionPerformed(
      java.awt.event.ActionEvent evt )
   {
      // get player another card
      String card = blackjackProxy.dealCard(); // deal new card
      playerCards += "\t" + card; // add card to hand

      // update GUI to display new card
      displayCard( currentPlayerCard, card );
      ++currentPlayerCard;

      // determine new value of player's hand
      int total = blackjackProxy.getHandValue( playerCards );
