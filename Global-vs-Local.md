# Global vs Local Variables in Functions

Variables can be:

- **Global:** accessible anywhere in the script  
- **Local:** accessible only inside the function they are declared in

By default, variables are global unless declared local.

## Example:

#!/bin/bash

demo() {
var1="I am global variable"
local var2="I am local variable"

echo $var1
echo $var2
}

demo

echo $var1 # Prints 'I am global variable'
echo $var2 # Empty because var2 is local

text

Output:

I am global variable
I am local variable
I am global variable

text

**Notice:** The local variable `var2` is not accessible outside the function.   