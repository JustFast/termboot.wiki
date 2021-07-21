`get_string` will overwrite a user created buffer with what the user types in. This function is a work in progress because it does not have any safety or limitations to how much of the buffer the user can overwrite.

I: bx (start of buffer)  
I: dx (length of buffer)  
O: bx (is at start of buffer but has user inputted string)  

NOTES:
* Function will stop at \n character
* Will print out what the user has typed
* When exceeding buffer length, function will terminate
* DON'T type in ANY ansi escape characters (eg arrow keys or ctrl+c)
* Backspace unsupported for now
* Last 2 characters of your buffer cannot be set for they contain \n and \0 characters (so remember to make your buffer with an extra two characters)

USED_REGISTERS: `ah` `al` `bx` `dx` `di`

```nasm
buf times 20 db 0
mov bx, buf
mov dx, 20
call get_string
```