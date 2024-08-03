# Understand
1. [官网](https://www.scitools.com)
2. [破解(仅用于测试/研究)](https://blog.jackeylea.com/crack/how-to-crack-scitools-understand/)
3. 使用体验
   - 生成uml图挺方便
   - 解析CMake项目依赖`compile_commands.json`,而`compile_commands.json`生成,依赖makefile generator/ninja....具体可见[CMAKE_EXPORT_COMPILE_COMMANDS](https://cmake.org/cmake/help/v3.14/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html);
   - 总之,默认对visual studio不太友好...(TODO)https://emacs-china.org/t/visual-studio-2015-17-19-clangd-ccls-compile-commands-json/21129 可能有帮助,未尝试

# CppDepend
1. [官网](https://www.cppdepend.com/)
2. [破解(仅用于测试/研究)]
   - cppdepend 使用.net开发;`exeinfo`检测主程序和部分dll使用`Dotfuscator`进行了混淆
   - `Dotfuscator`混淆会影响逆向分析源码,但不影响后面的操作.只使用`dnSpy`,简单的绕过试用时长限制
   - 具体步骤:
     * 打开`dnSpy`,再`File-Open` 打开cppdepend主程序`VisualCppDepend.exe`,然后,再次`File-Open`,选择lib库里面所有的dll
     * 点击`导航栏-搜索`,输入:`INowProvider`,然后,点击第三个搜索结果`NDepend.Base.INowProvider.get_Now`;在```return DateTime.Now``` 断点.***不同情况可能略有差异,重点是在返回当前时间的地方断点***
     * 启动调试,停在断点处,继续往前走一小段,直到出现```text = string.Format("Evaluation expired on {0}", date.ToString());```或者类似的代码处,`2024.2.0.17`版本一个F10就到了
     * `代码窗口-右键-编辑IL指令` ***不要选编辑类/方法之类的(因为没有脱壳/反编译,代码是过不了编译的)***;弹出IL编辑窗口,在 ```"Evaluation expired on {0}"```上方2行为`ldc.r8 0`;此处含义推测为,加载一个常数到寄存器r8,然后若小于该常数则提示试用到期什么时候过期...
     * Patch:延迟试用到期时间 `0 -> -n`....

   - 使用体验
     * 对VS支持甚好,生成的图也很漂亮
     * 使用CQLinq进行查询,功能强大
     * 缺点,是静态分析工具,似乎不能在qt的connect处自动跳转到槽函数...


