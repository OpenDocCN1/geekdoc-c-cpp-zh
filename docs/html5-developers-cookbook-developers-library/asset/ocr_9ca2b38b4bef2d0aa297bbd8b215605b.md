![](bbox=[0.36, 0.11, 0.7, 0.15])

Figure 4.6 CSS3 button gradients

# Listing 4.10 Gradient Effects for Buttons

```
input {
	border: none;
	-webkit-box-shadow: 0 1px 5px rgba(0, 0, 0, .4);
	box-shadow: 0 1px 5px rgba(0, 0, 0, .4);
	-webkit-border-radius: 10px;
	border-radius: 10px;
	cursor: pointer;
	color: #fff;
	font: bold 1.2em Arial, Helvetica, sans-serif;
	margin: 0 10px 0 0;
	padding: 10px 10px 10px 30px;
	text-shadow: 0 2px 2px rgba(0, 0, 0, 0.25);
}
input[type="submit"] {
	background: url(accept.png) 8px 55% no-repeat #91BD09;
	background: url(accept.png) 8px 55% no-repeat, -webkit-linear-gradient(#91BD09,
					#578703);
	background: url(accept.png) 8px 55% no-repeat, -moz-linear-gradient(#91BD09,
					#578703);
	background: url(accept.png) 8px 55% no-repeat, -linear-gradient(#91BD09,
					#578703);
}
input[value="Cancel"] {
	background: url(cross.png) 8px 55% no-repeat #b51109;
	background: url(cross.png) 8px 55% no-repeat, -webkit-linear-gradient(#b51109,
					#540303);
	background: url(cross.png) 8px 55% no-repeat, -moz-linear-gradient(#b51109,
					#540303);
	background: url(cross.png) 8px 55% no-repeat, -linear-gradient(#b51109,
					#540303);
}
input[type="reset"] {
	background: url(error.png) 8px 55% no-repeat #f0bb18;
	background: url(error.png) 8px 55% no-repeat, -webkit-linear-gradient(#f0bb18,
					#a46b07);
	background: url(error.png) 8px 55% no-repeat, -moz-linear-gradient(#f0bb18,
					#a46b07);
	background: url(error.png) 8px 55% no-repeat, -linear-gradient(#f0bb18,
					#a46b07);
}
```