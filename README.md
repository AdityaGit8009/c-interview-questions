# C Interview Questions

## How do arrays and pointers differ?

An array contains elements in contiguous storage. A pointer holds an address. An array expression converts to a pointer to its first element in most expressions.

## Why does sizeof sometimes give the wrong array length inside a function?

An array parameter is adjusted to a pointer. Inside that function sizeof measures the pointer, so pass the element count separately.

## How long does a local variable live?

An ordinary automatic local variable lives until execution leaves its block. A static local variable retains its value across calls.

## What is a dangling pointer?

It points to storage whose lifetime has ended. Returning the address of an automatic local variable creates this problem for the caller.

## How should a caller handle realloc failure?

For a positive requested size, store the result in a temporary pointer. On failure the original allocation remains valid.

## Practice

Sketch a dynamically growing array. Explain how you would check for size overflow, handle allocation failure and release the buffer.


## Interview follow-ups

### What does sizeof("cat") return?

Four bytes. The string literal includes a terminating zero byte, while strlen("cat") counts three characters.

### Is a three-byte array containing c, a and t a C string?

It needs a terminator to be a C string. With only those three bytes, use a length-aware operation.

### How do char s[] = "cat" and const char *p = "cat" differ?

The array contains a writable copy. The pointer refers to a string literal, and attempting to modify the literal has undefined behavior.

### How do you change a caller's pointer in a function?

Return the new pointer or accept a pointer to the caller's pointer. Assigning to an ordinary pointer parameter changes the local copy.

### How does a linked-list node refer to its own type?

Declare a member such as struct node *next. The pointer has a known size while the structure definition is still incomplete.

### What does p->length mean?

It accesses the length member of the structure or union that p points to. The equivalent expression is (*p).length.

### Why can sizeof(struct S) exceed the sum of its member sizes?

The implementation can insert padding between members and at the end to satisfy alignment requirements.

### What differs between a struct and a union?

Structure members have separate storage. Union members overlap, so a union suits a value with alternative representations. A separate tag can track the active choice.

## Further reading

[GNU C Reference Manual](https://www.gnu.org/software/gnu-c-manual/gnu-c-manual.pdf)
