###Conventions

__X86__, 32-bits, CISC instruction set, alias __IA-32__

__X64__, 64-bits, incompatible with X86, alias __IA-64__

__X86_64__, X86 Instruction set, support AMD64

#####The topic of x86 assembly programming is messy
1. Many different assembler
2. Different in the way of coding
3. Different object file format
4. 32 or 64-bits

#####Using system calls in 64-bits
1. SYSCALL instruction
2. Load system call number in RAX
3. Arguments, in RDI, RSI, RDX, R10, R8, R9, respectively.

####Sample

```assembly
; -NASM-----------------------------------------------------------------------------------
; Writes "Hello, World" to the console using only system calls. Runs on 64-bit Linux only.
; To assemble and run:
;
;     nasm -felf64 hello.asm && ld hello.o && ./a.out
; ----------------------------------------------------------------------------------------
global  _start
section .text
_start:
; write(1, message, 13)
        mov     rax, 1                  ; system call 1 is write
        mov     rdi, 1                  ; file handle 1 is stdout
	mov     rsi, message            ; address of string to output
	mov     rdx, 13                 ; number of bytes
	syscall                         ; invoke operating system to do the write
		
	; exit(0)
	mov     eax, 60                 ; system call 60 is exit
	xor     rdi, rdi                ; exit code 0
	syscall                         ; invoke operating system to exit
message:
        db      "Hello, World", 10      ; note the newline at the end
```

```assembly
# -GAS------------------------------------------------------------------------------------
# Writes "Hello, World" to the console using only system calls. Runs on 64-bit Linux only.
# To assemble and run:
#
#     gcc -c hello.s && ld hello.o && ./a.out
#
# or
#
#     gcc -nostdlib hello.s && ./a.out
# ----------------------------------------------------------------------------------------
.global _start
.text
_start:
        # write(1, message, 13)
        mov     $1, %rax                # system call 1 is write
        mov     $1, %rdi                # file handle 1 is stdout
        mov     $message, %rsi          # address of string to output
        mov     $13, %rdx               # number of bytes
        syscall                         # invoke operating system to do the write
		
        # exit(0)
        mov     $60, %rax               # system call 60 is exit
        xor     %rdi, %rdi              # we want return code 0
        syscall                         # invoke operating system to exit
message:
        .ascii  "Hello, world\n"
```

####Programming with a C Library
1. In libc.a or libc.so
2. C library defines _start
3. Define main and end with ret
4. Sample 
	
```assembly
; --NASM-----------------------------------------------------------------------------------
; Writes "Hola, mundo" to the console using a C library. Runs on Linux or any other system
; that does not use underscores for symbols in its C library. To assemble and run:
;
;     nasm -felf64 hola.asm && gcc hola.o && ./a.out
; ----------------------------------------------------------------------------------------

global  main
extern  puts
			
section .text
main:                                   ; This is called by the C library startup code
        mov     rdi, message            ; First integer (or pointer) argument in rdi
        call    puts                    ; puts(message)
        ret                             ; Return from main back into C library wrapper
message: 
       db      "Hola, mundo", 0        ; Note strings must be terminated with 0 in C
```

```assembly
# -GAS------------------------------------------------------------------------------------
# Writes "Hola, mundo" to the console using a C library. Runs on Linux or any other system
# that does not use underscores for symbols in its C library. To assemble and run:
#
#     gcc hola.s && ./a.out
# ----------------------------------------------------------------------------------------
	
.global main	
.text
main:                                   # This is called by C library's startup code
        mov     $message, %rdi          # First integer (or pointer) parameter in %rdi
        call    puts                    # puts(message)
        ret                             # Return to C library code
	message:
.asciz "Hola, mundo"            # asciz puts a 0 byte at the end
```

-------------------------
