# A Makefile for interpreted Python
SOURCES := $(wildcard *.py)

.PHONY: all
all: ../target/main.out
	@echo "Your prob_1_6g.py is symlinked to target/main.out"

../target/main.out: *.py
	@rm -f ../target/main.out
	@cd ../target && ln -s ../src/prob_1_6g.py main.out