```
105 ++currentDealerCard;
106 JOptionPane.showMessageDialog( this, "Dealer takes a card",
107 "Dealer's turn", JOptionPane.PLAIN_MESSAGE );
108 } // end while
109
110 int dealersTotal = blackjackProxy.getHandValue( dealerCards );
111 int playersTotal = blackjackProxy.getHandValue( playerCards );
112
113 // if dealer busted, player wins
114 if ( dealersTotal > 21 )
115 {
116 gameOver( GameStatus.WIN );
117 return;
118 } // end if
119
120 // if dealer and player are below 21
121 // higher score wins, equal scores is a push
122 if ( dealersTotal > playersTotal )
123 {
124 gameOver( GameStatus.LOSE );
125 }
126 else if ( dealersTotal < playersTotal )
127 {
128 gameOver( GameStatus.WIN );
129 }
130 else
131 {
132 gameOver( GameStatus.PUSH );
133 }
134 } // end try
135 catch ( Exception e )
136 {
137 e.printStackTrace();
138 } // end catch
139 } // end method dealerPlay
140
141 // displays the card represented by cardValue in specified JLabel
142 private void displayCard( int card, String cardValue )
143 {
144 try
145 {
146 // retrieve correct JLabel from cardBoxes
147 JLabel displayLabel = cardboxes.get( card );
148
149 // if string representing card is empty, display back of card
150 if ( cardValue.equals( "" ) )
151 {
152 displayLabel.setIcon( new ImageIcon( getClass().getResource(
153 "/com/deitel/java/blackjackclient/" +
154 "blackjack_images/cardback.png" ) ) );
155 return;
156 } // end if
```