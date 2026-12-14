# 显示器测试设备 3D 模型

[**在线预览**](https://zyao-zyao.github.io/display-test-equipment-3d/) · [**下载全套文件**（ZIP，约 25 MB）](https://github.com/ZYAO-zyao/display-test-equipment-3d/archive/refs/heads/main.zip) · [离线预览文件](index.html)

这套模型收录了 7 台显示器测试设备，包含 13 个 GLB 文件和 3 个 Blender 工程，适合制作评测视频和测试台示意图。

由 6.3 Astra 完成。

点击下图进入三维预览。全套视图可以对比设备大小，选中单台设备后可以旋转、放大，查看镜头和接口。

[![七台设备的模型导览。后排从左到右为 ProMetric、CAS 140CT 和 PS2030，右侧为 LumiTOP 150，前排从左到右为 CA-P427、Asteria 和 Hyperion。](docs/overview.webp)](https://zyao-zyao.github.io/display-test-equipment-3d/)

## 设备清单

点击版本名可以单独下载 GLB，点击厂商资料可以查看对应的产品页或说明书。

| 设备 | 用途 | GLB 下载 | 厂商资料 |
| --- | --- | --- | --- |
| **ProMetric**<br>Radiant | 成像色度计，测量整屏的亮度和色度分布 | [28 mm 镜头版][radiant] | [I 系列](https://www.radiantvisionsystems.com/products/imaging-colorimeters-photometers/prometric-i-imaging-colorimeters) |
| **CAS 140CT**<br>Instrument Systems | 阵列式光谱辐射计，测量屏幕发出的光谱 | [单机][cas] | [产品页](https://sensing.konicaminolta.us/us/products/cas-140ct/) |
| **3nh PS2030**<br>三恩时 | 分光色差仪，比较外壳等材料的表面色差 | [平台口][flat] · [尖嘴口][tip]<br>[带底座][mounted] · [独立底座][dock] | [产品页](https://www.3nh.com/Product/705.html) |
| **LumiTOP 150**<br>Instrument Systems | 成像色度计，配合光谱仪检查亮度和色度均匀性 | [单机][lumi] | [LumiTop 系列](https://www.instrumentsystems.com/cn/systems/lumitop-display-production-testing/) |
| **CA-P427**（27 mm）<br>柯尼卡美能达 | CA-410 系列探头，测量局部亮度和色度 | [带遮光罩][probe]<br>[无遮光罩][bare] | [探头手册](https://www.konicaminolta.com/instruments/download/instruction_manual/display/pdf/ca-500_410_instruction_probe-soft_chi.pdf#page=13) |
| **Asteria**<br>Admesy | 高速亮度计，记录亮度变化，分析屏幕闪烁 | [10 mm 镜头版][asteria] | [产品页](https://www.admesy.com/products/asteria-luminance-meter-10mm/) |
| **Hyperion**<br>Admesy | 色度计，适合测量暗画面的亮度和色度 | [10 mm 镜头版][hyperion] | [产品页](https://www.admesy.com/zh/products/hyperion-10/) |

**组合模型**　CAS 140CT 与 LumiTOP 150 提供 [并排][side] 和 [上下叠放][stack] 两种摆法，均包含连接光纤。选择「CAS + LumiTOP」，再点「光纤特写」，可以看清两端的连接位置。

## 预览与编辑

- **离线查看**　在 [index.html](index.html) 文件页点击右上角的下载按钮。全部模型都在这个文件里，用浏览器打开即可。
- **导出模型**　在预览里选好测量口、遮光罩或底座，点击「保存 GLB」。导出的文件与 [GLB 目录](GLB/) 中对应的版本一致，单位为米，Y 轴向上。
- **编辑场景**　下载 [全套设备][all-blend]、[PS2030 与底座][ps-blend] 或 [CAS 与 LumiTOP 叠放组合][stack-blend]。三个工程都带相机和灯光，使用 Blender 5.3.1 制作，界面按毫米显示。

在 Blender 里调整 CAS 与 LumiTOP 的摆位时，移动各自的顶层空物体，光纤两端会跟随设备移动。GLB 中的光纤是静态网格。

## 模型来源与精度

本仓库的 3D 模型均用 Blender 自行制作。建模时参考了厂商公开的产品图、尺寸参数和探头说明书。

- **ProMetric** 的机身比例参考 Radiant Vision Systems 的 ProMetric I 系列，具体子型号未确认。
- **CAS 140CT** 的机箱比例参考 [CAS 140CT-HR 规格表第 2 页](https://sensing.konicaminolta.us/wp-content/uploads/cas_140ct-hr_e-5c82qs2y77.pdf#page=2)。
- **LumiTOP 150** 沿用项目中的型号标注。表中链接为 LumiTop 系列资料，未核实该型号的独立规格表。

部分尺寸、孔位和配件外形为估算值。模型适合展示与渲染，不适用于加工、装配校验或光学仿真。

## 使用协议

模型、Blender 工程、渲染图和文档采用 **CC BY 4.0**。可以免费使用、修改和再发布，也可以用于商业项目。对外分享时，请注明项目来源、附上许可链接，并说明是否修改。视频可以把署名放在简介或片尾。

预览网页的自有代码采用 **MIT**，复制或分发时请保留版权和许可声明。设备名称和商标的权利归各自权利人。 [查看完整许可说明](LICENSE.md)

[radiant]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/Radiant-ProMetric.glb
[cas]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/CAS-140CT.glb
[flat]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/3nh-PS2030.glb
[tip]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/3nh-PS2030_%E5%B0%96%E5%98%B4.glb
[mounted]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/3nh-PS2030_%E5%B8%A6%E5%BA%95%E5%BA%A7.glb
[dock]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/3nh-PS2030_%E5%85%85%E7%94%B5%E5%BA%95%E5%BA%A7.glb
[lumi]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/LumiTOP-150.glb
[probe]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/CA-P427.glb
[bare]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/CA-P427_no-hood.glb
[asteria]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/Asteria-10mm.glb
[hyperion]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/Hyperion-10mm.glb
[side]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/CAS-140CT_LumiTOP-150.glb
[stack]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/GLB/CAS-140CT_LumiTOP-150_%E5%8F%A0%E6%94%BE.glb
[all-blend]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/Blender/%E4%BB%AA%E5%99%A8%E6%A8%A1%E5%9E%8B.blend
[ps-blend]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/Blender/3nh-PS2030.blend
[stack-blend]: https://raw.githubusercontent.com/ZYAO-zyao/display-test-equipment-3d/main/Blender/%E5%AE%9E%E6%8B%8D%E6%91%86%E4%BD%8D.blend
