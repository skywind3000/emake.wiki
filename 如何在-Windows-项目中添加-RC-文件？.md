可以用 `prebuild` 事件，比如我一个项目里的例子：

```cpp
//! flag: -static
//! src:
//! link: stdc++, shlwapi, resource.o
//! prebuild: windres resource.rc -o resource.o
//! mode: win
//! int: objs
```

每次需要编译时，会调用 `windres` 去编译 `resource.rc` 成 `resource.o`，然后连接阶段直接写明连接 `resource.o` 即可。

