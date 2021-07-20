`get_string` will overwrite a user created buffer with what the user types in. This function is a work in progress because it does not have any safety or limitations to how much of the buffer the user can overwrite.

I: bx (start of buffer)  
O: bx (is at start of buffer but has user inputted string)  

NOTES:
* Function will stop at \n character
* Will print out what the user has typed

USED_REGISTERS: `ah` `al` `bx` `dx`

```nasm
buf times 20 db 0
mov bx, buf
call get_string
```