##1.哪些c#语法不支持？
c# 6.0 新增的语法暂时没有实现，一些与Nullable相关的未实现，包含对应的运算符以及Nullable类。未来会陆续实现对其的支持。Checked，Unchecked ，Sizeof，这几个运算符不打算支持

##2.支持哪些.net framwrok 类库？
具体已经实现的见[CoreSystem.lua](https://github.com/sy-yanghuan/bridge.lua/tree/master/Compiler/Lua/CoreSystem.Lua/CoreSystem),后面可能会在增加一些常用的，但是原则上不会再增加多少， 因为这些已经够用了，已经包含了完整的泛型集合类以及linq。

##3.如果使用到了第三方类库怎么办？
通过命令行参数‘-l ’,加入第三方库的dll，这样转换会通过。但是需要自行把第三方库导入到lua环境，并保证接口调用规则。如果有第三方库的源码，也可以直接将其转换为lua后使用。


