cmake_minimum_required(VERSION 3.18)
project(range_libc LANGUAGES CXX)

# Targets
#   range_libc  Python extension module from pywrapper/RangeLibc.pyx   (BUILD_PYTHON_WRAPPER)
#   range_lib   C++ benchmark executable from main.cpp                 (BUILD_BENCHMARK)
# WITH_CUDA=AUTO (default) compiles the CUDA ray marching kernels (rmgpu) into both when a
# CUDA compiler is found, ON makes the configuration fail without one, OFF never uses CUDA.
# A build without CUDA still has every CPU range method; rmgpu then refuses to start
# instead of running on the CPU.
set(WITH_CUDA AUTO CACHE STRING "CUDA ray marching (rmgpu): AUTO uses CUDA when a CUDA compiler is found, ON requires it, OFF never uses it")
set_property(CACHE WITH_CUDA PROPERTY STRINGS AUTO ON OFF)
option(BUILD_PYTHON_WRAPPER "Build and install the range_libc Python module" ON)
option(BUILD_BENCHMARK "Build the range_lib benchmark executable" ON)
# set(CHUNK_SIZE 16384)
# set(CHUNK_THREADS 256)
set(CHUNK_SIZE 262144)
set(CHUNK_THREADS 256)
# set(CHUNK_SIZE 65536)
# set(CHUNK_THREADS 256)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake)

SET(BASEPATH "${CMAKE_CURRENT_SOURCE_DIR}")
add_definitions ( -DBASEPATH=${BASEPATH} )

# Use the basepath as a search location for includes
include_directories(${BASEPATH})

include(CheckCXXCompilerFlag)
CHECK_CXX_COMPILER_FLAG("-std=c++11" COMPILER_SUPPORTS_CXX11)
CHECK_CXX_COMPILER_FLAG("-std=c++0x" COMPILER_SUPPORTS_CXX0X)
if(COMPILER_SUPPORTS_CXX11)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
elseif(COMPILER_SUPPORTS_CXX0X)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x")
else()
        message(STATUS "The compiler ${CMAKE_CXX_COMPILER} has no C++11 support. Please use a different C++ compiler.")
endif()

# set(CMAKE_CXX_FLAGS "-march=native -fverbose-asm -ffast-math -fno-math-errno -g -save-temps ${CMAKE_CXX_FLAGS}")
# set(CMAKE_CXX_FLAGS "-march=native -ffast-math -fno-math-errno -g -rdynamic -save-temps ${CMAKE_CXX_FLAGS}")
set(CMAKE_CXX_FLAGS "-march=native -ffast-math -fno-math-errno ${CMAKE_CXX_FLAGS} -O3")
# set(CMAKE_CXX_FLAGS "-fverbose-asm -ffast-math -fno-math-errno -save-temps ${CMAKE_CXX_FLAGS}")
# set(CMAKE_CXX_FLAGS "-g -save-temps ${CMAKE_CXX_FLAGS}")

set(CMAKE_BUILD_TYPE Release)

set(RANGE_LIBC_CUDA OFF)
if (WITH_CUDA)
	# nvcc is usually not on PATH in the non-interactive shells of a Jetson
	if (NOT CMAKE_CUDA_COMPILER AND NOT DEFINED ENV{CUDACXX})
		find_program(RANGE_LIBC_NVCC nvcc HINTS ENV CUDA_HOME ENV CUDAHOME /usr/local/cuda PATH_SUFFIXES bin)
		if (RANGE_LIBC_NVCC)
			set(CMAKE_CUDA_COMPILER ${RANGE_LIBC_NVCC})
		endif()
	endif()
	if (WITH_CUDA STREQUAL "AUTO")
		include(CheckLanguage)
		check_language(CUDA)
	endif()
	if (CMAKE_CUDA_COMPILER OR NOT WITH_CUDA STREQUAL "AUTO")
		set(RANGE_LIBC_CUDA ON)
	endif()
endif()

