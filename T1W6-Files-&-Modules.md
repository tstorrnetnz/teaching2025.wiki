# Files
Reading files and writing to files is essential for most programs - it is how data is stored and retrieved. Fortunately Python has quite a few functions to help you do this and are mostly simple to use.

For you to do:

1. The chapter in Learn Python The Right Way that covers files, [Chapter 13](https://learnpythontherightway.com/chapter/chapter-13.html) is the simplest most readable introduction that I have seen - please read it all. It also includes accessing files from the internet.
1. There are only 4 problems to do - but they may be a bit tricky - and [can be found here.](https://replit.com/@L3python2023/Chapter-13-Files)

# Modules
You should now be (more or less) familiar with the import statement that we sometimes use at the start of a program e.g.

`import string`

`ss =  "Hello World! "`

`tt = ss.swapcase()`

`print(tt)`

This enables us to use some string methods (for example swapcase) that are not loaded by default. What you are actually doing is _importing the string module._

You can import lots of pre-made modules or even build one yourself. In our case, making a test module might be quite useful so that we cam import it wherever we need rather than having to copy the code.

## For You To Do:

1. Read through the very short [Chapter 12: Modules](https://learnpythontherightway.com/chapter/chapter-12.html)
1. Complete the four problems below

## Chapter 13 exercises:

I suggest you create a single file containing the test scaffolding from our previous chapters, and put all functions that require tests into that file.
1. What is the Python interpreter’s response to the following?
    Write a program that reads a file and writes out a new file with the lines in reversed order (i.e. the
    first line in the old file becomes the last one in the new file.)
    Write a program that reads a file and prints only those lines that contain the substring snake.
    Write a program that reads a text file and produces an output file which is a copy of the file, except the first five columns of each line contain a four digit line number, followed by a space. Start numbering the first line in the output file at 1. Ensure that every line number is formatted to the same width in the output file. Use one of your Python programs as test data for this exercise: your output should be a printed and numbered listing of the Python program.
    Write a program that undoes the numbering of the previous exercise: it should read a file with numbered lines and produce another file without line numbers.


