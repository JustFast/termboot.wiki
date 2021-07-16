`get_char` will get a single character from the terminal. It will not print out the character you typed (should I make it? make an issue if you want it).

I: NULL  
O: ah

NOTES:
* Will not print out the character you typed

USED_REGISTERS: `ah` `al`

```nasm
call get_char
; mov al, ah
; call print_char
```