# CMakeList.txt: проект CMake для MoreComplProj; включите исходный код и определения,
# укажите здесь логику для конкретного проекта.
#
cmake_minimum_required (VERSION 3.8)

# Включение горячей перезагрузки для компиляторов MSVC, если поддерживается.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

project ("MoreComplProj")

# Добавьте источник в исполняемый файл этого проекта.
add_executable (MoreComplProj "MoreComplProj.cpp" "Figures/EquilateralTriangleClass.h" "Figures/EquilateralTriangleClass.cpp" 
"Figures/FigureClass.h" "Figures/FigureClass.cpp" 
"Figures/IsoscelesTriangleClass.h" "Figures/IsoscelesTriangleClass.cpp" 
"Figures/ParallelogramClass.h"  "Figures/Parallelogram.cpp" 
"Figures/QuadrangleClass.h" "Figures/QuadrangleClass.cpp" 
"Figures/RectangleClass.h" "Figures/RectangleClass.cpp" 
"Figures/RhombusClass.h" "Figures/RhombusClass.cpp" 
"Figures/RightTriangleClass.h" "Figures/RightTriangleClass.cpp" 
"Figures/SquareClass.h" "Figures/SquareClass.cpp" 
"Figures/TriangleClass.h" "Figures/TriangleClass.cpp"
)

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET MoreComplProj PROPERTY CXX_STANDARD 20)
endif()

# TODO: Добавьте тесты и целевые объекты, если это необходимо.
