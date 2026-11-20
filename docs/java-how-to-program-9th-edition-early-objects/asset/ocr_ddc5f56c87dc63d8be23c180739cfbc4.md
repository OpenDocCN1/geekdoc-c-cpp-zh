```
buffer.insert( 0, "" );
buffer.insert( 0, charArray );
buffer.insert( 0, "" );
buffer.insert( 0, charArray, 3, 3 );
buffer.insert( 0, "" );
buffer.insert( 0, booleanValue );
buffer.insert( 0, charValue );
buffer.insert( 0, charArrayValue );
buffer.insert( 0, "" );
buffer.insert( 0, integerValue );
buffer.insert( 0, "" );
buffer.insert( 0, LongValue );
buffer.insert( 0, "" );
buffer.insert( 0, floatValue );
buffer.insert( 0, "" );
buffer.insert( 0, doubleValue );
System.out.printf(
   "buffer after inserts:%s%n%s%n", buffer.toString() );
buffer.deleteCharAt( 10 ); // delete 5 in 2.5
buffer.delete( 2, 6 ); // delete 333 in 33.333
System.out.printf(
   "buffer after deletes:%s%n%s%n", buffer.toString() );
} // end main
} // end class StringBuilderInsertDelete
```

```
buffer after inserts:
33.333 2.5 10000000 7 K true def abcdef goodbye hello
buffer after deletes:
33 2. 10000000 7 K true def abcdef goodbye hello
```

# Fig. 16.14 | StringBuilder methods insert, delete and deleteCharAt. (Part 2 of 2.)

# 16.5 Class Character

Java provides eight type-wrapper classes—Boolean, Character, Double, Float, Byte, Short, Integer and Long—that enable primitive-type values to be treated as objects. In this Section, we present class Character—the type-wrapper class for primitive type char.

Most Character methods are static methods designed for convenience in processing individual char values. These methods take at least a character argument and perform either a test or a manipulation of the character. Class Character also contains a constructor that receives a char argument to initialize a Character object. Most of the methods of class Character are presented in the next three examples. For more information on class Character (and all the type-wrapper classes), see the java.lang package in the Java API documentation.

Figure 16.15 demonstrates static methods that test characters to determine whether they’re a specific character type and the static methods that perform case conversions on characters. You can enter any character and apply the methods to the character.