# Introduction

Tax filing software that helps students to file taxes the first time through a simple interview process without involving themselves in complicated maths.

## Supported Platforms:

Windows, GCC compiler and Cygwin.

## Prerequisite

GCC Compiler, GNU make. Cygwin for windows.

## Dependent External Libraries
CJSON - https://github.com/DaveGamble/cJSON

Unity - https://github.com/ThrowTheSwitch/Unity

All external libraries are included in the software package.

## Build Project:

Running make will compile tax filing software and tests programs. The test program will run unit test display results.
Navigate to the local repository where the `Makefile` is present run the following to compile the program.

```
make all
```

To run the tests, use the following command.

```
make tests
```

Executable binaries "tax"(Linux/Mac) and "tax.exe"(in windows) files will be placed in bin folder of the project. To run the software:
Using cygwin(Windows)
```
bin/tax.exe
```

Using Mac/Linux
```
bin/tax
```

# Tests

To run the tests from the binary. Run the following command:
Using cygwin(Windows)
```
build/tax_test.exe
```

Using Mac/Linux
```
build/tax_test
```

*Note:* This might contain verbose output which we've cleaned up using `sed` when you run `make tests`.