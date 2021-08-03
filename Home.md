![nimra interface](https://notquitemoi.files.wordpress.com/2021/08/screenshot-94.png)


Welcome to the Nimra wiki!

Description


Nimra (in Ar. : نمرة) means "number" in Arabic.

Nimra is a standalone HTML/CSS/JS application that has no dependencies on outside frameworks or libraries.   However, it does import a Google Arabic font.

Nimra Basic supports elementary arithmetic and basic mathematical calculations in Arabic.

End-users can toggle the keypad between English and Arabic.

All expressions are input via the keypad.

Nimra relies on a combination of JS functions and an object named Tokenizer, which is a JavaScript class.

Tokenizer dynamically tracks end-user input.  

These expressions are stored in a multidimensional array as ASCII numerals and operators.

Tokenizer internally validates expressions that are subsequently mapped to their Arabic-Indic equivalents.

This step is necessary because JavaScript does not natively support mathematical operations in Arabic.

Tokenizer also provides a variety of public methods that – in combination with Nimra’s standard JS functions – shield the programmer from the complexities of RTL directional formatting in HTML.

Tokenizer accepts only a defined subset of ASCII printable characters as values.  

Unsupported characters currently include ! # $ & ' : ; < = > ? @ `] ↑ ^ ← _ ¬ { } | () and most Latin script characters. 

Tokenizer’s primary internal data structure is named token. 

This is a private property that uses a “row” concept to keep track of the LTR order of the elements that comprise an arithmetic expression.

It also uses a “column” concept to keep track of the order (such as, 123) in which numerals appear in any given row.

Nimra does not employ the JS eval function.



#  #  #
