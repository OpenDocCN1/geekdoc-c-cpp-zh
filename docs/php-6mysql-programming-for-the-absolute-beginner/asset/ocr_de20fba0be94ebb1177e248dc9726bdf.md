```
return $temp;

} // end gSelect

function select($name, $listVals){
	$this->addText($this->gSelect($name, $listVals));
} // end select
```

# Responding to Form Input

One more SuperHTML object method quickly produces a name/value pair for each element in the `$_REQUEST` array. In effect, this returns any form variables and their associated values.

```
function formResults(){
	//returns the names and values of all form elements
	//in an HTML definition list
	if (empty($_REQUEST)){
		$this->dl($_REQUEST);
	} // end isset
	} // end formResults
```

The method checks $_REQUEST to see if it's empty. If not, the user has previously entered data in a form, so the contents of the $_REQUEST associative array are formatted with the very handy dl() method.

# SUMMARY

This chapter introduced the basic concepts of object-oriented programming. You saw that objects incorporate properties and methods. You learned how objects implement inheritance, polymorphism, and encapsulation. You experimented with the SuperHTML class and learned how to expand it when creating your own useful and powerful object classes.