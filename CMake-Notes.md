# How CMake Works

Software development involves many different parties with different responsibilities and priorities.
CMake is designed to satisfy different groups; to make things concrete I'll use different personas[^1].


## Key Roles

- Joe is a **SML/NJ developer**.
  His job is to write code and run tests.
  This may involve switching between different dependency versions and swapping between Debug and RelWithDebInfo builds to test correctness and speed respectively.

- Sam is an SML/NJ **end-user**.
  He is a university student whose teacher told him that he needs SML/NJ, but needs to build from source.
  The main ask is that the installation works in a predictable manner.

- Debbie is a **Debian package maintainer**.
  Her responsibility is to maintain the Debian `smlnj` package.
  The distribution has some required policies on whether or not to include debug symbols, handling binary stripping, and the use of compiler flags that deal with hardening.
  Because of this, she may also re-bootstrap the project to not distribute any binary file downloaded from `smlnj.org`.
  The build system also needs to be offline, so all files must be downloaded before the build starts.

## General rules

Because Joe writes files for himself, Sam, and Debbie, there are some important guidelines to follow to make sure no one steps on each-other's feet:

1. Don't set `CMAKE_*` variables in CMakeLists.txt

  Every variable that begins with `CMAKE_` configures a policy, for example `CMAKE_C_FLAGS` for C compiler flags.
  This is how Debbie implements rules like "all C programs are compiled with -fstack-protector-strong"

2. Use CMakePresets.json for presets, not for normal builds

  Manually writing out CMake configuration flags is not always fun: Joe is always going to build testing-only binaries,
  while that's something Sam never wants enabled. And for SML/NJ releases on MacOS, there are a set of flags that need
  to be passed to the compiler that are usually left disabled.
  
  But Debbie needs to be able to override all of the `CMAKE_` variables that Joe and Sam often set.
  Joe might always enable `-Wall -Werror`, while Debbie needs to ensure new compiler versions don't break the build system.
  The preset file may also default the build directory, which may not be okay for some meta-builders (ex. `dpkg-buildpackage`).
  Thus CMakePresets.json should be limited to **optional** but otherwise useful configuration options.

3. Properly separate independent sections of the build process

  Joe may want to run Continuous Integration whenever a feature is proposed.
  Most changes to SML/NJ do not touch the LLVM subsystem, so it is not necessary to rebuild it every time a change is made in the main repo.
  By allowing each CMake project to be separate (ie. using `find_package()`), a single LLVM build can service many different SML/NJ builds.

## CMake targets

Modern CMake[^2] is based around *targets*. These are usually created with `add_executable` and `add_library`.
These targets can be marked as dependencies of each other, and marked for installation.


[^1]: This idea was taken from the Kubernetes Gateway API docs

[^2]: CMake 3.0+