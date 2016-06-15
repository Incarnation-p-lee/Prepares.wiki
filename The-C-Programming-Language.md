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


###Assignment in C
Assignment from one variable to another variable of any other type is valid, not only for basic types.

```c
struct test {
    int a;
    unsigned b;
};

struct test
test_return_whole_struct(void)
{
    struct test t;

    t.a = 0xdead;
    t.b = 0xbeaf;

    return t;
}

struct test out;

int
main(void)
{
    out = test_return_whole_struct();

    printf("%p\n", &out);

    return out.a + out.b;
}

```

For caller, it located sizeof(type) memory in stack, and pass the start address (as the implicit parameter) of this block of memory to callee. If assigned variable is global or static variable, it will store the value from stack to .data segment.

```asm
0804841d <test_return_whole_struct>:
 804841d:	55                   	push   %ebp
 804841e:	89 e5                	mov    %esp,%ebp
 8048420:	83 ec 10             	sub    $0x10,%esp
 8048423:	c7 45 f8 ad de 00 00 	movl   $0xdead,-0x8(%ebp)
 804842a:	c7 45 fc af be 00 00 	movl   $0xbeaf,-0x4(%ebp)
 8048431:	8b 4d 08             	mov    0x8(%ebp),%ecx     // Load the address of return value
 8048434:	8b 45 f8             	mov    -0x8(%ebp),%eax
 8048437:	8b 55 fc             	mov    -0x4(%ebp),%edx
 804843a:	89 01                	mov    %eax,(%ecx)
 804843c:	89 51 04             	mov    %edx,0x4(%ecx)
 804843f:	8b 45 08             	mov    0x8(%ebp),%eax
 8048442:	c9                   	leave  
 8048443:	c2 04 00             	ret    $0x4

08048446 <main>:
 8048446:	8d 4c 24 04          	lea    0x4(%esp),%ecx
 804844a:	83 e4 f0             	and    $0xfffffff0,%esp
 804844d:	ff 71 fc             	pushl  -0x4(%ecx)
 8048450:	55                   	push   %ebp
 8048451:	89 e5                	mov    %esp,%ebp
 8048453:	51                   	push   %ecx
 8048454:	83 ec 14             	sub    $0x14,%esp
 8048457:	8d 45 f0             	lea    -0x10(%ebp),%eax
 804845a:	89 04 24             	mov    %eax,(%esp)           // Put the start address of return value on stack
 804845d:	e8 bb ff ff ff       	call   804841d <test_return_whole_struct>
 8048462:	83 ec 04             	sub    $0x4,%esp
 8048465:	8b 45 f0             	mov    -0x10(%ebp),%eax      // Load the value of all structure
 8048468:	8b 55 f4             	mov    -0xc(%ebp),%edx
 804846b:	a3 24 a0 04 08       	mov    %eax,0x804a024        // Store them to .data segment
 8048470:	89 15 28 a0 04 08    	mov    %edx,0x804a028
 8048476:	c7 44 24 04 24 a0 04 	movl   $0x804a024,0x4(%esp)
```

-----------------------

###Alignment in Structure
The element align of structure always architecture dependency.
```c

#include <stdio.h>

struct test {
    unsigned a;
    unsigned long long b;
    struct test *c;
    struct test *d;
};

int
main(void)
{
    struct test t;

    printf("t.a %p\n", &t.a);
    printf("t.b %p\n", &t.b);
    printf("t.c %p\n", &t.c);
    printf("t.d %p\n", &t.d);

    return 0;
}

for 32-bit
t.a 0xffe2e84c
t.b 0xffe2e850
t.c 0xffe2e858
t.d 0xffe2e85c

for 64-bit
t.a 0x7ffe30b55390
t.b 0x7ffe30b55398
t.c 0x7ffe30b553a0
t.d 0x7ffe30b553a8

```

---------------------

