####VIM Color Syntax
#####Keyword
1. Only contains keyword character, matching complete word
2. Syntax keyword {group-name} [{options}] {keyword} .. [{options}]
3. {options} can be anywhere in the line
4. If a keyword has optional tail, optional tail can be put into []
5. Keyword must be less than 80 chars.
6. Same keyword can be defined multiple times

```vim
Syntax keyword Type int long char
Syntax keyword Type unsigned
Syntax keyword cmd ab[breviate]
```

#####Match
1. Match with single pattern
2. Syntax match {group-name} [{options}] [excludenl] {pattern} [{options}]
3. Excludenl muse be given before pattern

```vim
Syntax match character /'.'/hs=s+1, he=e+1
```

#####Region
1. Start at a match of "start" pattern, ends with a match of 'end' pattern
2. Any other text can appear in between
3. A 'skip' pattern can be used to avoid matching the 'end' pattern
4. If more than one start pattern given, one of these is sufficient
5. Pattern{-}, repeat as few as possible
6. Matchgroup can be used to highlight the start and/or end pattern differently than the body of the region
   1. Syntax region string matchgroup=Quote start=+"+ skip=+\\"+ end=+"+
   2. Will match start end to group Quote

```vim
Syntax region {group-name} [{options}]
    [matchgroup={group-name}]
    [keepend]
    [extend]
    [excludenl]
    start={start_pattern} ..
    [skip={skip_pattern}]
    end={end_pattern} ..
    [{options}]
Syntax region string start=+"+ skip=+\\"+ end=+"+
```

#####Syntax Group
1. Several syntax *items* can be put in to one syntax group
2. A syntax group has highlight attributes

#####Priority
1. Match or Region, the item defined last has priority
2. Keyword has priority over Match and Region
3. Item start earlier position has priority over later

#####Defining CASE
1. Syntax case [match | ignore]
2. Matching case

#####Spell checking
1. Syntax spell [toplevel | notoplevel | default]

#####Syntax arguments
1. Syntax command define syntax item takes a number of arguments

                | contains | oneline | fold | display | extend | concealends
----------------|----------|---------|------|---------|--------|--------------
:syntax keyword	|     -	   |    -    |   -  |     -   |    -   |     -
:syntax match   |    yes   |    -    |  yes |   yes   |   yes  |     -
:syntax region  |    yes   |   yes   |  yes |   yes   |   yes  |     yes
	          
2. These arguments can be used for all three commands
```vim
    conceal cchar contained containedin nextgroup transparent skipwhite skipnl skipempty
```

#####Syntax patterns
1. Surrounded by two identical characters
2. Pattern can be followed by a character offset, which can be used to change highlight part
3. Offset for skip pattern can be used to tell where to continue looking for an end pattern
4. Offset takes the form of "{what}={offset}"
   1. The {what} can be one of seven strings:

```vim
# {what}
ms	Match Start	offset for the start of the matched text
me	Match End	offset for the end of the matched text
hs	Highlight Start	offset for where the highlighting starts
he	Highlight End	offset for where the highlighting ends
rs	Region Start	offset for where the body of a region starts
re	Region End	offset for where the body of a region ends
lc	Leading Context	offset past "leading context" of pattern

# {offset}
s	start of the matched pattern
s+{nr}	start of the matched pattern plus {nr} chars to the right
s-{nr}	start of the matched pattern plus {nr} chars to the left
e	end of the matched pattern
e+{nr}	end of the matched pattern plus {nr} chars to the right
e-{nr}	end of the matched pattern plus {nr} chars to the left
{nr}	(for "lc" only): start matching {nr} chars to the left
```
		
#####Highlight command
1. hi[ghlight] [default] {group-name} {key}={arg}
2. Highlight arguments 

--------------------------

#####VIM CTRL

```vim
CTRL-[, End insert/replace mode
CTRL-C, Quit insert mode
CTRL-@, Insert previously inserted text and stop insert
CTRL-A, Insert previously inserted text
CTRL-S, lock screen
CTRL-Q, Quit lock screen
CTRL-W, delete the word before cursor
CTRL-U, delete all entered chars in line
CTRL-J, new line
```

----------------------

#####VIM binary mode

```vim
vim -b xxx.bin
%!xxd
…
%!xxd -r
:wq
```

-----------------------------

#####VIM () []
```vim
di(, di', di", delete the content of (), '' and "".
da(, da', a",  delete the whole of (), '' and "".

```

--------------------------
