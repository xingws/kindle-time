# kindle-time

用你的 Kindle 当一台时钟。

[English](README.en.md)

![image](https://user-images.githubusercontent.com/11046969/212535636-9501936f-584c-4ce9-9a9a-ea7d0ac4e1c4.png)

访问 [https://xingws.github.io/kindle-time/](https://xingws.github.io/kindle-time/)。

本项目 fork 自 [lecepin/kindle-time](https://github.com/lecepin/kindle-time)，原版演示见 [https://lecepin.github.io/kindle-time/](https://lecepin.github.io/kindle-time/)。

### URL 参数

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `fs` | 时钟字号（rem）。日期行为 `fs / 2.5`，农历行为 `fs / 4`。 | `7` |
| `r` | 屏幕旋转角度，例如 `90` 表示旋转 90 度显示。 | `0` |
| `l` | 星期语言：`zh` 显示 `星期X`，`en` 显示 `SUN` 至 `SAT`。 | `zh` |
| `s` | 显示秒（`1` 或 `true`），以较小字号跟在分钟后面。 | `0` |

多个参数用 `&` 连接，顺序无关，例如：`https://xingws.github.io/kindle-time/?fs=10&r=90&s=1`。

默认值集中在 `index.js` 顶部的 `DEFAULTS` 对象里，想改默认显示效果只需要改这一处。

例如 `https://xingws.github.io/kindle-time/?fs=10&r=90`：

![image](https://user-images.githubusercontent.com/11046969/212535887-d9fa8ec4-6795-455f-ae18-5f104dadf47c.png)

秒默认关闭，因为开启后墨水屏需要每秒刷新一次，画面会闪且更耗电。需要时再加上 `?s=1`，例如 `https://xingws.github.io/kindle-time/?s=1`。

### 屏幕常亮

不要关闭屏幕休眠设置。

在系统搜索框输入 `~ds`。

### 部署

本项目是纯静态页面，直接由 `main` 分支发布：

1. 打开 `Settings` → `Pages`。
2. `Source` 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`。

之后每次 push 到 `main` 都会自动重新发布到 [https://xingws.github.io/kindle-time/](https://xingws.github.io/kindle-time/)。
