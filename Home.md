# Welcome to the faker (?) wiki!

## Why fork ?

Long story short - I needed a library for generating random data, but no existing libraries served my needs. After examining [CPP-Faker](https://github.com/jplflyer/CPP-Faker) and [faker-cxx](https://github.com/cieslarmichal/faker-cxx) I decided to fork and modify the latter.

## Things I needed

- make the library work with C++ 17
- make it compile fast (faker-cxx needed almost 8 min to compile on my M1 Mac)
- make it work fast
- get it reasonably fast (within a week)

## Things I changed

**made the library compatible with C++ 17**. In this mode it uses [tcb-span](https://github.com/tcbrindle/span) instead of `std::span`.

**optimized static data**. Instead of `std::vector<std::string>` the fork uses `std::array<std::string_view>` in most of places. This allowed precompute most of string data (array data and string lengths are computed at build time). I also placed data in separate `.cpp` files, to reduce the compilation overhead.

**optimized generator code**. In most places static data is precalculated. `std::map` and `std::set` were replaced by `std::unordered_map` and `std::unordered_set`, because the latter are up to x2 faster for querying. In many places `std::string` were replaced with `std::string_view`.

**naming conventions**. The fork uses conventions similar to that of standard library, i.e. `snake_case_for_everything`. Also, I replaced classes with static methods with namespaces. Namespaces are extensible, whereas classes aren't. Also, namespaces better suit this case (simple grouping of functions with similar purpose).

**replacing git submodules with package managers**. Using submodules are fine until libraries aren't nested and/or duplicated. In my case  use this library as part of a larger project which also depends on `fmt` and `googletest` of different versions, and obviously it didn't work together. I decided to switch to using CMake's `find_package` and package manager, of which `vcpkg` will be the first.

## Outcomes

On my M1 Mac / Apple Clang 15.x

- library size decreased from 12.4 Mb to 8.0 Mb
- compilation time decreased from 560 sec to 65 sec
- I am able to built the library with gcc-13 (faker-cxx often timed out)

I still have to write benchmarks, but I expect increase in runtime performance for most routines, for some of them as large as x2.