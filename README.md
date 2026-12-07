# 圣诞树 · Christmas Tree

一个单文件 HTML 圣诞树动画：代码编辑器背景 + Canvas 绘制的圣诞树、烟花与星光，最后点亮树顶，出现 Merry Christmas / 圣诞快乐。

打开即看，无需构建、无外部依赖。

## 在线看

GitHub Pages 发布后访问：

- https://buriar.github.io/christmas-tree/ （香槟金版，首页）
- https://buriar.github.io/christmas-tree/pink.html （粉色版）
- https://buriar.github.io/christmas-tree/blue.html （蓝色版）

## 版本

| 文件 | 版本 | 说明 |
| --- | --- | --- |
| `index.html` | 香槟金 · 光束接力 | 最完整的一版：挂件（彩球、铃铛、礼物、蝴蝶结、雪花）、树干、开场余烬、光束接力 |
| `pink.html` | 粉色版 | 粉色配色，952 行 |
| `blue.html` | 蓝色版 | 蓝色配色，952 行 |

## 动画

- 约 12 秒时间线：4 束光绕行上升，沿途点亮 8 层树枝
- 烟花分两波绽放，火花带拖尾滑落
- 树顶闪光后出现 Merry Christmas / 圣诞快乐
- 背景编辑器的代码行、终端日志会跟着动画时间走

## 操作

- 右下角按钮：暂停 / 继续、重新播放、全屏
- 支持 `prefers-reduced-motion`：开启减弱动效时默认暂停在结尾画面
- 移动端会自动降低粒子数量

## 本地打开

直接用浏览器打开 `index.html` 即可。
