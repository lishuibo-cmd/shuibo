cmake_minimum_required(VERSION 3.10)
project(lvgl_sim)

set(CMAKE_C_STANDARD 11)

# 1. 自动寻找当前目录下的 SDL2 (确保你把 SDL2 文件夹放进去了)
include_directories(${PROJECT_SOURCE_DIR}/SDL2/include)
link_directories(${PROJECT_SOURCE_DIR}/SDL2/lib)

# 2. 包含根目录，这样编译器就能根据 "lvgl/lvgl.h" 找到文件
include_directories(${PROJECT_SOURCE_DIR})

# 3. 递归寻找所有源码
file(GLOB_RECURSE SOURCES 
    "lvgl/*.c"
    "lv_drivers/*.c"
    "main.c"
    "mouse_cursor_icon.c"
)

add_executable(main ${SOURCES})

# 4. 链接库
target_link_libraries(main mingw32 SDL2main SDL2)
set_target_properties(main PROPERTIES LINK_FLAGS "-mwindows")