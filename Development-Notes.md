# February 10, 2014

## Hello, World!

I'm embarking on a mission to change the cyber-world with super-duper easy user-local installations of Linux tools. I'll add "cross-platform" in there when the time comes ;-)

I can't be the only one that needs this!!!!!!! Or, maybe... I'm still in the cyber stone age =O For all the little worker ants out there, this is for you! #HGA

## Design

Possible resources:
* Bash functions: http://tldp.org/LDP/abs/html/functions.html
* [BPA: Bash Plugin Architecture](https://code.google.com/p/b-p-a/source/browse/trunk/BPA.sh)

### Nested Bash Functions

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