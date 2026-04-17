file(GLOB SRC "./*.cpp")
add_executable(wincap WIN32 ${SRC})
target_link_libraries(wincap PRIVATE RuntimeObject D3D11 Shcore d2d1 Dwmapi CoreMessaging)
target_include_directories(wincap PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})