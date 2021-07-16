`print_string` will print out a string unsafely. If there is no 0 byte at the end of your string the function will descend memory until it finds something that is a 0 so be very careful.

I: Start of string in bx register  
O: NULL (will move bx register to the end of your string however)  

NOTES:
* If there is no string terminate character (0) the function will read memory until it reaches it
* bx register is moved to the end of the string

USED_REGISTERS: `al` `ah` `bx`

```nasm
db message "This is a string!",0
mov bx, msg
call print_string
```