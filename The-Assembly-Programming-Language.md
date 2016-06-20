###Assembly Function Call

######Call and Return
1. Attempt solution is __JMP__ instruction
2. Use register as return value, __EAX__
3. Use the stack for parameters and return value
   1. Last in, First out stack
   2. __CALL__ instruction
      1. __CALL__ == push EIP and JMP address
      2. __RET__  == pop EIP

######Passing Parameters and Local Variable
   1. Passing parameters in registers
   2. Use the stack or base register
```assembly
      # Stack
      |        XXXXXXX          |
      |-------------------------|    |  stack
      |      Parameter N        |    v
      |-------------------------|
      |        ......           |
      |-------------------------|
      |      Parameter 1        |
      |-------------------------|
      | EIP of next instruction |    <- CALL
      |                         |
      ###########################
      # Base pointer register __EBP__
      |        XXXXXXX          |
      |-------------------------|    |  stack
      |      Parameter N        |    v
      |-------------------------|
      |        ......           |
      |-------------------------|
      |      Parameter 1        |
      |-------------------------|
      | EIP of next instruction |    <- CALL
      |-------------------------|
      |       EBP BACK-UP       |
      |       LOCAL VAR 1       |
      |       LOCAL VAR 2       |
      |                         |

      CALL <XXXXXX>
      ...
<XXXXXX>:
      push %ebp
      mov  %esp, %ebp
      ....
      mov  %ebp, %esp
      pop  %ebp
      ret
```

######Return value
1. One register size, used one fixed register, like __EAX__
2. Big size, use stack

######Stack Frame
1. Each function call has one stack frame
2. For each stack frame, %esp point to the top and %ebp point to the bottom
3. A stack frame contains:
   1. Return address, next instruction %eip
   2. %ebp backup
   3. Saving registers values
   4. Local variables
   5. Parameters

######Instruction __JMP__

```assembly
   jmpq    *0x200312(%rip)   # 0x601018
   pushq   $0x0

0x601018:
   0x00400426
   0x00000000
```

######Instruction __CALL__
1. CALL *(%eax), target address locate at %eax

----------------------------------
