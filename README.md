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

