

## 31.9.1 创建 Blackjack Web 服务

下一个示例是一个 Web 服务，可协助您开发 Blackjack 纸牌游戏。Blackjack Web 服务（图 31.17）提供 Web 方法，用于洗牌、从牌堆中发牌以及评估一手牌。介绍完 Web 服务后，我们将使用它作为 Blackjack 游戏的庄家（图 31.18）。Blackjack Web 服务使用 HttpSession 对象为每个客户端应用程序维护一副独特的牌。多个客户端可以同时使用该服务，但特定客户端发出的 Web 方法调用仅使用存储在该客户端会话中的牌。本示例使用以下 Blackjack 规则：

庄家和玩家各发两张牌。玩家的牌明发。庄家的牌只有第一张明发。每张牌都有点数。编号为 2 到 10 的牌点数为其面值。J、Q、K 各算 10 点。A 可以算 1 点或 11 点——取决于哪个值对玩家更有利（我们很快就会看到）。如果玩家的两张初始牌之和为 21（即玩家发到一张点数为 10 的牌和一张 A，在这种情况下 A 算 11 点），则玩家拥有“Blackjack”并立即获胜——前提是庄家也没有 Blackjack（否则会出现“平局”，即平手）。否则，玩家可以开始逐张补牌。这些牌均明发，玩家决定何时停止补牌。如果玩家“爆牌”（即玩家的牌点数之和超过 21），游戏结束，玩家输掉。当玩家对当前手牌满意时，玩家“停牌”（即停止补牌），庄家的隐藏牌被揭晓。如果庄家的总点数为 16 或以下，庄家必须再补一张牌；否则，庄家必须停牌。庄家必须继续补牌，直到庄家的牌点数之和大于或等于 17。如果庄家超过 21 点，玩家获胜。否则，点数较高的一方获胜。如果庄家和玩家的点数相同，游戏为“平局”，无人获胜。庄家手中 A 的点数取决于庄家的其他牌以及赌场的庄家规则。通常，庄家在点数为 16 或以下时必须补牌，在点数为 17 或以上时必须停牌。但是，对于“软”17（即一手包含一张按 11 点计算的 A，总点数为 17 的牌），有些赌场要求庄家补牌，有些要求庄家停牌（我们要求庄家停牌）。这种牌被称为“软 17”，因为再补一张牌不会导致爆牌。

Web 服务（图 31.17）将每张牌存储为一个 String，由表示牌面的数字 1–13（分别代表 A 到 K）、一个空格以及表示花色的数字 0–3（分别代表红心、方块、梅花和黑桃）组成。例如，梅花 J 表示为“11 2”，红心 2 表示为“2 0”。要创建并部署此 Web 服务，请按照我们在 31.6.2–31.6.3 节中为 WelcomeSOAP 服务介绍的步骤操作。

```
// Fig. 31.17: Blackjack.java
// Blackjack web service that deals cards and evaluates hands
package com.deitel.blackjack;

import com.sun.xml.ws.developer.servlet.HttpSessionScope;
import java.util.ArrayList;
import java.util.Random;
```

图 31.17 | 发牌并评估手牌的 Blackjack Web 服务。（第 1 部分，共 3 部分。）

```
import javax.ws.WebMethod;
import javax.ws.WebParam;
import javax.ws.WebService;

@HttpSessionScope // enable web service to maintain session state
@WebService()
public class Blackjack
{
   private ArrayList<String > deck; // deck of cards for one user session
   private static final Random randomObject = new Random();

   // deal one card
   @WebMethod( operationName = "dealCard" )
   public String dealCard()
   {
      String card = "";
      card = deck.get( 0 ); // get top card of deck
      deck.remove( 0 ); // remove top card of deck
      return card;
   } // end WebMethod dealCard

   // shuffle the deck
   @WebMethod( operationName = "shuffle" )
   public void shuffle()
   {
      // create new deck when shuffle is called
      deck = new ArrayList< String >();
      // populate deck of cards
      for ( int face = 1; face <= 13; face++ ) // loop through faces
         for ( int suit = 0; suit <= 3; suit++ ) // loop through suits
            deck.add( face + "" + suit ); // add each card to deck

      String tempCard; // holds card temporarily during swapping
      int index; // index of randomly selected card

      for ( int i = 0; i < deck.size(); i++ ) // shuffle
      {
         index = randomObject.nextInt( deck.size() - 1 );
         // swap card at position i with randomly selected card
         tempCard = deck.get( i );
         deck.set( i, deck.get( index ) );
         deck.set( index, tempCard );
      } // end for
   } // end WebMethod shuffle

   // determine a hand's value
   @WebMethod( operationName = "getHandValue" )
   public int getHandValue( @WebParam( name = "hand" ) String hand )
   {
      // split hand into cards
      String[] cards = hand.split( "\\t" );
```

