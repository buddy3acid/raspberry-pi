# Search for all source files in the current directory
# and save the names to the DIR_examples_SRCS variable
aux_source_directory(. DIR_examples_SRCS)

include_directories(../lib/Config)
include_directories(../lib/Infrared)
include_directories(../lib/HTTP)
include_directories(../lib/MQTT)
include_directories(../lib/AT)
include_directories(../lib/GPS)

# Generate link library
add_library(examples ${DIR_examples_SRCS})
target_link_libraries(examples PUBLIC Config Infrared HTTP MQTT AT GPS)