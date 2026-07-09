![Screenshot](d2h.jpg)

```assembly
;._________________.___________________.
;x86_d2h.asm
;____  ___ ______   ________                                           
;\   \/  //  __  \ /  _____/                                            
; \     / >      </   __  \                                             
; /     \/   --   \  |__\  \                                            
;/___/\  \______  /\_____  / [.]/                                            
;      \_/      \/       \/  {}-{} 
;x86 nasm 16-bit BIOS DOS 
;decimal to hex converter
;by justz
;._________________.___________________.
; Purpose:
; Convert a 16-bit unsigned value in 
; AX to a hexadecimal string.
; Uses a stack-based approach 
; divide by 16, push remainders,
; then pop and print digits 
; from most significant to least significant.
;._________________.___________________.
; Core flow:
; 1) get 3 digit input from user eg 255 or 001 into al
; 2) Prepare for unsigned division by 16 (DX=0, BX=16)
; 3) Repeatedly divide (IDIV BX), push remainder (DX) onto stack
; 4) Print digits by popping stack, converting 0–15 to ASCII
; 5) Handle digits A–F via ASCII conversion
; 6) Exit cleanly
;._________________.___________________.
; To Compile
; input: nasm -f bin d2h.asm -o d2h.com
;._________________.___________________.

;data segment**************************

;set entry point for dos
org 100h

;jump over data to main function
jmp d2h_main
 
d2h_prompt db 'input a 3 digit decimal number>',0

;outputs char in al
d2h_ochar:
 mov ah,14d
 int 10h
 ret

 ;define ostring function                          
;outputs string in si 
;string to be zero terminated                                   
d2h_ostring:                        
 lodsb					        	                         
 cmp al,0		;our string terminator		                        
 je end_d2h_ostring                                       
 mov ah,14			                                   
 int 10h					                              
 jmp d2h_ostring 
;return2caller	
end_d2h_ostring:             	                         
 ret		           		                                         
;end of jos_ostring function

;code segment************************
 
;main function
d2h_main:

;output prompt
 mov si,d2h_prompt
 call d2h_ostring


;read in the hex value as 3 seperate charatures
read_hex:
;input char 1
 xor ax,ax     
 int 16h     
;output char 1
 mov ah,14d
 int 10h     
;convert ascii char 0-9 to hex
 sub al,30h 
 mov bl,al ;store the 1st digit
;input char 2
 xor ax,ax     
 int 16h     
;output char 2
 mov ah,14d
 int 10h     
;convert ascii char 0-9 to hex
 sub al,30h 
 mov bh,al ;store the 2nd digit
;input char 3
 xor ax,ax     
 int 16h     
;output char 3
 mov ah,14d
 int 10h     
;convert ascii char 0-9 to hex 
 sub al,30h    ; AL = digit 0-9
	
;;;;;;;;;;;;;
 mov dl,al  ; dl = digit 3 (units)
 mov al,bh  ;al = digit 2 (tens)
 mov cl,10   ;add ten to cx
 mul cl      ;convert digit 2 so ax = digit 2 * 10
 mov si,ax  ;save the digit in si

 mov al,bl  ;move al = digit 1 (hundrends)
 mov cl,100 ;move 100 into cx
 mul cl      ;convert digit 1 so AX = digit 1 * 100
 add ax,si  ;add si and ax togeather AX = 100*d1 + 10*d2
 add al,dl  ; now add + digit 3 (low byte only)
; now al hold the inputted hex value

;output a newline
 push ax
 mov ah,14d
 mov al,10
 int 10h
 mov al,13
 int 10h
 pop ax
 
;now we will convert al to a ascii hex value we can output back to the user
 
;preparing for an unsigned 16-bit divide
 mov dx,0 
 mov bx,16 ;Each division by 16 gives you one hex digit remainder
 mov cx,0  ;count how many digits to push onto the stack later.

;repeatedly divide the number by 16 and collect remainders on the stack.
divisionesHex:
 idiv bx ;divide dx:ax sobre bx
 push dx ;guarda el residuo en el stack
 mov dx,0
 add cx,1 ;incrementa el contador del stack
 cmp ax,0 ;divide de nuevo si el cociente no es 0
 jne divisionesHex
 jmp print_digitosHex

print_digitosHex: 
 pop ax ;grab a digit stored on the stack
 sub cx,1 ;decrement the digit counter
	
;compare the digit to (10-15 a-f)
 cmp ax,10
 je hex_A
 cmp ax,11
 je hex_B
 cmp ax,12
 je hex_C
 cmp ax,13
 je hex_D
 cmp ax,14
 je hex_E
 cmp ax,15
 je hex_F
	
;print al 0-9
 add al,'0'
 mov ah,14d
 int 10h

 jmp exit_d2h 

hex_A:
 mov al,'A'
 call d2h_ochar
 jmp exit_d2h

hex_B:
 mov al,'B'
 call d2h_ochar
 jmp exit_d2h

hex_C:
 mov al,'C'
 call d2h_ochar
 jmp exit_d2h

hex_D:
 mov al,'D'
 call d2h_ochar
 jmp exit_d2h

hex_E:
 mov al,'E'
 call d2h_ochar
 jmp exit_d2h

hex_F:
 mov al,'F'
 call d2h_ochar
 jmp exit_d2h

exit_d2h:
 cmp cx,0 ;compare cx to see if we have any digits left on the stact
 jne print_digitosHex
 
;output a newline
 mov ah,14d
 mov al,10
 int 10h
 mov al,13
 int 10h
 
;return for dos 
 ret 
 
;._________________.________________eof.
```
