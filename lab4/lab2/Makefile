
# Use gcc for C sources and keep producing `prog`
CC=gcc

CFLAGS= -c -Wall

all: prog

prog: main.o isOdd.o isEven.o
	$(CC) main.o isOdd.o isEven.o -o prog

main.o: main.c
	$(CC) $(CFLAGS) main.c

isOdd.o: isOdd.c
	$(CC) $(CFLAGS) isOdd.c

isEven.o: isEven.c
	$(CC) $(CFLAGS) isEven.c

clean:
	rm -rf *.o prog

# is_odd:
# 	gcc isOdd.c -o is_odd

# is_even:
# 	gcc isEven.c -o is_even

# main: