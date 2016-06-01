####Gcc attribute((packed)) alignment

Packed keyword will pack structure field to at least 1 byte for alignment.
```c
struct gdt_attribute_flags {
    uint8 avl: 1;
    uint8 pack:1;
    uint8 db:  1;
    uint8 g:   1;
} __attribute__((packed)); // obtain 1 byte.

struct gdt_entry {
    uint16                      lmt_l;
    uint32                      base_l:24;
    struct gdt_attribute_access access;
    uint8                       lmt_h:4; // obtain 1 byte
    struct gdt_attribute_flags  flags;   // obtain 1 byte
    uint8                       bass_h;
} __attribute__((packed));
```
-----------------------------

###Bit-Field in C:
	
    take little-endian as sample, unsigned int.  

    mem:    0x01020304
    layout: 0x04030201

    When using bits field in structure of C, there are some rules, if same type of consequent element, it will fill into one-type-size.  

1. It no sufficient space, it will align to type boundary
2. If different type, compiler dependency

```c	
Struct float_bits{
    Unsigned f:23; // low 23 bits of unsigned layout
    Unsigned e:8;  // middle 8 bits of unsigned layout
    Unsigned s:1;  // highest bit of unsigned layout
};
```	

    This mechanism expect programers take little attention on different endians different architecture. We do not need to take care about how it stored in a unsigned type in memory, just specific that this member use the high/middle/low bits of a unsigned type layout.

    In little endian, high bits are located at high memory, so here we take s field at last. In addition, in big-endian architecture, it need to verify if stored in reverse sequence in structure definition.
----------------------------------
