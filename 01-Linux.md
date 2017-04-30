# Linux cheat sheet

## File/Directory

- [cp]() [mv]() [rm]()
- [mkdir]() [rmdir]()

## Piping and redirection

Programs have 3 data streams as followings :

- STDIN  (0) - standard input (your input data).
- STDOUT (1) - standard output (your program's output)
- STDERR (2) - standard error (error messages produced by system/program)

### I/O redirection

 - **>** redirect STDOUT into a file. overwrite the file if the file exists.

```
for i in $(seq 1 1 10)
do
 ls > numbers.txt;
done
```

 - **>>** redirect STDOUT to the end of the file. it append new result to the end of the file. 

```
for i in $(seq 1 1 10)
do 
 ls >> numbers.append.txt
done
```

 - '<'   
```

```

### pipes
 - '|'  : 


###

## Managements

- [useradd]
- [

## Mornitoring tools

- [top]()
- [nmon]()

