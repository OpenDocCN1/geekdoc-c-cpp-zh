progress. The compressed file has .cmp as the extension (line 30). The decompressed file has .res (meaning restored) extension.

# 27.4.3 Makefile

The main function is designed to be tested by this Makefile:

```
```
# CH27: Makefile
WARNING = -Wall -Wshadow --pedantic
ERROR = -Wl=Werror
GCC = gcc -std=c99 -g $(WARNING) $(ERROR)
VAL = valgrind --tool=memcheck --log-file=vlog --leak-check=full --verbose
SRCS = main.c occur.c compress.c list.c tree.c bits.c decompress.c
OBJS = $(SRCS:%.c=%.o)

huffman: $(OBJS)
	$(GCC) $(OBJS) -o huffman

compress: testgen huffman
	rm -f -r compressed
	mkdir compressed
	for origpath in original/*; do \
		filename=$$(basename $$origpath); \
		./huffman c $$origpath compressed/$$filename; \
	done

decompress: compress
	rm -f -r restored
	mkdir restored
	for comppath in compressed/*cmp; do \
		filename=$$(basename $$comppath); \
		echo $$filename; \
		./huffman d $$comppath restored/$$filename; \
	done
	# compare the original with the decompressed files
	for origpath in original/*; do \
		filename=$$(basename $$origpath); \
		echo $$filename; \
		diff $$origpath restored/$$filename.cmp.res; \
	done

testgen: testgen.c
	$(GCC) testgen.c -o testgen
	for num in 1 2 3 4 5 6 7 8; do \
		./testgen cases/case$$num original/input$$num; \
	done

memory1: huffman
	$(VAL) ./huffman c original/King1963 compressed/ King1963

memory2: huffman
```
```