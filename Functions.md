```c
LCDSim* LCDSim_Create(SDL_Surface *screen, int x, int y);
```
Allocate memory for the object LCDSim. Require a SDL_surface* which the LCD will be draw on it, at an (x,y) position.
***
```c
void LCDSim_Draw(LCDSim *self);
```
Blit the LCD surface on the SDL_Surface* that you give in LCDSim_Create. Require the address of the LCDSim object.
***
```c
void LCDSim_Instruction(LCDSim *self, Uint16 instruction);
```
Execute an instruction. Check the instruction set of the HD44780 to use this. Require the address of the LCDSim object.

Signification of the bits of '_Uint16 instruction_' :
> (MSB) RS DB7 DB6 DB5 DB4 DB3 DB2 DB1 DB0 (LSB)

***
```c
LCDSim* LCDSim_Destroy(LCDSim *self);
```
Free the memory used by the LCDSim object. Require the address of the LCDSim object.
***
```c
void LCD_PutChar(LCDSim *self, char car);
```
Put a character into the LCD. Require the address of the LCDSim object.
***
```c
void LCD_PutS(LCDSim *self, char *s);
```
Put a string into the LCD. Require the address of the LCDSim object.
***
```c
void LCD_Clear(LCDSim *self);
```
Clear the display. Require the address of the LCDSim object.
***
```c
void LCD_Home(LCDSim *self);
```
Clear the display. Require the address of the LCDSim object.
***
```c
void LCD_State(LCDSim *self, Uint8 display_enable, Uint8 cursor_enable, Uint8 blink);
```
Enable the display, enable the cursor, make it blink (1) or not (0). Just give 0 or 1 to theses parameters. Require the address of the LCDSim object.
***
```c
void LCD_Sh_Cursor_R(LCDSim *self);
void LCD_Sh_Cursor_L(LCDSim *self);
void LCD_Sh_Display_R(LCDSim *self);
void LCD_Sh_Display_L(LCDSim *self);
```
Shift the cursor of the display to the Left or the Right. Require the address of the LCDSim object.
***
```c
void LCD_ClearLine(LCDSim *self, Uint8 line);
```
Clear the line 0 or the line 1. Require the address of the LCDSim object.
***
```c
void LCD_SetCursor(LCDSim *self, Uint8 line, Uint8 column);
```
Set the cursor at the position that you want. Require the address of the LCDSim object.
***
```c
void LCD_SetCursor(LCDSim *self, Uint8 line, Uint8 column);
```
Set the cursor at the position that you want. Require the address of the LCDSim object.
***
```c
void LCD_CustomChar(LCDSim *self, Uint8 char_number, Uint8* custom);
```
Write a custom character into the CGRAM by telling the char number (0-7) and an array of 8 bytes that describes the character to create. Require the address of the LCDSim object.

