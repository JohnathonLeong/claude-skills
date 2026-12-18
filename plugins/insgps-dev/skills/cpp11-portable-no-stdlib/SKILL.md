---
name: cpp11-portable-no-stdlib
description: Coding rules for portable ANSI C++11 without the C++ standard library (no std::, no STL, no <vector>/<string>/<cmath>/<cstdint>), double-precision numerics, no heap/exceptions/RTTI in library code. Use whenever writing, reviewing or designing C++ code in a project that forbids the standard library or must stay portable to embedded targets.
---

# Portable C++11 without the standard library

Generic rules. A project's own skill may tighten them; it never loosens them silently.

## Language level
- C++11 only. No C++14 or later features (no generic lambdas, no `auto` return
  deduction, no relaxed `constexpr`, no digit separators, no `std::make_unique`).
- MSVC 2017 has no C++11-only switch (its lowest is `/std:c++14`), so the subset is
  enforced by these rules plus a GCC/Clang check build (see below).
- No compiler extensions: include guards instead of `#pragma once`, no `__declspec`
  in portable code, no MSVC-only keywords, no VLA, no `__int64`.

## Banned
- Anything in namespace `std`.
- All C++ library headers: `<vector> <list> <map> <array> <string> <iostream>
  <sstream> <fstream> <algorithm> <memory> <functional> <utility> <limits>
  <thread> <mutex> <chrono> <atomic> <type_traits> <initializer_list>` etc.
- The C++ wrappers of C headers: `<cmath> <cstdint> <cstdio> <cstring> <cstdlib>`
  (they put names in `std::`).
- `M_PI` and other non-standard macros: define constants in the project's own header.

## Allowed C headers (C form only)
`<math.h>` (double functions only: `sin cos sqrt atan2 fabs floor`, never `sinf`),
`<string.h>` (`memcpy memset strlen strncmp`), `<stdlib.h>` (`strtod strtol abs`),
`<stdio.h>` (`snprintf`; real I/O only in client/application code).
Check the project skill: some projects allow fewer.

## Library (core) code
- No dynamic memory: no `new`/`delete`, no `malloc`/`free`. All storage is fixed-size,
  sized at compile time; the host decides where the object lives. Exception allowed by
  a project skill (e.g. class objects created with `new` in constructors, assumed to succeed).
- No exceptions, no RTTI (`dynamic_cast`, `typeid`). Return status enums instead.
- No I/O, no clocks, no OS calls, no globals with mutable state (reentrant: one
  object holds all its state).
- Virtual functions are fine (abstract interfaces for host hooks).
- Templates are fine (core language, no library needed).

## Replacements to write instead of the library
| Need | Write |
|---|---|
| fixed-width integers | own typedefs (`i8..i64`, `u8..u64`, `f32`, `f64`) + `static_assert` on sizes |
| 3-D maths | `Vec3`, `Mat3`, `Quat` with `double` members (name it `Vec3`, never `Vector`, to avoid confusion with `std::vector`) |
| matrices for filters | `Matrix<R, C>` class template with compile-time sizes, fixed `double` array |
| buffers | `RingBuffer<T, N>` fixed-capacity template |
| min/max/abs/swap | small inline functions in the project namespace |
| text parsing (clients only) | `char` arrays + `<string.h>` + `strtod` + own tokenizer |

## Numerics
- One scalar type (`double`) for all algorithm maths unless the project says otherwise.
- Literals as double (`1.0`, not `1.0f`). Convert raw sensor ints/floats to double SI
  units once, at the input boundary.
- Wrap angles explicitly (e.g. yaw differences into [-pi, pi]).

## Enforcement: check build
Compile the portable code with GCC or Clang in addition to the target compiler:
```bash
g++ -std=c++11 -pedantic -Wall -Wextra -nostdinc++ -fno-exceptions -fno-rtti -c file.cpp
```
`-nostdinc++` makes any C++ library include fail to compile. A Linux cloud session can
run this even when the real target is MSVC on Windows.

## Style defaults (unless the project overrides)
- Everything in a project namespace; `enum` values prefixed (`STATE_NAV_IDLE`,
  `TYPE_NAV_COMMAND_START_ALGO`).
- Naming (this user's default): `m` prefix for members (`mState`), `mp` for member pointers
  (`mpInitialization`), `p` for pointers; reference arguments have no prefix.
- Pass by reference everywhere (inputs `const&`); no pointers for passing data.
- Class objects held through member pointers, created with `new` in the constructor and
  deleted in the destructor; copy operations deleted (this user's default).
- One class per header/source pair; include guards `PROJECT_MODULE_FILE_H`.
- Units in names or comments for every physical quantity.
- More of this user's naming defaults: acronyms (IMU, GNSS) stay in capitals in all names;
  enum names start with their kind (Index*, Status*, State*, Type*) and every value carries
  the enum name as upper-snake prefix; enums and structs listed alphabetically, one
  item/member per line; struct members `mTime` first; class files `c<ClassName>.h/.cpp`;
  fixed-size vectors as a struct wrapping an array plus an `Index*` enum with a `*_SIZE` value.