```
int total = 0; // total value of cards in hand
int face; // face of current card
int aceCount = 0; // number of aces in hand

for ( int i = 0; i < cards.length; i++ )
{
// parse string and get first int in String
face = Integer.parseInt(
cards[ i ].substring( 0, cards[ i ].indexOf( " " ) ) );

switch ( face )
{
case 1: // if ace, increment aceCount
++aceCount;
break;
case 11: // jack
case 12: // queen
case 13: // king
total += 10;
break;
default: // otherwise, add face
total += face;
break;
} // end switch
} // end for

// calculate optimal use of aces
if ( aceCount > 0 )
{
// if possible, count one ace as 11
if ( total + 11 + aceCount - 1 <= 21 )
total += 11 + aceCount - 1;
else // otherwise, count all aces as 1
total += aceCount;
} // end if

return total;
} // end WebMethod getHandValue
} // end class Blackjack
```

图 31.17 | 发牌并评估手牌的 Blackjack Web 服务。（第 3 部分，共 3 部分。）

## Web 服务中的会话跟踪：@HttpSessionScope 注解

在 JAX-WS 2.2 中，为 Web 服务启用会话跟踪非常简单。您只需在 Web 服务类前加上 @HttpSessionScope 注解即可。该注解位于包 com.sun.xml.ws.developer.servlet 中。要使用此包，必须将 JAX-WS 2.2 库添加到您的项目中。具体操作是：在 Blackjack Web 应用程序项目中右键单击 Libraries 节点，然后选择 Add Library.... 在出现的对话框中，找到并选择 JAX-WS 2.2，然后单击 Add Library。一旦 Web 服务被 @HttpSessionScope 注解，服务器就会自动为每个客户端会话维护该类的单独实例。因此，deck 实例变量（第 16 行）将为每个客户端单独维护。

## 客户端与 Blackjack Web 服务的交互

客户端首先调用 Blackjack Web 服务的 shuffle Web 方法（第 30–53 行）来创建一副新牌（第 34 行）、填充它（第 37–39 行）并洗牌（第 41–52 行）。第 37–39 行生成形式为“face suit”的字符串，以表示牌堆中每张可能的牌。

第 20–27 行定义 dealCard Web 方法。在客户端首次调用 dealCard 方法之前，必须先调用 shuffle 方法——否则，card 可能为 null。该方法从牌堆中获取顶牌（第 24 行），将其从牌堆中移除（第 25 行），并将牌的值作为字符串返回（第 26 行）。如果不使用会话跟踪，牌堆需要随每次方法调用来回传递。会话跟踪使 dealCard 方法易于调用（无需参数），并消除了多次通过网络发送牌堆的开销。

getHandValue 方法（第 56–98 行）通过尝试在不超过 21 的情况下获得尽可能高的分数，来确定一手牌的总点数。请记住，A 可以算作 1 或 11，所有牌面卡（J、Q、K）均算作 10。此方法不使用会话对象，因为此方法中未使用牌堆。

如您很快将看到，客户端应用程序将一手牌维护为一个字符串，其中每张牌之间用制表符分隔。第 60 行通过调用 String 方法 split 并向其传递包含分隔符字符的字符串（在此例中，仅为一个制表符），将手牌（由 hand 表示）拆分为单独的牌。split 方法使用分隔符字符将字符串中的标记分开。第 65–85 行计算每张牌的点数。第 68–69 行检索第一个整数——牌面值——并在 switch 语句（第 71–84 行）中使用该值。如果牌是 A，则该方法递增变量 aceCount。我们稍后将讨论此变量的用法。如果牌是 11、12 或 13（J、Q 或 K），则该方法将手牌的总点数加 10（第 79 行）。如果牌是其他任何值，则该方法按该值增加总点数（第 82 行）。

由于 A 可以有两个值，因此需要额外的逻辑来处理 A。第 88–95 行在处理完所有其他牌之后处理 A。如果一手牌包含多张 A，则只有一张 A 可以算作 11。第 91 行的条件确定将一张 A 算作 11 且其余算作 1 是否会导致总点数不超过 21。如果可能，第 92 行相应地调整总点数。否则，第 94 行调整总点数，将每张 A 都算作 1。

getHandValue 方法在不超过 21 的情况下最大化当前牌的点数。例如，假设庄家有一张 7，然后收到一张 A。新的总点数可能是 8 或 18。但是，getHandValue 始终在不超过 21 的情况下最大化牌的点数，因此新的总点数是 18。

## 31.9.2 消费 Blackjack Web 服务

图 31.18 中的 Blackjack 应用程序跟踪玩家和庄家的牌，而 Web 服务跟踪已发出的牌。构造函数（第 34–83 行）设置 GUI（第 36 行）、更改窗口背景颜色（第 40 行）并创建 Blackjack Web 服务的端点接口对象（第 46–47 行）。在 GUI 中，每个玩家有 11 个 JLabel——在不自动超过 21 点的情况下可以发出的最大牌数（即四张 A、四张 2 和三张 3）。这些 JLabel 被放置在一个 JLabel 的 ArrayList 中（第 59–82 行），因此我们可以在游戏期间对 ArrayList 进行索引，以确定将显示特定牌图像的 JLabel。

