# PHP Command Line Check

When you run a command for a program in command line, it looks for the corresponding executable files using the directories listed in your **PATH variable** as a map. The PATH variable is one of many **Environment Variables** your computer uses.

Given this, when you add a new executable/program you wish to use via command line, you have to add its directory to your PATH variable.


## Mac: Edit your PATH
To start, use this command to see what your PATH variable is currently set to:

```bash
echo $PATH
```

**We need to add the PHP executable that comes with MAMP to the PATH variable. In order to do that:**

1. Get the PHP executable path of MAMP by typing the following in your terminal or by following the MAMP path in the finder:
    ```bash
    ls /Applications/MAMP/bin/php/
    ```
    Check the listed output. As of this writing, the latest version of PHP my MAMP came installed with is **php7.2.7**. Any version >= 7.2 will meet our needs.

2. Change the `paths` file from the terminal by typing the following in the terminal:
    ```bash
    sudo nano /etc/paths
    ```  
3. At the **top** of the `/etc/paths` file, add this line (replace the x with your version number)
    ```bash
    /Applications/MAMP/bin/php/php7.x.x/bin
    ``` 

4. Save your changes (`ctrl` + `x`, then `y`, then *Enter*)

5. **Close and restart Terminal.** (This step is important! If you don't do this, your changes won't take effect)

6. Test it out and you should see output similar to the following (version # and dates will vary; the key thing is that the version number and path matches the one you configured above):

    ```bash
    $ which php
    /Applications/MAMP/bin/php/php7.2.x/bin/php
    ```

    ```bash
    $ php -v
    PHP 7.2.x (cli) (built: M  D YYYY HH:MM:SS) ( NTS )
    Copyright (c) 1997-2017 The PHP Group
    Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
    ```


## Windows: Edit your PATH

To begin, use this command to see what your PATH variable is currently set to:

```bash
PATH
```

Note that each path in the PATH variable is separated by a semi-colon.

Let's use an example scenario of adding the PHP executable that comes with XAMPP to your PATH. This will make it so that when you run the command `php` from command line, it will use XAMPP's PHP executable.

XAMPP includes a php executable located at `C:\xampp\php\`
...so that's the path we want to add.

To edit PATH variables in Windows...

1. Goto *My Computer* > *Properties* (alternatively, you can get here by running `sysdm.cpl` from Command Line)

2. Then, from the *Properties* screen, go to *Advanced* > *Environment Variables* > *Path*.

3. You'll find `Path` under *System variables*. Select it and click *Edit*.

4. Then, add a new path and set it to `c:\xampp\php\` to the end (be sure to include the trailing backslash at the end).

Ok/Save your changes.

Close and restart Cmder. **(This step is important! If you don't do this, your changes won't take effect)**

Test it out:

```bash
$ where.exe php
c:\xampp\php\php.exe
```

```bash
$ php -v
PHP 7.1.8 (cli) (built: Aug  1 2017 21:10:46) ( ZTS MSVC14 (Visual C++ 2015) x86 )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
```


## Reference
+ [Mac OSX Change Path Variables](http://architectryan.com/2012/10/02/add-to-the-path-on-mac-os-x-mountain-lion/#.U9nTwIBs9vI).
+ [SO: Adding directory to PATH Environment Variable in Windows](http://stackoverflow.com/questions/9546324/adding-directory-to-path-environment-variable-in-windows)
+ [How to set path and environment variables in Windows](http://www.computerhope.com/issues/ch000549.htm)