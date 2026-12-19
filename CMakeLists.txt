cmake_minimum_required(VERSION 3.16)
project(HuffmanEncodingConsole LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(huffman
    P2/main.cpp
    P2/Bits.cpp
    P2/CompressFileHeader.cpp
    P2/DataFileInfo.cpp
    P2/HuffmanNode.cpp
    P2/HuffmanTree.cpp
    "P2/Static Huffman.cpp"
)

target_include_directories(huffman PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/P2")
