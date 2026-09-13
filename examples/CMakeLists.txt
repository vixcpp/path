cmake_minimum_required(VERSION 3.20)

project(vix_example_path LANGUAGES CXX)

find_package(Vix CONFIG REQUIRED)

set(_vix_path_examples
  filename
  join
  normalize
  relative
)

enable_testing()

foreach (_example IN LISTS _vix_path_examples)
  add_executable("path_${_example}" "${_example}.cpp")
  target_compile_features("path_${_example}" PRIVATE cxx_std_20)
  target_link_libraries("path_${_example}" PRIVATE vix::path)
  add_test(NAME "path.${_example}" COMMAND "path_${_example}")
endforeach()
