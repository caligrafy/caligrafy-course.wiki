# Introduction to PHP

PHP is an open-source well established scripting language widely used for web application development. A scripting language is a language that is interpreted and not compiled. In the world of web development, the interpreter is really the server. In the case of this course, we are using Apache Server to serve the PHP interpreter. 

In this section, we will give an overview on the language to shed light on the elements and the syntax of the language in order to better understand how the Caligrafy framework works.

## Server-side vs Client-side
By the nature of the language being interpreted by a server, PHP is considered a server-side language as opposed to client-side languages such as HTML, CSS and JS that are executed directly by the browser. It is important to understand the distinction between server-side and client-side languages so that you understand how a browser displays the content of a page.

When the browser requests to read a PHP file from the server, the server understands that it is a PHP file and sends it to the PHP interpreter to execute it. Once the PHP finishes executing it, it sends it back to the server that will eventually send it back to the browser. In some cases, you might encounter PHP and HTML code intertwined. When situations like this occur, the PHP code is interpreted in a parallel stream as the HTML. This is why you might encounter situations where the HTML gets displayed before the information coming from PHP.


## The Basics

- The PHP files created end with the `.php` extension.

- PHP files can have other languages within them. They could co-exist with HTML, CSS, Javascript or other scripting languages.

- The PHP file starts with `<?php` and ends with `?>`. When the PHP file does not contain any client-side languages (HTML, CSS or JS) then closing tag `?>` can be omitted.

## Learning the language

We have provided resources that will help you understand the concepts of the PHP to get you started quickly.

Here is a list of syntax and elements that you need to know for this course:
- [Variable Declarations](https://www.w3schools.com/php7/php7_variables.asp)
- [Echo and Print](https://www.w3schools.com/php7/php7_echo_print.asp)
- [Data Types](https://www.w3schools.com/php7/php7_datatypes.asp)
- [Operators](https://www.w3schools.com/php7/php7_operators.asp)
- [Conditionals](https://www.w3schools.com/php7/php7_if_else.asp)
- [For Loops](https://www.w3schools.com/php7/php7_loop_for.asp)
- [Function Declaration](https://www.w3schools.com/php7/php7_functions.asp)
- [Arrays](https://www.w3schools.com/php7/php7_arrays.asp)
- [PHP Sessions](https://www.w3schools.com/php7/php7_sessions.asp)


## Resources

- [W3schools PHP 7 introduction](https://www.w3schools.com/php7/php7_intro.asp)
- [PHP Official Documentation](https://www.php.net/manual/en/langref.php)


