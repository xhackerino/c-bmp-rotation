# BMP rotation in C

A command-line program that rotates a 24-bit BMP image by 90 degrees counterclockwise. University coursework, autumn 2022.

It reads and writes the BMP format directly, without image libraries: the packed file header, the padding at the end of each row and the pixel data in manually allocated memory.

```
solution/src/bmp.c        reads and writes BMP files
solution/src/rotation.c   rotates the pixels
solution/src/image.c      allocates an image
solution/src/main.c       command line
```

## Run it

```bash
cmake -B build
cmake --build build
./build/solution/image-transformer input.bmp output.bmp
```

Only uncompressed 24-bit BMP files are supported.

## Tests

Three sample images are compared with their expected results:

```bash
cmake --build build --target check
```

Without CMake, `clang -std=c17 -Isolution/include solution/src/*.c -o image-transformer` builds the program too.

The test program in `tester/` and the build files came with the assignment. The code in `solution/` is mine.
