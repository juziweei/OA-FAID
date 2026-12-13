# OA-FAID: Orthogonal Anonymization & Zero-Texture 3D Expression Retargeting for Intelligent Cockpits

**同济大学 ·《人工智能与模式识别》课程联合项目 · 第 14 组**

- **在线交互项目主页 (Project Showcase & Live 3-Module Sandbox)**: [https://juziweei.github.io/OA-FAID/](https://juziweei.github.io/OA-FAID/)

## 核心指标 (Strict Zero-Leakage & Single-Pass Protocol)
- **模块一官方冻结模型匿名认回率**: **0.0%** (`0 / 209`, 原图 Top-1 识别率 `100.0%`, 全量 2,626 测试集有效单脸准确率 `98.84%`)
- **五点对齐表情一致率**: **96.2%** (`κ = 0.924`), 模块三单模型冻结 `VGG-LF` 一致率 **84.8%**
- **跨三套独立留出集七类表情一致率**: **90.8% – 93.3%** (`Pins Fixed 105` / `Pins Fresh 105` / `CelebA-HQ 120`)

## 小组成员
- **模块一（人脸身份识别）**：王嘉逸、何思远
- **模块二（解耦人脸匿名化 · OA-FAID v4）**：王政鈞、程海峰
- **模块三（七类人脸表情识别）**：汪昱恒、郭欣怡
