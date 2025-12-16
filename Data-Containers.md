The c++utils provides some data containers. They were designed for interoperability with the STL data containers. It means that most of them do have methods that share the same name with the STL containers.

## `utl::vector`

A vector class, a resizable storage unit on the heap, which automatically expands as you add more elements to it.

### Usage / Examples:

```cpp
    utl::vector<int> integers;
    integers.push_back(28);
    integers.push_back(17);

    int secondInteger = integers[1]; // equals to 17
```

**^** Simple `utl::vector` usage, moving some integers around.

```cpp
    utl::vector<int> integers;
    integers.push_back(28);
    integers.push_back(17);

    int segfaultInteger = integers[42]; // this will segfault
```

**^** `operator[]` does not provide any safety checks.

```cpp
    utl::vector<int> integers;
    integers.push_back(28);
    integers.push_back(17);

    for (const int& integer : integers)
    {
        std::cout << "Integer: " << integer << std::endl;
    }
```

**^** Iterating through the vector.
    
```cpp
    utl::vector<int> integers;
    integers.push_back(28);
    integers.push_back(17);

    for (const int* ptr = integers.ptr(), unsigned int i = 0; i < integers.length(); i++, ptr++)
    {
        std::cout << "Integer: " << *ptr << std::endl; // manual iterating, not recommended
    }
```

**^** Manual iterating through the vector. Uses pointers, so the range-loop based iteration is recommended.

### Methods:

- **`void reserve(unsigned int size)`**

Allocates a new block of memory, which size is calculated by (currentCapacity + size), which means that you can put some amount of elements into the vector before it reallocates itself again.

- **`void push_back(const T& element)`**

Adds an element to the vector. If there is not enough space, creates a new block of memory twice as big as the previous one, and copies all of the elements into it.

- **`void pop_back()`**

Simply decrements the size variable by one. It actually does not delete the last element, but it can be overwritten by the next `push_back()` call.

- **`void clear()`**

Destroys the previous memory block, and allocates the new one as if you are making a brand new vector.

- **`T& get(unsigned int index) const`**

Returns a reference to the element at the specified index. Provides no safety checks, so good luck.

- **`unsigned int size() const` & `unsigned int length() const`**

Returns the length of the vector.

- **`void erase(const unsigned int index)`**

Deletes the element of the specified index, and then moves all of the elements after it by one to the left. Does do some safety checks.

- **`T& operator[](unsigned int index)` & `T operator[](unsigned int index) const`**

The same as `get()` method, gets the element at that index.

- **`const T* ptr() const` & `const T* data() const`**

Returns an unmutable pointer that points to the data / memory block.