# Search for all source files in the current directory
# and save the names to the DIR_MQTT_SRCS variable
aux_source_directory(. DIR_MQTT_SRCS)
include_directories(../Config)

# Generate link library
add_library(MQTT ${DIR_MQTT_SRCS})
target_link_libraries(MQTT PUBLIC Config)