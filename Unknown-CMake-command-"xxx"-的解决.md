# Unknown CMake command "xxx" 的解决

为接入curl编写CMakeLists.txt碰到报错
Unknown CMake command "check_symbol_exists".

然后cmake --version为3.16，查到的check_symbol_exists文档也是3.16

很疑惑为啥会报错，fips不支持这个版本？

但是理论上fips又不会给cmake重复造轮子，这个报错就肯定是cmake自己报的。

那就是cmake的编写出了错，一番查找之后发现要先include才能食用这个macro。如下：

`include(CMakeDependentOption)`
`include(CheckCCompilerFlag)`
`include(CheckStructHasMember)`
`include(CheckFunctionExists)`
`include(CheckIncludeFile)`
`include(CheckIncludeFiles)`
`include(CheckLibraryExists)`
`include(CheckSymbolExists)`
`include(CheckTypeSize)`
`include(CheckCSourceCompiles)`
`include(CheckStructHasMember)`
`include(CheckCCompilerFlag)`

