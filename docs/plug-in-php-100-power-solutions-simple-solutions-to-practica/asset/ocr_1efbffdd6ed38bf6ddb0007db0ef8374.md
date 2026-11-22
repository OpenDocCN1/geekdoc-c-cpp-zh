Here's an example that flies some list elements up from the browser bottom, with each arriving at its destination one second after the one above it:

```
<b>How to become a millionaire...</b>
<li><span id="a">Win the lottery...</span></li>
<li><span id="b">Inherit the money...</span></li>
<li><span id="c">Marry a millionaire...</span></li>
<li><span id="d">Become a movie or pop star...</span></li>
<li><span id="e">Invest $130/month in stocks for 40 years!</span></li>
</ul>>
<script>
window.onload = function()
{
 h = GetWindowHeight()
 FlyIn('a', 0, h, 1000)
 FlyIn('b', 0, h, 2000)
 FlyIn('c', 0, h, 3000)
 FlyIn('d', 0, h, 4000)
 FlyIn('e', 0, h, 5000)
}
</script>
```

In case you were wondering, statistically the stock market has returned 11 percent on average per year over the last several decades. And, according to any compound interest calculator, $130 invested every month over 40 years, and at an average of 11% interest per year, will return a gross amount of $1,007,490.02, before taxes and fees.

Of course inflation will eat away at that amount, approximately halving its actual value each decade, so the final amount in today's money would probably be closer to $250,000, pre tax and fees. Still, it's not bad for having invested only $62,400 in total. By the way, I am not an investment advisor and this doesn't constitute advice for you to make any investments.

But I digress, so back to the HTML part of the example. This HTML section creates a simple list and places its element within spans. The <script> section then places the height of the browser into the variable i and issues five calls to FlyIn() with the different object IDs, a start location just under the bottom of the screen, and animation periods from 1 to 5 seconds.

You can just as easily fly the elements in from the browser top by specifying a y value of -20 or so, or from the left or right edges by using values of -W('object') - 50 for the x argument when flying form the left, or GetWindowHeight() for the x argument when flying in from the right. In fact, you can specify any relative x and y coordinates you like so objects can fly in at any angle.

Tip Because objects have to be given a style position property of 'absolute' in order to move them about, if you have not enclosed the object (or a set of objects) in a suitable container with set dimensions such as a div or span, other elements of the HTML could move themselves to fill in the space previously occupied by the object (or objects). Tables are also good place holders for objects that you will be flying in.