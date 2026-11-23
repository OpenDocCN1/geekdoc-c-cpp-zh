```
slideOutRight = AnimationUtils.loadAnimation(this,
					R.anim.slide_right_out);
slideInTop = AnimationUtils.loadAnimation(this,
					R.anim.slide_top_in);
slideOutTop = AnimationUtils.loadAnimation(this,
					R.anim.slide_top_out);
slideInBottom = AnimationUtils.loadAnimation(this,
					R.anim.slide_bottom_in);
slideOutBottom = AnimationUtils.loadAnimation(this,
					R.anim.slide_bottom_out);
				myTextView = (TextView) findViewById(R.id.myTextView);
			}
```

Each screen transition consists of two animations chained together: sliding out the old text before sliding in the new text. Rather than create multiple Views, you can change the value of the View once it’s “off screen” before sliding it back in from the opposite side.

+   5. Create a new method that applies a slide-out animation and waits for it to complete before modifying the text and initiating the slide-in animation.

```
private void applyAnimation(Animation _out,
						Animation _in,
						String _newText) {
				final String text = _newText;
				final Animation in = _in;

				// Ensure the text stays out of screen when the slide-out
				// animation has completed.
				_out.setFillAfter(true);

				// Create a listener to wait for the slide-out
				// animation to complete.
				_out.setAnimationListener(new AnimationListener() {
					public void onAnimationEnd(Animation _animation) {
						// Change the text
						myTextView.setText(text);
						// Slide it back in to view
						myTextView.startAnimation(in);
					}

					public void onAnimationRepeat(Animation _animation) {}
					public void onAnimationStart(Animation _animation) {}
				});

				// Apply the slide-out animation
				myTextView.startAnimation(_out);
			}
```

+   6. The text displayed can represent nine positions. To keep track of the current location, create an enum for each position and an instance variable to track it.

```
TextPosition textPosition = TextPosition.Center;
enum TextPosition {
	UpperLeft, Top, UpperRight,
	Left, Center, Right,
	LowerLeft, Bottom, LowerRight
	};
```