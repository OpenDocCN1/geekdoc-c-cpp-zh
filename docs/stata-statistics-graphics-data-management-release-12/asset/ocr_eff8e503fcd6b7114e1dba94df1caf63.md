# Contents

[M-5] Manual entry | Function | Purpose

# Argument and caller-preference processing

args() | args() | number of arguments
isfleeting() | isfleeting() | whether argument is temporary
callersversion() | callersversion() | obtain version number of caller
favspeed() | favspeed() | whether speed or space is to be favored

# Advanced parsing

tokenget() | tokeninit() | initialize parsing environment
| tokeninitstata() | initialize environment as Stata would
| tokenset() | set/reset string to be parsed
| tokengetall() | parse entire string
| tokenget() | parse next element of string
| tokenpeek() | peek at next tokenget() result
| tokenrest() | return yet-to-be-parsed portion
| tokenoffset() | query/reset offset in string
| tokenuchars() | query/reset white-space characters
| tokenpchars() | query/reset parsing characters
| tokenqchars() | query/reset quote characters
| tokenallowownum() | query/reset number parsing
| tokenallowowhex() | query/reset hex-number parsing

# Accessing externals

findexternal() | findexternal() | find global
| creexternal() | create global
| rmexternal() | remove global
| nameexternal() | name of external
direxternal() | direxternal() | obtain list of existing globals
valofexternal() | valofexternal() | obtain value of global