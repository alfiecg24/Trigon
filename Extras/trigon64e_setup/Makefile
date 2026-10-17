TARGET := trigon64e_setup
SRC := $(wildcard src/*.c)
SDK := $(shell xcrun -sdk iphoneos --show-sdk-path)
CC := $(shell xcrun -sdk iphoneos clang)
CFLAGS := -isysroot $(SDK) -arch arm64e -miphoneos-version-min=15.0 -O2 -Wall
LDFLAGS := -framework CoreFoundation -framework IOSurface

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $^
	ldid -Sentitlements.plist $@

clean:
	rm -f $(TARGET)

.PHONY: clean
