### О `cmake`

Результат работы `cmake` - файлы сборки `Makefile`, `Ninja` и [др](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html).

Конфигурационный файл `cmake` называется `CMakeLists.txt`. Такой файл вы можете найти в корневой директории нашего проекта.
Дополнительно могут быть определены другие файлы `cmake`-файлы, традиционно их расширение  - `*.cmake`. В нашем проекте таким файлом является
`cmake/gtest.cmake`.

Надлежащее изучение `cmake` стоит начать с его [документации](https://cmake.org/cmake/help/latest/index.html). Здесь будет краткое введение
на примере нашего проекта.

Разберем построчно содержимое нашего [CMakeLists.txt](https://github.com/czertyaka/prosoft-c-stack/blob/master/CMakeLists.txt).
Инструкцию по сборке проекта с его использованием можно найти в
[README.md](https://github.com/czertyaka/prosoft-c-stack/blob/master/README.md).

1. Первая строчка главного `CMakeLists.txt` проекта - указание минимально необходимой версии. В нашем проекте, если вы попробуете
сгенерировать файлы сборки утилитой `cmake`с версией, например, 2.8, то последняя откажется от конфигурации и вы получите сообщение об ошибке.
К сожалению, язык `cmake` очень сильно меняется от версии к версии, и кросс-версионный код на `cmake` писать очень трудно.  

    ```cmake
    cmake_minimum_required(VERSION 3.5)
    ```  


    <details><summary>Пример ошибки неправильной версии</summary>  
        
    ```
    $ make --version
    cmake version 2.8.6
    $ cmake .
    -- The C compiler identification is GNU
    -- The CXX compiler identification is GNU
    -- Check for working C compiler: /usr/bin/gcc
    -- Check for working C compiler: /usr/bin/gcc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working CXX compiler: /usr/bin/c++
    -- Check for working CXX compiler: /usr/bin/c++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    CMake Error at CMakeLists.txt:1 (cmake_minimum_required):
      CMake 3.5 or higher is required.  You are running version 2.8.6
    
    
    -- Configuring incomplete, errors occurred!
    ```
    </details>

2. Имя проекта.  
    ```cmake
    project(cstack)
    ```

3. Включение и выполнить код из дополнительных `cmake`-файлов командой
[include](https://cmake.org/cmake/help/latest/command/include.html).
Файл `gtest.cmake` берется из поддиректории `cmake`. Его содержимое мы рассматривать не будем, обозначу, что в нем прописаны инструкции
по загрузке, конфигурации, сборке и интеграции в наш проект Google Test.
   ```cmake
   include(cmake/gtest.cmake)
   ```

4. Указать компилятору дополнительные пути для поиска заголовочных файлов командой
[include_directories](https://cmake.org/cmake/help/latest/command/include_directories.html?highlight=include_directories).
Данный код добавляет пути до заголовочных файлов Google Test. Эти пути содержатся в переменных `GTEST_INCLUDE_DIRS` и
`GMOCK_INCLUDE_DIRS`, которые были определены в коде `gtest.cmake`.
   ```cmake
   include_directories(${GTEST_INCLUDE_DIRS})
   include_directories(${GMOCK_INCLUDE_DIRS})
   ```
   <details><summary>Hint</summary>
   
   Вы можете посмотреть значение переменной `cmake`, добавив в место, где она используется, команду `message`:
   ```cmake
   message("gtest include dir is ${GTEST_INCLUDE_DIRS}")
   include_directories(${GTEST_INCLUDE_DIRS})
   include_directories(${GMOCK_INCLUDE_DIRS})
   ```
   
   ```
   $ cmake .
   gtest include dir is /home/o.pyhov/projects/cstack/build/googletest-prefix/src/googletest/googletest/include
   -- Configuring done
   -- Generating done
   -- Build files have been written to: /home/o.pyhov/projects/cstack/build
   ```

5. Установка флагов компиляции. Здесь представлен синтаксис для присванивания переменной значения командой
[set](https://cmake.org/cmake/help/latest/command/set.html?highlight=set).
Также продемонстрированы зарезервированные переменные для флагов компиляции C и C++. Они передаются напрямую C и C++ компилятору
соответственно.
Обратите внимание, что переменные `cmake` не требуют дополнительного объявления.
Так, я смог просто присвоить значение переменной `COMMON_FLAGS`, не указав дополлительно, что такая переменная вообще есть.
    ```cmake
    set(COMMON_FLAGS "-Wall -Wextra -Wformat -Wformat-security -Werror")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${COMMON_FLAGS} -fsanitize=undefined -fsanitize=address")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${COMMON_FLAGS}")
    ```

6. Добавление в проект цели библиотеки [add_library](https://cmake.org/cmake/help/latest/command/add_library.html?highlight=add_library).
Первый аргумент - имя библиотеки.
Второй - указание типа, наша библиотека - статическая.
Третий аргумент (и все дальнейшие) - имена файлов, из исходного код которых должны быть собрана библиотека.
Обратите внимание, что команда добавляет именно *цель* сборки. При выполнении команды `$ cmake` сборка не происходит, библиотека соберется
лишь после выполнения `$ make`.
   ```cmake
   add_library(cstack STATIC cstack.c)
   ```

7. Включить тестирование (подробнее в след. пунктах).
   ```cmake
   enable_testing()
   ```

8. Добавить исполняемый файл, команда [add_executable](https://cmake.org/cmake/help/latest/command/add_executable.html?highlight=add_executable).
Первый аргумент - имя выходного файла, второй (и далее) - имена файлов с исходным кодом.
Аналогично команде `add_library`, сборка исполняемого файла не начнется до выполнения `$ make`, команда лишь добавляет цель сборки.
Обратите внимание, что я не указывал явно, какой компилятор использовать, при этом библиотека собирается компилятором C, а исполняемый файл
теста - C++. Насколько я понимаю, `cmake` для выбора компилятора использует расширение файла (`c` vs `cpp`).
   ```cmake
   add_executable(cstack_test test.cpp)
   ```

9. Отдельно указываются библиотеки, с которыми необходимо слинковать исполняемый файл.
    ```cmake
    target_link_libraries(cstack_test
        cstack
        ${GTEST_LIBRARY}
        ${GTEST_MAIN_LIBRARY}
        ${GMOCK_LIBRARY}
        ${GMOCK_MAIN_LIBRARY}
    )
    ```

10. Зарегистрировать исполняемый файл как тест. Команда не имеет эффекта/приводит к ошибке если не было включено тестирование командой `enable_testing`.
Отдельно про тестирование
[тут](https://github.com/czertyaka/prosoft-c-stack/wiki/Appendix-B.-Unit-tests).
    ```cmake
    add_test(NAME cstack_test COMMAND cstack_test)
    ```

`cmake` предоставляет возможность посмотреть команды компиляции, которые зашиты в сгенерированные им файлы сборки. Для этого нужно включить
`cmake`-[опцию](https://cmake.org/cmake/help/latest/command/option.html)
[CMAKE_EXPORT_COMPILE_COMMANDS](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html)
(сделать это можно прямо в командной строке).
В этом случае `cmake` во время выполнения сгенерирует файл `compile_commands.json`.
```
$ cmake ../src -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
-- The C compiler identification is GNU 12.2.1
-- The CXX compiler identification is GNU 12.2.1
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE  
-- Configuring done
-- Generating done
-- Build files have been written to: /home/o.pyhov/projects/cstack/build
$ cat compile_commands.json
[
{
  "directory": "/home/o.pyhov/projects/cstack/build",
  "command": "/usr/bin/cc  -I/home/o.pyhov/projects/cstack/build/googletest-prefix/src/googletest/googletest/include -I/home/o.pyhov/projects/cstack/build/googletest-prefix/src/googletest/googlemock/include  -Wall -Wextra -Wformat -Wformat-security -Werror -o CMakeFiles/cstack.dir/cstack.c.o -c /home/o.pyhov/projects/cstack/src/cstack.c",
  "file": "/home/o.pyhov/projects/cstack/src/cstack.c"
},
{
  "directory": "/home/o.pyhov/projects/cstack/build",
  "command": "/usr/bin/c++  -I/home/o.pyhov/projects/cstack/build/googletest-prefix/src/googletest/googletest/include -I/home/o.pyhov/projects/cstack/build/googletest-prefix/src/googletest/googlemock/include  -Wall -Wextra -Wformat -Wformat-security -Werror -fsanitize=undefined -fsanitize=address -o CMakeFiles/cstack_test.dir/test.cpp.o -c /home/o.pyhov/projects/cstack/src/test.cpp",
  "file": "/home/o.pyhov/projects/cstack/src/test.cpp"
}
]%
```