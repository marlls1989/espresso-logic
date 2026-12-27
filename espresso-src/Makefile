# The sources use `false` as a label, which C23 reserves and GCC 15 onwards compiles as by default.
# `override` keeps the standard when CFLAGS is given on the command line.
override CFLAGS += -std=gnu17

SRC := $(wildcard *.c)

OBJ := ${SRC:.c=.o}

TARGETDIR := ../bin
TARGET := $(TARGETDIR)/espresso

all: prepare $(TARGET)

prepare:
	mkdir -p $(TARGETDIR)

$(TARGET): $(OBJ)
	$(LINK.c) $(OBJ) -o $(TARGET)

clean: 
	@- $(RM) -r $(TARGETDIR)
	@- $(RM) $(OBJ)

