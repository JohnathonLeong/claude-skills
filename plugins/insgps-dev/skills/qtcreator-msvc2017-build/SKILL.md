---
name: qtcreator-msvc2017-build
description: Build setup for plain C++ (non-Qt) projects built with Qt Creator 4.11.2 on Windows using the Qt 5.14.2 MSVC2017 32-bit kit - qmake .pro/subdirs layout, compiler flags, and how to verify such code from a Linux cloud session. Use when creating or changing build files for that toolchain.
---

# Qt Creator 4.11.2 + Qt 5.14.2 MSVC2017 32-bit (Windows)

User's toolchain (from "About Qt Creator"): Qt Creator 4.11.2, based on Qt 5.14.2
(MSVC 2017, 32 bit), built Mar 27 2020, revision 699407b4ba.
Kit: "Desktop Qt 5.14.2 MSVC2017 32bit". Qt is used as the IDE/build tool; library
code does not link Qt (GUI clients may).

## Build system
- qmake is the natural fit for Qt Creator 4.11 (CMake also works, 3.x via the kit).
  Check the project skill for which one was chosen before writing build files.
- Multi-module layout with qmake: a top-level `TEMPLATE = subdirs` project, one
  `TEMPLATE = lib` + `CONFIG += staticlib` per portable module, `TEMPLATE = app` per
  client. Use `.depends` in the subdirs file so libraries build first.

## Non-Qt console app / static lib template
```qmake
TEMPLATE = app            # or lib + CONFIG += staticlib
CONFIG  += console c++11 warn_on
CONFIG  -= app_bundle qt
INCLUDEPATH += $$PWD/..

win32-msvc* {
    # MSVC 2017 has no C++11-only mode; C++11 is kept by coding rules.
    QMAKE_CXXFLAGS += /permissive- /W4
    QMAKE_CXXFLAGS -= -EHsc            # only if exceptions are banned
    DEFINES        += _CRT_SECURE_NO_WARNINGS
}
*-g++*|*-clang* {
    QMAKE_CXXFLAGS += -std=c++11 -pedantic -Wall -Wextra -nostdinc++
}
```
Linking a static lib from an app:
`LIBS += -L$$OUT_PWD/../core/$$DESTDIR_SUFFIX -lcore` and `PRE_TARGETDEPS` for rebuilds;
debug/release subfolders differ on MSVC (`debug/`, `release/`).

## MSVC 2017 notes
- 32-bit x86, SSE2 by default: `double` is native; `/fp:precise` default is right for
  navigation maths.
- `CONFIG += c++11` has no effect on MSVC; it always compiles C++14.
- `<math.h>` needs `_USE_MATH_DEFINES` for `M_PI` - do not rely on it; define own constants.

## Verifying from a Linux cloud session
The cloud container has no MSVC or Qt. Verify portable code with GCC:
```bash
g++ -std=c++11 -pedantic -Wall -Wextra -nostdinc++ -fno-exceptions -fno-rtti -I. -c src/*.cpp
```
and run unit tests built the same way. Say clearly that the MSVC build itself was not
tested; the user builds in Qt Creator on Windows.
