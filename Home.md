`c++utils` is a dependency-free alternative to C++ STL, requiring only C++11-compliant compiler and some headers that are included with every compiler.

All of contents of this library is always in the `utl` namespace.
All of the header files are in the `utils` directory in `include` directory.

Basic elements:

- `utl::vector`, almost the same exact thing as `std::vector`, available in `utils/vector.hpp`
- `utl::string`, a string class stored on the heap, an alternative to `std::string`, available in `utils/string.hpp`
- `utl::array`, an array class stored on the heap, an alternative to `std::array`, available in `utils/array.hpp`
- `utl::array_2d`, a two-dimensional version of the `utl::array`, available in `utils/array.hpp`
- `utl::ptr` and `utl::weak_ptr` are RAII classes for managing pointers. `utl::ptr` automatically cleans up the pointer in the destructor, `utl::weak_ptr` has destroy() method that does the cleanup, but it's not automatic. They are available in `utils/memory.hpp`
- `utl::heap()` and `utl::ufree()` functions for allocating and deallocating memory on the heap. Available in `utils/memory.hpp`
- `utl::log()` and `utl::println()` functions for logging and printing to the console. `utl::println()` can take both const char*, and `utl::string` as an input string. `utl::log()` automatically gets current time and formats the string, for more information see `utils/logger.hpp`.

Since the headers and source files are fairly simple, you can just browse them for answers. 