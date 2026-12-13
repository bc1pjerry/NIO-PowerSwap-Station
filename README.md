# 蔚来换电站

![银色蔚来 ES6 停在带光伏屋顶的换电站内，车头朝向入口](./preview.webp)

用 Blender 5.3.1 打开 [NIO_PowerSwapStation.blend](./NIO_PowerSwapStation.blend)。场景采用米制，内嵌贴图。

| 顶层集合 | 模型内容 | 整体移动时选择 |
| --- | --- | --- |
| `01  换电站` | 站房、光伏屋顶、工作台、地沟、换电小车、电池仓和升降机构 | `换电站 · 总成` |
| `02  蔚来 ES6` | 车身、玻璃、灯组、内饰、轮组和随车电池 | `ES6 · 总成` |

在其他工程中使用时，选「文件 → 追加（Append）」，进入本文件的 `Collection`，选择任一顶层集合。隐藏 `01.02  左仓外面板与标识` 可查看电池仓。

切到「材质预览」可查看车漆、玻璃和金属表面，文件保留可编辑的着色器、UV 和法线。

## 素材与许可

这是非官方示意模型。换电机构、锁点、仓位和光伏排布未经设备图纸校核。

- ES6 原始网格及部分贴图来自[蔚来 ES6 选配器](https://www.nio.cn/configurator/ES6?source=chexingyejikepeizhi)。
- 金属板贴图来自 Poly Haven 的 [Metal Plate 02](https://polyhaven.com/a/metal_plate_02)，采用 [CC0](https://polyhaven.com/license)。

本项目的原创模型、材质和文档采用 [MIT 许可证](./LICENSE)。第三方模型、贴图和品牌标识不在此授权范围内，使用和再分发时请遵循各自的许可条款。
