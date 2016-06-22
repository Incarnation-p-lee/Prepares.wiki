####Grub Boot Header Magic
Grub will seach a Magic number 0x1badb002 in the first 4KB (a page size) of kernel img.

```grub
timeout 5

title	excalibur
	root (fd0)
	kernel /boot/kernel
```

When link to final kernel img, make sure this __BOOT_HEADER_MAGIC__ located in first 4KB.

```assembly
BOOT_PAGE_ALIGN   equ 1 << 0     ; Ask GRUB to page-align all kernel sections
BOOT_MEM_INFO     equ 1 << 1     ; Provide kernel with memory info
BOOT_HEADER_MAGIC equ 0x1badb002 ; Mutiboot magic number, identify as multiboot
                                 ; Do not use BOOT_AOUT_KLUDGE, grub does not
                                 ; pass us a symbol table.

BOOT_HEADER_FLAGS equ BOOT_PAGE_ALIGN | BOOT_MEM_INFO
BOOT_CHECKSUM     equ -(BOOT_HEADER_MAGIC + BOOT_HEADER_FLAGS)                                           
[BITS 32]                                                      
                                                                           
[GLOBAL boot]                    ; Make boot accessible from C code.                                     
[EXTERN code]                    ; Start of .text section
[EXTERN bss]
[EXTERN end]                     ; End of last location section

boot:
    dd BOOT_HEADER_MAGIC         ; Grub search this for 4 byte boundary
    dd BOOT_HEADER_FLAGS         ; Grub load your file / settings
    dd BOOT_CHECKSUM
```

------------------
