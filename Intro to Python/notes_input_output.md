You can print multiple objects by just listing them one after the other as arguments to print().

By default, multiple items are separated by spaces. You can use a different separator with the sep keyword argument (we discuss keyword arguments in the Core Curriculum):

print(1, 2, 3, 'a', 'b', sep=',')      # 1,2,3,a,b
print('a', 'b', 'c', 'd', 'e', sep='') # abcde

The end keyword argument defines what print() prints after it's printed the last argument. By default, it prints a newline (\n).
The most common reasons for using end are compatibility with Windows (which sometimes needs a newline of \r\n) and for suppressing
the newline altogether. Here are two examples:

print(1, 2, 'a', 'b', sep=',', end=' <-\n')
1,2,a,b <-

print('a', 'b', end='', sep=','); print('c', 'd', sep=',')
a,bc,d

Note the semicolon (;) on line 4: that's an easy way to enter multiple statements on a single line. Mostly, you should only use semicolons like this in the REPL.

input()

