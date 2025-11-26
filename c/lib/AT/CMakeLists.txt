# Search for all source files in the current directory
# and save the names to the DIR_AT_SRCS variable
aux_source_directory(. DIR_AT_SRCS)
include_directories(../Config)

# Generate link library
add_library(AT ${DIR_AT_SRCS})
target_link_libraries(AT PUBLIC Config)