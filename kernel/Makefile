# Makefile for building EOS kernel
TARGET_NAME=kernel
BUILD_DIR=../build
SRC_DIR=.

# Full path to target using proper Makefile path concatenation
TARGET := $(BUILD_DIR)/$(TARGET_NAME)

INCLUDE_DIR=..

# AS = i686-elf-as
CC = gcc

# LDFLAGS=-T linker.ld -ffreestanding -nostdlib -lgcc
LDFLAGS=

ifeq ($(DEBUG), 1)
	CCFLAGS=-std=gnu99 -g -Wall -Wextra -I $(INCLUDE_DIR)
else
	CCFLAGS=-std=gnu99 -Wall -Wextra -I $(INCLUDE_DIR)
endif

# Source files
SRC = \
	main.c \
	dir1/dir2/lib1.c

# Convert source files to object files in build directory
OBJ = $(SRC:%.c=$(BUILD_DIR)/$(dir $(SRC_DIR))/%.o)

# # Tell make where to find source files
# vpath %.c $(SRC_DIR)

all: $(TARGET)

$(TARGET): $(OBJ)
	@mkdir -p "$(BUILD_DIR)"
	$(CC) $(LDFLAGS) -o "$@" $(OBJ)

# Pattern rule for C source files
$(BUILD_DIR)/%.o: %.c
	@mkdir -p "$(dir $@)"
	$(CC) $(CCFLAGS) -c -o "$@" "$<"

clean:
	rm -rf "$(BUILD_DIR)"

.PHONY: all clean
