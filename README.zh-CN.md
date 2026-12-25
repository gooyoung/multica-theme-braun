# Braun 1.4.0

一款受博朗收音机和计算器启发的 Multica 主题。暖灰面板、细分隔线和小面积状态色，让任务多起来时也容易扫读。

[English](README.md) · [下载已发布的主题包](https://github.com/gooyoung/multica-theme-braun/releases/latest/download/theme.zip)

| 浅色 · 暖灰与瓷白 | 深色 · 石墨灰与炭黑 |
| --- | --- |
| ![Braun 浅色主题](.github/previews/light.webp) | ![Braun 深色主题](.github/previews/dark.webp) |

## 设计理念

机壳、控制面板和工作区靠明度分层。浅色用暖灰衬瓷白，深色用石墨灰衬米白字。经典主导航的当前按键反转明暗，侧栏选中项用浅橄榄或深橄榄。当前视图的小圆点画在内边距里，给长名称和未读数留出空间。

看板保留 Multica 的状态名和图标，用一条细线标记进行中、待评审、已完成和阻塞的卡片。成员用圆形头像，Agent 用方形描边头像。任务编号和计数采用等宽数字，便于逐行比较。

| 浅色看板 | 深色看板 |
| --- | --- |
| ![浅色看板](.github/previews/board-light.webp) | ![深色看板](.github/previews/board-dark.webp) |

收件箱和运行面板沿用 Multica 的状态含义。需要人处理的事项用琥珀色，运行失败用红色，运行中和排队中用灰蓝色，空闲用中性灰。分段按钮采用浅倒角，呼应博朗 ET 66 计算器的键帽。

| 浅色控件 | 深色控件 |
| --- | --- |
| ![浅色状态徽标与命令面板](.github/previews/controls-light.webp) | ![深色状态徽标与命令面板](.github/previews/controls-dark.webp) |

任务列表使用 Multica 仓库的静态预览模板。中文看板和控件是依据组件样式制作的静态示例，内容为演示数据。

## 配色

砖红标记主操作，橄榄色标记当前视图和选中的任务行。控件点缀色用于当前标签页、导航指示点和开启的开关。

| 用途 | 浅色 | 深色 | 应用位置 |
| --- | --- | --- | --- |
| 机壳 | 暖灰 `#D8D8D1` | 石墨灰 `#282927` | 外框与主导航栏 |
| 控制面板 | 暖灰 `#E8E9E3` | 炭灰 `#292A28` | 二级导航和页头 |
| 工作区 | 暖瓷白 `#F6F6F2` | 炭黑 `#1C1D1C` | 主内容画布 |
| 看板列 | 暖灰 `#E8E9E3` | 深灰 `#222321` | 任务卡片下方的底色 |
| 主操作 | 砖红 `#AE3924` | 砖红 `#B13D27` | 创建、提交等主按钮 |
| 导航选中 | 浅橄榄 `#D8DECD` | 深橄榄 `#404B39` | 侧栏中的当前视图 |
| 氧化红点缀 | `#C43E2C` | `#FF8D76` | 默认控件点缀色 |
| 橄榄绿点缀 | `#5E7143` | `#AEC596` | 可选控件点缀色 |
| 进行中 | 橙 `#A24A28` | 橙 `#EFA876` | 状态图标、卡片细线 |
| 待评审 | 琥珀色 `#75500B` | 琥珀色 `#E4BD68` | 状态图标、卡片细线 |
| 已完成 | 绿 `#426539` | 绿 `#A9C197` | 状态图标、卡片细线 |
| 阻塞 | 红 `#A52722` | 红 `#EE9689` | 状态图标、卡片细线 |

在 **设置 → 外观 → 主题选项 → 控件点缀色** 中选择氧化红或橄榄绿。关闭 **键帽倒角** 可以让按钮和快捷键变平。**机壳细节** 控制外框细纹、导航指示点和三槽格栅。格栅仅在窗口宽度至少 901 px、高度至少 640 px 时显示。

## 安装

在 Multica 中打开 **设置 → 外观 → 制作自己的主题 → 导入主题**，选择 `theme.zip`。如需使用当前源码版本，请按下方命令打包。[下载已发布的主题包](https://github.com/gooyoung/multica-theme-braun/releases/latest/download/theme.zip)

导入的主题和选项按浏览器配置保存，换浏览器时重新导入即可。主题 ID 为 `braun`，包内包含主题 CSS 和纹理图片。

### 主题管理中的预览

通过 ZIP 导入时会显示当前模式的示意图。主题商店提供浅色和深色截图，可以从 **设置 → 外观 → 管理** 找到 Braun。安装商店版前，先移除相同 ID 的本地导入版本。[Multica 主题商店规范](https://github.com/multica-ai/multica-themes/blob/main/CONTRIBUTING.md)

## 源码

在仓库根目录运行以下命令，生成可导入的 ZIP。

```sh
zip -X theme.zip manifest.json theme.css images/*.png
```

检出 Multica 源码后，运行 `pnpm theme:check /path/to/theme.zip` 验证主题包。[主题编写指南](https://github.com/multica-ai/multica/blob/main/docs/theming.md)
