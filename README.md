# IvoryMaid Wedding · 4K

一幅以海上暮光为背景的动态壁纸。风从海面吹过，长发和飘带上下起伏，耳侧的流苏轻轻摇摆。

**Wallpaper Engine** · 3840 × 2160 · 16∶9 · v1.0

[![IvoryMaid Wedding 静态预览，点击查看 4K 原图](wallpaper-engine/IvoryMaid_Wedding/preview.jpg)](preview/IvoryMaid-Wedding-4K.png)

基于 [Zero エミリア  爱蜜莉雅](https://steamcommunity.com/sharedfiles/filedetails/?id=3444943347) 改作，使用了 ChatGPT 辅助绘制和局部修图（自己画自己(≧▽≦)）。原壁纸的背景和部分效果资源也用于本工程。详见 [素材来源与授权范围](CREDITS.md)。

## 使用壁纸

1. 安装 Wallpaper Engine，下载并解压仓库。只想用静态壁纸时，直接取 [4K PNG](preview/IvoryMaid-Wedding-4K.png) 即可。
2. 在 Steam 中浏览 Wallpaper Engine 本地文件，进入 `projects/myprojects/`。复制整个 [IvoryMaid_Wedding](wallpaper-engine/IvoryMaid_Wedding/) 文件夹到这里。已有同名工程时先备份。
3. 在 Wallpaper Engine 编辑器中打开该目录下的 `project.json`，预览场景。若列表未刷新，请重新启动 Wallpaper Engine。

| 属性 | 可单独开关的效果 |
| --- | --- |
| 人物 | 龙翼摆动、龙尾摆动、流苏轻摆 |
| 天空 | 流星、粒子、鸟、光束 |
| 环境 | 水波纹、背景晃动 |

## 编辑与核对

[分层 PSD](source/IvoryMaid_Wedding_4K.psd) 从底到顶依次为海天背景、上飘带、人物、下飘带、龙尾、龙翼和眼睛。对应的全画布 PNG 和引擎纹理在 [materials](wallpaper-engine/IvoryMaid_Wedding/materials/) 中。修改后请保留画布尺寸与对齐位置，在编辑器中更新对应纹理。仅保存 PSD 不会自动更新动态工程。

[scene.json](wallpaper-engine/IvoryMaid_Wedding/scene.json) 保存图层顺序、动态效果和属性绑定。静态预览不包含实时粒子和运动。

## 许可

[MIT](LICENSE) 适用于本仓库自行编写的工具代码。原创文档和有权单独授权的新增美术部分采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。第三方素材另计，完整 PSD、预览和动态工程含有第三方内容。转载或分发前请查阅 [CREDITS.md](CREDITS.md)。
