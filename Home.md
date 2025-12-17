`c++utils` is a dependency-free alternative to C++ STL, requiring only C++11-compliant compiler and some headers that are included with every compiler.

All of contents of this library is always in the `utl` namespace.
All of the header files are in the `utils` directory in `include` directory.

This page is going to be much more well-maintained than the rest of the wiki, so if you are just looking for information about what classes does this library have, use this page. The detailed description is still useful, as it provides examples and all the information about methods.

Basic elements:

- `utl::vector`, almost the same exact thing as `std::vector`, available in `utils/vector.hpp`
- `utl::string`, a string class stored on the heap, an alternative to `std::string`, available in `utils/string.hpp`
- `utl::array`, an array class stored on the heap, an alternative to `std::array`, available in `utils/array.hpp`
- `utl::array_2d`, a two-dimensional version of the `utl::array`, available in `utils/array.hpp`
- `utl::ptr` and `utl::weak_ptr` are RAII classes for managing pointers. `utl::ptr` automatically cleans up the pointer in the destructor, `utl::weak_ptr` has destroy() method that does the cleanup, but it's not automatic. They are available in `utils/memory.hpp`
- `utl::heap()` and `utl::ufree()` functions for allocating and deallocating memory on the heap. Available in `utils/memory.hpp`
- `INDEXABLE_DECL()` and `INDEXABLE_IMPL()` macros that take type and generate indexing system for that specific type using `utl::Indexable_<T>`. `INDEXABLE_DECL` should be used in header files, and `INDEXABLE_IMPL` is for source files. After that, you can use `*type*_index_*` functions, such as `*type*_index_add()` which takes utl::Indexable_<type> and adds it to the owner. Then, there is `*type*_index_get()` which takes a const char* ID and returns a pointer to the element with that specific ID. Available in `utils/index.hpp`
- `utl::log()` and `utl::println()` functions for logging and printing to the console. `utl::println()` can take both const char*, and `utl::string` as an input string. `utl::log()` automatically gets current time and formats the string, for more information see `utils/logger.hpp`.
- `utl::option<T>` class, works the same way as Rust's Option<T> enum. So if it is set to Some, you can extract the value using `unwrap()` method, and it crashes if the object is set to None. In that case, you can use `unwrap_or_else()` method, where you can pass in a function that returns a fallback value. A lot less safe than Rust btw.

Since the headers and source files are fairly simple, you can just browse them for answers. 