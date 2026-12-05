# ScrollEngine 开发规范

- 保持 Unity 包可独立安装。横版游戏可复用的功能放在包内。
- 新增 C# 类型时，按所属程序集的 `.asmdef` 中的 `rootNamespace` 选择命名空间。
- 新增运行时代码、编辑器工具或测试，以及在宿主项目运行包内测试前，先查阅[开发说明](Documentation~/development.md)中的目录分工和测试配置。
