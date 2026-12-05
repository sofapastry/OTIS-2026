cmake_minimum_required(VERSION 3.10)

project(ii02919_task_02_src LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(ii02919_task_02
    main.cpp
    MultiStepModel.cpp
    QuadraticFeedback.cpp
    HarmonicODE.cpp
    InputSignal.cpp
    ProcessFactory.cpp
    StabilityAnalyzer.cpp
)

target_include_directories(ii02919_task_02 PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
)
