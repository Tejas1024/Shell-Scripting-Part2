# Functions in Shell Scripting

## What is a Function?

A function is a block of reusable code you define once and call anytime in your script.  
Unlike loops (which repeat automatically), a function runs only when called.

## Defining Functions

Two valid styles:

Style 1:
function_name() {

commands
}

text

Style 2:
function function_name {

commands
}

text

## Calling a Function

Simply write its name:
function_name

text

## Example:

#!/bin/bash
echo "This script runs a function"

greetings() {
echo "Hello World"
}

greetings

text

Output:
This script runs a function
Hello World