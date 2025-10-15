# Makefile for jbig2-decoder

# Compiler
CXX = g++

# Compiler flags
CXXFLAGS = -std=c++17 -Wall -I./jbig2 -I./support

# Source files
SRCS = jbig2-decoder.cpp \
       jbig2/JBig2_ArithIntDecoder.cpp \
       jbig2/JBig2_Context.cpp \
       jbig2/JBig2_GeneralDecoder.cpp \
       jbig2/JBig2_HuffmanDecoder.cpp \
       jbig2/JBig2_HuffmanTable.cpp \
       jbig2/JBig2_Image.cpp \
       jbig2/JBig2_Object.cpp \
       jbig2/JBig2_PatternDict.cpp \
       jbig2/JBig2_Segment.cpp \
       jbig2/JBig2_SymbolDict.cpp \
       support/file_io_aux.cpp \
       support/fx_codec_fax.cpp \
       support/getopt_pp.cpp \
       support/image_write.cpp \
       support/module.cpp

# Object files
OBJS = $(SRCS:.cpp=.o)

# Executable name
TARGET = jbig2-decoder

# Default rule
all: $(TARGET)

# Rule to link the executable
$(TARGET): $(OBJS)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(OBJS)

# Rule to compile source files into object files
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

# Clean rule
clean:
	rm -f $(OBJS) $(TARGET)