if (RANGE_LIBC_CUDA)
	# compile the kernels for the GPU of this machine unless told otherwise,
	# for example with -DCMAKE_CUDA_ARCHITECTURES=87
	if (NOT DEFINED CMAKE_CUDA_ARCHITECTURES AND NOT DEFINED ENV{CUDAARCHS}
			AND NOT CMAKE_VERSION VERSION_LESS 3.24)
		set(CMAKE_CUDA_ARCHITECTURES native)
	endif()
	enable_language(CUDA)
	find_package(CUDAToolkit REQUIRED)
	message(STATUS "range_libc: CUDA ${CUDAToolkit_VERSION}, architectures '${CMAKE_CUDA_ARCHITECTURES}'")

	# the two copies of the kernels are duplicates and have to stay identical
	file(SHA256 ${BASEPATH}/includes/kernels.cu KERNELS_INCLUDES_HASH)
	file(SHA256 ${BASEPATH}/pywrapper/kernels.cu KERNELS_PYWRAPPER_HASH)
	if (NOT KERNELS_INCLUDES_HASH STREQUAL KERNELS_PYWRAPPER_HASH)
		message(FATAL_ERROR "includes/kernels.cu and pywrapper/kernels.cu differ. Keep them identical.")
	endif()
	set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
		${BASEPATH}/includes/kernels.cu ${BASEPATH}/pywrapper/kernels.cu)

	add_definitions(-DUSE_CUDA=1)
	add_definitions(-DCHUNK_SIZE=${CHUNK_SIZE})
	add_definitions(-DNUM_THREADS=${CHUNK_THREADS})
else()
	message(WARNING "range_libc: building WITHOUT CUDA (WITH_CUDA=${WITH_CUDA}). "
		"The CPU range methods work, the rmgpu range method will refuse to start.")
	add_definitions(-DUSE_CUDA=0)
endif()

if (BUILD_BENCHMARK)
	# EXCLUDE_FROM_ALL keeps the vendored gflags out of the install tree
	add_subdirectory(${BASEPATH}/vendor/gflags EXCLUDE_FROM_ALL)

	set(BENCHMARK_SRCS main.cpp vendor/lodepng/lodepng.cpp)
	if (RANGE_LIBC_CUDA)
		list(APPEND BENCHMARK_SRCS includes/kernels.cu)
	endif()
	add_executable(range_lib ${BENCHMARK_SRCS})
	target_link_libraries(range_lib gflags pthread)
	if (RANGE_LIBC_CUDA)
		target_link_libraries(range_lib CUDA::cudart)
	endif()
endif()

if (BUILD_PYTHON_WRAPPER)
	find_package(Python3 REQUIRED COMPONENTS Interpreter Development.Module NumPy)
	execute_process(
		COMMAND ${Python3_EXECUTABLE} -c "import Cython; print(Cython.__version__)"
		OUTPUT_VARIABLE CYTHON_VERSION OUTPUT_STRIP_TRAILING_WHITESPACE
		RESULT_VARIABLE CYTHON_MISSING ERROR_QUIET)
	if (CYTHON_MISSING OR CYTHON_VERSION VERSION_LESS 3.0)
		message(FATAL_ERROR "The Python wrapper needs Cython >= 3.0 for ${Python3_EXECUTABLE} "
			"(found '${CYTHON_VERSION}'). Install it or pass -DBUILD_PYTHON_WRAPPER=OFF.")
	endif()
	message(STATUS "range_libc: Python ${Python3_VERSION}, Cython ${CYTHON_VERSION}, NumPy ${Python3_NumPy_VERSION}")

	set(WRAPPER_PYX ${BASEPATH}/pywrapper/RangeLibc.pyx)
	set(WRAPPER_CPP ${CMAKE_CURRENT_BINARY_DIR}/RangeLibc.cpp)
	add_custom_command(
		OUTPUT ${WRAPPER_CPP}
		COMMAND ${Python3_EXECUTABLE} -m cython --cplus -3 --module-name range_libc
			${WRAPPER_PYX} -o ${WRAPPER_CPP}
		DEPENDS ${WRAPPER_PYX}
		COMMENT "Cythonizing pywrapper/RangeLibc.pyx"
		VERBATIM)

	set(WRAPPER_SRCS ${WRAPPER_CPP} vendor/lodepng/lodepng.cpp)
	if (RANGE_LIBC_CUDA)
		list(APPEND WRAPPER_SRCS pywrapper/kernels.cu)
	endif()
	Python3_add_library(range_libc MODULE WITH_SOABI ${WRAPPER_SRCS})
	target_link_libraries(range_libc PRIVATE Python3::NumPy)
	# -w and -fno-strict-overflow are what the setup.py build passes for the same sources
	target_compile_options(range_libc PRIVATE -w $<$<COMPILE_LANGUAGE:CXX>:-fno-strict-overflow>)
	if (RANGE_LIBC_CUDA)
		target_link_libraries(range_libc PRIVATE CUDA::cudart)
		set_target_properties(range_libc PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
	endif()

	set(RANGE_LIBC_PYTHON_INSTALL_DIR
		"lib/python${Python3_VERSION_MAJOR}.${Python3_VERSION_MINOR}/site-packages"
		CACHE STRING "Install directory of the Python module, relative to the install prefix")
	install(TARGETS range_libc LIBRARY DESTINATION ${RANGE_LIBC_PYTHON_INSTALL_DIR})
endif()
