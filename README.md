# Matrix Calculator (MASM Assembly)

This is an interactive, 32-bit x86 assembly matrix calculator written in MASM. The program is in [`MatrixCalculator.asm`](MatrixCalculator.asm) and uses the Irvine32 library for console input/output and Windows heap functions.

## Features

Choose an operation from the menu:

1. Add two matrices
2. Subtract one matrix from another
3. Multiply a matrix by a constant
4. Multiply two matrices
5. Calculate a determinant
6. Transpose a matrix

Determinants are implemented for 2x2 and 3x3 matrices. Although the menu also offers 4x4, that procedure is currently empty, so its displayed result is not meaningful.

## Requirements

- Windows with the 32-bit Microsoft Macro Assembler (`ml.exe`) and linker (`link.exe`), available from a Visual Studio or Visual Studio Build Tools Developer Command Prompt with MASM installed.
- The 32-bit Irvine32 library, including `Irvine32.inc`, `Macros.inc`, and `Irvine32.lib`.

Configure the Irvine32 include and library directories for your local installation. This repository does not include the Irvine32 files or a Visual Studio solution/project.

## Build and run

From the repository directory in the Developer Command Prompt, assemble and link the source. Replace `C:\Irvine` with the directory containing your Irvine32 files:

```bat
ml /c /coff /I "C:\Irvine" MatrixCalculator.asm
link /SUBSYSTEM:CONSOLE /LIBPATH:"C:\Irvine" MatrixCalculator.obj Irvine32.lib kernel32.lib user32.lib
MatrixCalculator.exe
```

If the linker cannot find a Windows import library, ensure the Visual Studio C++ build tools and Windows SDK are installed and that you are using their Developer Command Prompt.

## Using the calculator

- Enter the operation number shown in the menu.
- For matrix operations, enter the row count and then the column count when prompted. Enter each matrix's elements in row-major order, using signed integer values.
- For matrix multiplication, enter the second matrix's row count when prompted; it must equal the first matrix's column count. Then enter the second matrix's column count and its elements.
- For determinants, enter `2`, `3`, or `4` to select the matrix size, then enter the matrix elements.
- The menu is shown again after each operation. Enter `1` through `6` to choose another operation.

The source stores most matrix elements in signed bytes, and multiplication results in signed words. Values can overflow or be truncated, and matrix dimensions are not comprehensively bounds-checked; use small matrices that fit the statically allocated buffers.
