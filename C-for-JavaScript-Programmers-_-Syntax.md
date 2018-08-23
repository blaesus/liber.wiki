# Syntax

C has an idea that declaration should look like use.

Therefore,

int *p;
*p = 1;

int array[] = {0};
array[1] = 0;

## The spiral rule

http://c-faq.com/decl/spiral.anderson.html

## Variable declaration and definition

In C, variables always have to be declared before use.

In older times, declarations must be at the top of the block. Some developers and tutorial authors inherited this habit. It is usually more readable if you declare variables around their first use.