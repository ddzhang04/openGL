cmake_minimum_required(VERSION 3.15)
project(learnopengl)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(glfw3 REQUIRED)

set(GL_LIBS glfw "-framework OpenGL" "-framework Cocoa" "-framework IOKit")
set(GLAD_SRC glad/src/glad.c)

add_executable(triangle  triangle/triangle.cpp   ${GLAD_SRC})
add_executable(rectangle rectangle/rectangle.cpp ${GLAD_SRC})
add_executable(shaders   shaders/shaders.cpp     ${GLAD_SRC})

foreach(target triangle rectangle shaders)
    target_include_directories(${target} PRIVATE glad/include)
    target_link_libraries(${target} ${GL_LIBS})
endforeach()

# Copy shader files next to the `shaders` binary so relative paths resolve at runtime
add_custom_command(TARGET shaders POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${CMAKE_SOURCE_DIR}/shaders/shader.vs
        ${CMAKE_SOURCE_DIR}/shaders/shader.fs
        $<TARGET_FILE_DIR:shaders>)
