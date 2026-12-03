# ScrollEngine 开发说明

| 目录 | 用途 |
| --- | --- |
| `Runtime/` | 运行时实现，编入 `ScrollEngine`。 |
| `Editor/` | Unity 编辑器工具，编入 `ScrollEngine.Editor`。 |
| `Tests/Editor/` | Edit Mode 测试。 |
| `Tests/Runtime/` | Play Mode 测试。 |

通过本地路径安装时，如需运行包内测试，请在宿主项目中安装 Unity Test Framework，并将 `com.moozensoft.scrollengine` 加入项目 `Packages/manifest.json` 的 `testables` 数组。
