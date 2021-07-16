`print_char` is a function that will print out what is in the al register to the terminal.

I: al  
O: NULL  

NOTES:
* If the character that you are trying to print is character 13(\n), `print_char` will also print the 10(carriage return) character.

USED_REGISTERS: `ah` `al`

```nasm
mov al, "b"
call print_char ; prints out b
```