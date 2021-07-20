`strcmp` compares two strings and checks if they are equal. O(N) usually.

I: dx register string1  
I: bx register string2  
O: Zero flag  

NOTES:
* Remember to add \0 at the end of your string

USED_REGISTERS: `al` `dx` `bx`
```nasm
str1 db "String",0
str2 db "String",0

mov dx, str1
mov bx, str2
call strcmp
jz equal_strings
```