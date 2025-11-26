# Search for all source files in the current directory
# and save the names to the DIR_HTTP_SRCS variable
aux_source_directory(. DIR_HTTP_SRCS)
include_directories(../Config)

# Generate link library
add_library(HTTP ${DIR_HTTP_SRCS})
target_link_libraries(HTTP PUBLIC Config)