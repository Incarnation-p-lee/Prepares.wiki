###Perl in One Line
1. Safety Net option
   1. Option -c, compiles your program without running it.
      $ perl -c <program>
   2. Option -w, turns on warnings.
   3. Option -T, turns on taint mode.
2. Command line programs
   1. Option -e, define perl code to be executed.
3. Implicit loops
   1. Option -n, add loops around your -e code.
      $ perl -n -e 'some code' file1
      LINE:
          While(<>) {
              # some code here
          }
   2. Option -p, print $_ based on -n
4. Record Separators
   1. $/ and $\
      1. $/ defines how much data perl will read every time.
      2. $\ contains a value that appended to the end of any data you print out.
5. In-Place edit
   1. Option -i, editing in place, will update file.

-----------------------------

