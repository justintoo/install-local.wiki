# October 22, 2016

[Double colons in Bourne Shell function names](http://owigger-snippets.blogspot.com/2012/05/double-colons-in-bourne-shell-function.html)

For `sh` (bourne shell):

```bash
function foo__bar() {
  ...
}

alias foo::bar=foo__bar
```

For `bash`:

```bash
function foo::bar() {
  ...
}
```

See example usage in https://github.com/jneen/balls.

# December 19, 2014

Need Bash testing framework / utilities:

* https://github.com/lehmannro/assert.sh
* https://github.com/sstephenson/bats

See examples in the wild:

* https://github.com/OiNutter/nodenv/tree/master/test
* https://github.com/sstephenson/rbenv/tree/master/test
* etc. [see bats wiki]

# February 27, 2014

See https://github.com/macmichael01/terminal-config.git

* terminal-colors
* composure
* preexec

# February 11, 2014

* (OpenSSL's) Nix package manager: https://github.com/NixOS/nix

# February 10, 2014

## Hello, World!

I'm embarking on a mission to change the cyber-world with super-duper easy user-local installations of Linux tools. I'll add "cross-platform" in there when the time comes ;-)

I can't be the only one that needs this!!!!!!! Or, maybe... I'm still in the cyber stone age =O For all the little worker ants out there, this is for you! #HGA

## Design

Possible resources:
* Bash functions: http://tldp.org/LDP/abs/html/functions.html
* [BPA: Bash Plugin Architecture](https://code.google.com/p/b-p-a/source/browse/trunk/BPA.sh)
* [Github: Bash It](https://github.com/revans/bash-it)
** (Library) preexec.bash hooks
** (Library) [composure.sh](https://github.com/erichs/composure) for function metadata:
* Unit Testing: https://github.com/apenwarr/wvtest
 
### Bash: Nested Functions

Woaah.... =O

```bash

f1 ()
{

  f2 () # nested
  {
    echo "Function \"f2\", inside \"f1\"."
  }

}  

f2  #  Gives an error message.
    #  Even a preceding "declare -f f2" wouldn't help.

echo    

f1  #  Does nothing, since calling "f1" does not automatically call "f2".
f2  #  Now, it's all right to call "f2",
    #+ since its definition has been made visible by calling "f1".

    # Thanks, S.C.
```

[See http://tldp.org/LDP/abs/html/functions.html]

### Bash: Conditional Functions

```bash
if [ "$USER" = bozo ]
then
  bozo_greet ()   # Function definition embedded in an if/then construct.
  {
    echo "Hello, Bozo."
  }
fi  

bozo_greet        # Works only for Bozo, and other users get an error.
```

[See http://tldp.org/LDP/abs/html/functions.html]