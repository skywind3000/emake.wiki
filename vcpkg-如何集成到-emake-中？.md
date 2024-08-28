有两种方式导入 vcpkg 中安装的包

## 方法1

由于 vcpkg 安装的包都是位于：

    D:\vcpkg\installed

目录下面的，那么最简单的集成方式就是在 emake.ini 配置里写上 vcpkg 的 include/lib 目录即可：

```ini
[default]
include=d:\vcpkg\installed\x86-mingw-dynamic\include
lib=d:\vcpkg\installed\x86-mingw-dynamic\lib
```

具体是 `x86-mingw-dynamic` 还是 `x86-mingw-static` 要看你 vcpkg install 时候 triplet 设置的是啥，比如：

```bash
vcpkg install --triplet=x86-mingw-static  {package_name}
```

则会安装到 `vcpkg\installed\x86-mingw-static` 下面。

再完善一点，还可以考虑 debug/release 两种配置：

```ini
[default]
include=d:\vcpkg\installed\x86-mingw-dynamic\include
lib@release=d:\vcpkg\installed\x86-mingw-dynamic\lib
lib@debug=d:\vcpkg\installed\x86-mingw-dynamic\debug\lib
```

那么在不同 `profile` 下面就会用到不同的 `-L` 目录。



