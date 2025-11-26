# Search for all source files in the current directory
# and save the names to the DIR_GPS_SRCS variable
aux_source_directory(. DIR_GPS_SRCS)
include_directories(../Config)

# Generate link library
add_library(GPS ${DIR_GPS_SRCS})
target_link_libraries(GPS PUBLIC Config)