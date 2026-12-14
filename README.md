# ok_coco_battle

把 coco-ww 的战斗引擎与打本体系以**插件**形式接入 OKWW-GB：深塔 / 矩阵 / 海墟自动打本走 coco 战斗引擎，其余任务与宿主文件零改动。

**准则：不动原版 ok-ww 任何文件。** 引擎以运行时命名空间开关的方式加载，删除插件目录即完全还原 ok 原版。

## 下载

插件安装包、数据包与安装说明都在 [Releases](https://github.com/xiancil/ok_coco_battle/releases) 页面：

| 文件 | 用途 |
|---|---|
| `ok_coco_battle_1.1.0.zip` | 插件本体，解压后放进 `working\ok_import\` |
| `coco_data_1.0.0.zip` | 队伍数据与角色头像，解压后放进 `working\` |
| `coco_data_README.txt` | 安装步骤（原「数据包说明.txt」） |

本仓库主分支放的是插件**源码**，两种形态内容一致：

- [`ok_coco_battle/`](ok_coco_battle) —— 可直接在线浏览的源码目录（117 个文件）；
- `ok_coco_battle_1.1.0_source.zip` —— 同一份源码的打包件，方便一次下载。

## 结构

仓库根目录的 [`ok_coco_battle/`](ok_coco_battle) 就是插件目录，安装时整个文件夹放进 `working\ok_import\`：

```
ok_coco_battle/
├── manifest.json          # 插件清单（3 个打本任务 + 4 个页签）
├── coco_finder.py         # 运行时开关（MetaPathFinder 命名空间隔离）
├── settings.json          # 开关状态（coco_enabled，首次运行生成，默认 false）
├── src_mirror/src/        # coco 战斗引擎镜像（106 文件）
├── HomeTab.py             # 首页
├── DashboardTab.py        # 详细面板
├── EndgameTab.py          # 自动打本（深塔/矩阵/海墟）
├── AxisRecorderTab.py     # 跑轴复盘入口
└── README.md
```

## 开关

插件目录 `settings.json` 的 `"coco_enabled"` 字段：

| 值 | 行为 |
|---|---|
| `false`（默认） | 平时模式：ok 原版战斗引擎，宿主零改动 |
| `true` | 打本模式：运行时加载 coco 引擎，打本任务走 coco |

改完保存后重启软件生效。

## 队伍数据

队伍代码与角色头像属于数据（非代码），安装时放入 `working\configs\custom_teams*` 与 `working\assets\char_heads\`（用户数据区，软件内更新不会删除）。

## 许可证

本项目按 **AGPL-3.0**（GNU Affero General Public License v3.0）发布，许可证全文见 [LICENSE](LICENSE)。

它是 [coco-ww](https://github.com/wk321425/coco-ww) 的插件化封装，coco-ww 派生自 [ok-oldking/ok-wuthering-waves](https://github.com/ok-oldking/ok-wuthering-waves)，两者均为 AGPL-3.0。按 AGPL-3.0 要求，本项目完整源码随主分支与 [Releases](https://github.com/xiancil/ok_coco_battle/releases) 一并提供。

## 致谢

- [wk321425/coco-ww](https://github.com/wk321425/coco-ww)——战斗引擎、深塔 / 矩阵 / 海墟打本逻辑与队伍数据均来自该项目，本仓库负责把它以插件形式接入 OKWW-GB。
- [ok-oldking/ok-wuthering-waves](https://github.com/ok-oldking/ok-wuthering-waves)——宿主程序，以及插件挂载与任务注册机制的基础。
- [ok-script](https://github.com/ok-oldking/ok-script)（[ok-script.com](https://ok-script.com/)）——底层框架，遵循 Apache-2.0 + Commons Clause 及附加条款。
- [wk321425/coco-ww-char-code](https://github.com/wk321425/coco-ww-char-code)——队伍代码工坊。
- [wk321425/okww-axis](https://github.com/wk321425/okww-axis)——做轴手册。
- 经上游一并致谢：[lazydog28/mc_auto_boss](https://github.com/lazydog28/mc_auto_boss)、[ok-oldking/OnnxOCR](https://github.com/ok-oldking/OnnxOCR)、[zhiyiYo/PyQt-Fluent-Widgets](https://github.com/zhiyiYo/PyQt-Fluent-Widgets)、[Toufool/AutoSplit](https://github.com/Toufool/AutoSplit)。
- 角色头像、识图模板等游戏素材版权归库洛游戏所有；队伍代码署名见各队伍目录下的 `team.json`。

> 本插件不修改游戏文件，仅模拟键鼠操作，仅供个人学习与交流使用。
