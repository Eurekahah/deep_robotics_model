# AS2W_PiperX_HeadMount_D435

AS2-W X + Piper X HeadMount，带前置低位 RealSense D435 支架。该目录是从
`AS2W_PiperX_HeadMount` 复制后生成的新资产，原 HeadMount 和原始 AS2W_PiperX
资产均未覆盖。

## 文件

| 路径 | 内容 |
|---|---|
| `urdf/AS2W_PiperX_HeadMount_D435.urdf` | 31 links / 30 joints 的整机 URDF；24 个主动关节 |
| `urdf/meshes/d435_head_adapter.STL` | 新增 6061-T6 台阶转接板，146.75 g |
| `urdf/meshes/d435_bracket.STL` | 由 `前置D435低位版/AS2_H85_D435_背板.step` 转出的支架网格，21.93 g |
| `urdf/meshes/d435_camera.STL` | D435 简化包络，25 x 90 x 25 mm，72 g |
| `d435_mass_properties.json` | 支架/转接板/相机的质量、CoM、惯量和安装坐标 |
| `usd/` | Isaac Sim 转换后的 USD 缓存，可删除后重新生成 |

## 安装坐标（base_link 系，m）

| 项目 | 坐标 |
|---|---|
| `base_to_arm`（Piper X 基座） | `(0.2150, 0, 0.1475)` |
| 支架基准（四颗 M3 叉脚孔中心面） | `(0.2540, 0, 0.1450)` |
| 台阶转接板原点 | `(0.2050, 0, 0.1370)` |
| D435 后表面中心（相机 link 原点） | `(0.2765, 0, 0.1640)` |

支架基准 - 臂基座 = **39.0 mm**，与 CAD 的 `AS2_H85_D435_背板.step` 关系一致。
相机镜头朝机器人 `+X` 方向。

## 物理属性

| link | 质量 | 摩擦（静/动） | 说明 |
|---|---:|---:|---|
| `d435_head_adapter_link` | 0.1467504 kg | 0.60 / 0.45 | 6061-T6，台阶安装板 |
| `d435_bracket_link` | 0.0219333 kg | 0.60 / 0.45 | 6061-T6，2.5 mm 折弯背板 |
| `d435_camera_link` | 0.072 kg | 0.50 / 0.40 | 聚碳酸酯外壳等效包络 |

摩擦在 Isaac 任务里由启动事件显式写入；URDF 同时保留 `<gazebo>` 的
`mu1/mu2/kp/kd` 标签。新增三件均不参与 HeadMount 的质量/惯量/摩擦随机化。

## 验证状态

* Isaac Sim 加载成功：31 bodies、24 active joints、action 16。
* 基座系坐标实测：臂基座 `(0.2150, 0, 0.1475)`，支架基准 `(0.2540, 0, 0.1450)`。
* 转接板对机头的最小净空约 4.6 mm；未检出与机身、臂座、支架或相机的体积穿插。
* HeadMount `model_19999.pt` 直接加载成功；600 步播放 0 次终止，最大倾角 21.29 deg。

完整说明、图片和测试命令见
[`docs/as2w_piperx_headmount_d435_zh.md`](../../docs/as2w_piperx_headmount_d435_zh.md)。

## 重建

```powershell
C:\Users\autolab\miniconda3\python.exe scripts\tools\build_as2w_piperx_headmount_d435.py --force
```

构建脚本只读取原 HeadMount URDF/网格和 D435 STEP，不会修改原资产。
