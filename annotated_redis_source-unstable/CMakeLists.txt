cmake_minimum_required(VERSION 3.8)
project(annotated_redis_source-unstable)

set(CMAKE_C_STANDARD 99)

set(SOURCE_FILES ./src/redis.c ./src/redis.h )
add_library(annotated_redis_source-unstable ${SOURCE_FILES})

set(INC_DIR ./deps/lua/src ./deps/hiredis ./deps/jemalloc/src ./deps/hiredis ./deps/hiredis/adapters)

include_directories($(INC_DIR))
