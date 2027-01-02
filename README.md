# F_Replace（FGO Replace）

## 目录

- [快速开始](#快速开始)
  - [App 内配置与管理](#app-内配置与管理)
  - [汉化文件更新（日服）](#汉化文件更新日服)
  - [国服使用说明](#国服使用说明)
- [配置文件说明 (`frep.config`)](#配置文件说明-frepconfig)
- [Mod 目录结构](#mod-目录结构)
- [资源替换指南](#资源替换指南)
  - [资源格式与优先级](#资源格式与优先级)
  - [各类型替换细节说明](#各类型替换细节说明)
- [特色功能指南](#特色功能指南)
  - [Live2D 动态立绘与个人空间同步](#live2d-动态立绘与个人空间同步)
  - [游戏大厅与个人房间自定义背景](#游戏大厅与个人房间自定义背景)
  - [3D 全息闪卡与自定义裁剪上传](#3d-全息闪卡与自定义裁剪上传)
  - [无缝转场与全链路性能优化](#无缝转场与全链路性能优化)
  - [自定义加载图像与交互编辑](#自定义加载图像与交互编辑)
  - [超分图集按需自动下载](#超分图集按需自动下载)
- [工具与扩展接口](#工具与扩展接口)
  - [FGO Live2D 动态立绘制作工具](#fgo-live2d-动态立绘制作工具)
  - [剧情文本语音接口 (ScriptVoice)](#剧情文本语音接口-scriptvoice)
- [常见问题 (FAQ)](#常见问题-faq)
- [相关链接](#相关链接)

---

## 快速开始

### App 内配置与管理

安装模块并在 LSPosed / LSPatch 中作用于对应区服的 FGO 后，打开模块 App 即可完成日常配置（支持 Root，无 Root 时自动使用 Shizuku）：

- **更新页（日服）**：一键检查并增量拉取汉化仓库，点击编辑按钮可勾选同步忽略列表（对应 `Mod/.gitignore`）。
- **自定义背景页**：为 **游戏大厅** 与 **个人房间** 分别配置自定义图片或 Live2D 背景包（`.zip`），内置横屏预览、裁剪与即时热重载。
- **配置页**：
  - 标注 **「即时」** 的开关支持游戏运行中热切换生效，无需重启游戏。
  - 标注 **「需重启」** 的开关修改后需重启游戏生效。

> [!IMPORTANT]
> **无 Root（LSPatch）用户**：
> - **推荐使用 Shizuku**：启动并授权 **Shizuku** 后，即可直接通过 App 修改配置、上传自定义背景、编辑国服替换文本以及更新日服汉化仓库。
> - **未使用 Shizuku**：请手动编辑对应区服目录下的 `Mod/configs/frep.config`（「即时」项保存后同样自动热生效）；日服推荐设置 `AutoMappingDownload=1` 由游戏启动时自动更新。

### 汉化文件更新（日服）

#### 方法一：游戏启动自动更新（推荐）
直接打开游戏即可自动检查并更新 mapping 汉化仓库。

- **开启方法**：在 App 配置页开启「游戏内自动更新汉化仓库」，或在 `Mod/configs/frep.config` 中设置 `AutoMappingDownload=1`（默认 `0` 关闭）。
- **忽略文件配置**：如需忽略某些文件或文件夹，可在 App 更新页勾选，或手动创建 `Mod/.gitignore`（语法与 Git `.gitignore` 完全一致）。
- **首次启用说明**：首次启用会下载覆盖一次全量包，如有自定义保留文件请在启动游戏前提前配置好 `.gitignore`。

#### 方法二：App 内自动更新
启动 App 进入主界面，模块会自动连接 GitHub 下载并增量更新汉化文件，可在同步过滤编辑页勾选需忽略更新的文件或文件夹。

#### 方法三：手动更新
1. 下载 [Jekyell/mappings](https://github.com/Jekyell/mappings) 仓库（日服汉化文件）的完整内容。
2. 解压并放入对应路径：
   `/sdcard/Android/data/com.aniplex.fategrandorder/files/Mod/`
3. 将 `Mod` 目录及其所有子文件的权限设置为 `777`。

### 国服使用说明

国服版本（`FRep_CN`）无需下载日服 mapping 汉化仓库。如需反和谐或自定义文本替换，开启 `TextReplace`、`MasterDataReplace`、`LocalizationReplace` 与 `ScriptReplace` 即可；其余图像替换、Live2D 动态立绘与个人空间同步、游戏大厅/个人房间自定义背景、3D 全息闪卡与自定义裁剪上传、从者/礼装/助战筛选增强、宝具护眼黑屏、无缝转场、动画跳过、帧率解锁、底层全链路性能优化与超分自动下载等功能与日服保持一致。

- **替换词配置**：可在 App 内直接编辑（本地不存在时会自动释放内置默认词库至 `Mod/anti_harmony.json`），也可手动下载 [替换词文件](https://t.me/fgomod/924) 放入 `Mod/anti_harmony.json`（兼容旧路径 `Mod/F_Replace/anti_harmony.json`，优先读取前者）。
- **卡框名字反和谐**：保持 `ImageReplace=1`，下载 [国服反和谐卡框名字.zip](https://t.me/fgomod/996) 并解压放入 `Mod/Figure/CharaGraph/` 即可。
- **区服差异**：
  - `FontReplace`（字体替换）、`UIReplace`（UI 图集单精灵替换）、`AutoMappingDownload` 与 `AutoCommandCardNpCardTextDownload` 为日服专属功能，国服无需配置。
  - 国服默认关闭 `TextReplace`、`LocalizationReplace`、`ScriptReplace`、`MasterDataReplace` 与 `LoadingOverlay`（日服默认开启），按需在 App 配置页启用即可。

<details>
<summary>💡 自定义替换词文件 anti_harmony.json 结构说明</summary>

```json
{
  "global": {
    "全局通用替换词": "替换词",
    "regex:正则匹配原文": "正则替换结果",
    "需要反向排除的词": {
      "value": "替换词",
      "exclude": ["script", "textreplace"]
    }
  },
  "localization": {
    "兽": "Beast"
  },
  "masterdata": {
    "MasterData替换词": "替换词"
  },
  "script": {
    "剧情替换词": "替换词"
  },
  "textreplace": {
    "界面原文": "界面替换文本"
  }
}
```
*提示：`textreplace` 覆盖面最广，会捕获当前界面上的所有文本；若不确定所属分类，直接写入 `global` 块即可。键名加 `regex:` 前缀可启用正则匹配；`global` 中的规则支持通过 `exclude` 排除指定模块（`masterdata` / `textreplace` / `script` / `localization`）。*
</details>

---

## 配置文件说明 (`frep.config`)

首次启动游戏或打开 App 配置页时，会在 `Mod/configs/` 目录下自动生成 `frep.config` 配置文件（`1` 为开启，`0` 为关闭）。Root（LSPosed）与无 Root（LSPatch + Shizuku）用户均推荐直接在 App 配置页可视化修改；未使用 Shizuku 时也可手动编辑此文件（以下默认值为日服标准，国服差异见上节说明）：

```ini
# ==================== 1. 文本与资源替换 ====================
TextReplace=1                         # 通用文本替换 [需重启]
LocalizationReplace=1                 # Localization 文本替换 (Mod/LocalizationJpn.txt) [需重启]
ScriptReplace=1                       # 剧情文本替换 [需重启]
ScriptVoice=1                         # 剧情文本语音播放 [即时]
MasterDataReplace=1                   # MasterData 数据替换 [需重启]
FontReplace=1                         # 自定义字体替换 (仅日服) [需重启]
UIReplace=1                           # UI 界面单精灵替换 (仅日服) [需重启]

# ==================== 2. 图像与立绘替换 ====================
ImageReplace=1                        # 从者卡面/立绘/贴图图像替换总开关 [需重启]
FaceReplace=1                         # 从者头像替换 [需重启]
MasterImageReplace=1                  # 御主头像与立绘替换 [需重启]

# ==================== 3. 动画跳过与性能 ====================
FadeOptimize=1                        # 转场优化（无缝定格转场、跳过启动页/Logo、消除公告禁触硬直）[即时]
NpWhiteFadeToBlack=1                  # 宝具前后白屏转黑屏护眼过渡 [即时]
AssetLoadOptimize=1                   # 资源并发加载优化 [即时]
RuntimePerfOptimize=1                 # 底层运行性能优化（冷启动、列表滑动、编队/进战/回大厅全链路加速）[即时]
SkipServantCombine=0                  # 跳过从者强化动画 [即时]
SkipLimitUpCombine=0                  # 跳过灵基再临动画 [即时]
SkipSkillCombine=0                    # 跳过技能强化动画（含追加技能解锁与强化） [即时]
SkipTdCombine=0                       # 跳过宝具强化动画 [即时]
SkipSvtEqCombine=0                    # 跳过概念礼装强化动画 [即时]
SkipLvExceedCombine=0                 # 跳过圣杯转临动画 [即时]
SkipFriendshipExceedCombine=0         # 跳过牵绊上限提升动画 [即时]
SkipCostumeCombine=0                  # 跳过灵衣开放动画 [即时]
SkipItemGetEffect=0                   # 跳过稀有道具获取动画 [即时]
SkipNoblePhantasm=0                   # 跳过宝具动画 [即时]
UnlockFPS=0                           # 解锁游戏帧率上限 [需重启]
FPS=60                                # 目标帧率 (UnlockFPS=1 时生效，范围 15~240) [需重启]

# ==================== 4. 扩展功能 ====================
ServantTraitFilter=1                  # 从者筛选增强 - 扩展特性筛选项 [即时]
ServantFilterPresetBar=1              # 从者筛选增强 - 显示顶部快捷筛选预设栏 [即时]
ServantEquipFilterPreset=1            # 概念礼装筛选预设栏 [即时]
SupportFilterEnhance=1                # 助战筛选增强（多条件预设筛选控制台，日服内置中文译名映射与 20% 羁绊礼装）[即时]
HoloCharaGraph=0                      # 3D 全息闪卡 - 标准卡面 (CharaGraph) [即时]
HoloFace=0                            # 3D 全息闪卡 - 从者头像 (Face) [即时]
HoloNarrowFigure=0                    # 3D 全息闪卡 - 编队窄条 (NarrowFigure) [即时]
Live2DFigure=1                        # Live2D 动态立绘替换 [即时]
Live2DPointerTrack=1                  # Live2D 手势滑动追踪 [即时]
Live2DScenario=0                      # 剧情中显示 Live2D（默认关闭，剧情期间使用静态/超分立绘）[即时]
Live2DTerminalSync=1                  # 主大厅同步个人空间中意从者与语音互动 [即时]
Live2DRememberMyRoomLimit=1           # 记住个人空间切换的再临阶段/灵衣形态 [即时]
MyRoomIdleFace=1                      # 个人空间与主大厅长按自选待机表情与位置缩放 [即时]
GrandFormationRedesign=1              # 冠位编成界面重制 [即时]

# ==================== 5. 按需自动下载 ====================
AutoMappingDownload=0                 # 游戏启动时自动更新 mapping 汉化仓库 (仅日服) [需重启]
AutoCharaFigureDownload=0             # 从者立绘超分自动下载 (CharaFigure) [即时]
AutoCharaGraphDownload=0              # 从者卡面超分自动下载 (CharaGraph) [即时]
AutoNarrowFigureDownload=0            # 窄条头像超分自动下载 (NarrowFigure) [即时]
AutoFaceDownload=0                    # 从者头像超分自动下载 (Face) [即时]
AutoStatusDownload=0                  # 状态图超分自动下载 (Status) [即时]
AutoCommandCardNpCardTextDownload=0   # 宝具卡中文文本图自动下载 (仅日服) [即时]
AutoCommandCardSvtImgDownload=0       # 指令卡从者贴图自动下载 (仅调试) [即时]

# ==================== 6. 加载图与数值参数 ====================
LoadingOverlay=1                      # 自定义加载动画显示 [即时]
LoadingOverlayEdit=0                  # 加载图交互编辑模式 (长按加载图拖拽缩放) [即时]
MARGIN_RIGHT=45                       # 加载图右边距 (单位: DP，可为负数) [即时]
MARGIN_BOTTOM=14                      # 加载图下边距 (单位: DP，可为负数) [即时]
IMAGE_SIZE=150                        # 加载图显示尺寸 (单位: DP，范围 32~1000) [即时]
LoadingFPS=24                         # 加载图动画播放帧率 (单位: FPS，范围 1~120) [即时]
```

---

## Mod 目录结构

各服务器与渠道服的 `Mod` 存放根路径：

- **日服**：`/sdcard/Android/data/com.aniplex.fategrandorder/files/Mod/`
- **B 服**：`/sdcard/Android/data/com.bilibili.fatego/files/Mod/`
- **4399**：`/sdcard/Android/data/com.bilibili.fgo.m4399/files/Mod/`
- **小米**：`/sdcard/Android/data/com.bilibili.fgo.mi/files/Mod/`
- **九游**：`/sdcard/Android/data/com.bilibili.fgo.uc/files/Mod/`
- **华为**：`/sdcard/Android/data/com.bilibili.fgo.huawei/files/Mod/`
- **vivo**：`/sdcard/Android/data/com.bilibili.fgo.vivo/files/Mod/`

```text
Mod/
├── .gitignore                              # 自定义忽略更新文件规则 (语法与 Git 一致，可选)
├── configs/
│   ├── frep.config                         # 模块核心配置文件
│   ├── holocard.config                     # 3D 全息闪卡样式与白名单配置 (模块自动管理)
│   ├── myroom_idle_faces.json              # 个人空间待机表情与立绘位移缩放记录 (模块自动管理)
│   ├── servant_trait_filter.json           # 从者扩展筛选状态 (模块自动管理)
│   ├── servant_filter_presets.json         # 从者顶部筛选预设 (模块自动管理)
│   ├── servant_equip_filter_presets.json   # 概念礼装顶部筛选预设 (模块自动管理)
│   └── support_filter_presets.json         # 助战筛选增强预设 (模块自动管理)
├── anti_harmony.json                       # 国服文本替换词库 (优先读取，可由 App 可视化编辑)
├── live2d_myroom_limit.ini                 # 个人空间立绘形态记忆记录 (模块自动管理)
├── F_Replace/                              # 文本/数据替换词库 (亦兼容旧路径 F_Replace/anti_harmony.json)
├── Cache/                                  # 各类解码缓存、自动下载清单与闪卡原图副本 (模块自动管理)
├── CustomBg/                               # 游戏大厅与个人房间自定义背景目录 (由 App 管理)
│   ├── terminal/                           # 游戏大厅背景 (scene.json / assets/ / meta.json / preview.jpg)
│   └── myroom/                             # 个人房间背景 (scene.json / assets/ / meta.json / preview.jpg)
├── Font                                    # 自定义字体 AssetBundle 文件 (仅日服)
├── UI/                                     # UI 图集单精灵替换 PNG 目录 (仅日服)
│   ├── <AtlasName>/                        # 指定图集名匹配 (优先)
│   └── <SpriteName>.png                    # 全局精灵名兜底匹配
├── Figure/
│   ├── Live2D/                             # Live2D 动态立绘资产包目录
│   │   ├── view_adjust.json                # Live2D 独立位移与缩放微调记录 (模块自动管理)
│   │   └── <imageId>/                      # 按从者立绘 imageId 存放 (manifest.json / model.json / parts/ / 可选 scene/)
│   ├── CharaFigure/                        # 从者立绘 (Form/ 特殊形态, Lock/ 表情锁定)
│   │   └── AutoDownload/                   # 自动下载超分图集缓存
│   ├── CharaGraph/                         # 从者卡面 (国服反和谐卡框名字图亦放于此)
│   │   └── AutoDownload/                   # 自动下载超分图集缓存
│   ├── Faces/                              # 从者头像
│   │   └── AutoDownload/                   # 自动下载超分图集缓存
│   ├── NarrowFigure/                       # 窄版卡面
│   │   └── AutoDownload/                   # 自动下载超分图集缓存
│   ├── Status/                             # 状态详情立绘
│   │   └── AutoDownload/                   # 自动下载超分图集缓存
│   ├── CommandCard/                        # 指令卡通用色卡文字图片
│   │   ├── NpText/                         # 宝具卡文本图片替换
│   │   │   └── AutoDownload/               # 自动下载中文宝具卡文本缓存
│   │   └── SvtImg/                         # 指令卡人物贴图替换
│   │       └── AutoDownload/               # 自动下载指令卡从者贴图缓存 (仅调试)
│   ├── Load/                               # 自定义加载图像与动画 (animation.png + animation.json)
│   └── Master/                             # 御主头像与立绘 (Lock/ 全局锁定, equipXXXXX/ 按礼装)
├── Models/                                 # 从者战斗模型与贴图
│   ├── Motion/                             # 动作包替换
│   ├── Camera/                             # 镜头包替换
│   ├── Effect/Weapon/                      # 武器特效替换
│   └── Audio/                              # 战斗语音/音频替换
├── Np/                                     # 从者宝具模型与贴图资源
│   └── Audio/                              # 宝具音频替换
├── Script/                                 # 单 .txt 剧情文本文件
├── ScriptBundle/                           # .fgsb 剧情打包文件
├── ScriptVoice/                            # 剧情文本自定义语音
└── LocalizationJpn.txt                     # 本地化替换文本
```

---

## 资源替换指南

> [!WARNING]
> 高清超分与动态卡面（MP4 / WebP）会增加内存与显存开销。建议静态图保持原图 2 倍超分，动态卡面控制在 60 帧以内，避免低内存设备出现 OOM 或闪退。
>
> 动图首次加载会在后台生成缓存，期间偶有短暂卡顿属于正常现象，缓存生成完成后即可流畅复用。静态 WebP 与 PNG 均走高速静图管线（自动识别多帧动图与单帧静图）。

### 资源格式与优先级

| 资源类型 | 对应目录 | 支持格式 | 格式读取优先级 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **从者卡面** (`CharaGraph`) | `Figure/CharaGraph/` | `.mp4`, `.webp`, `.png`, `.astc`, `.astc.zstd` | `mp4` → `webp` → `png` → `astc` → `astc.zstd` | 自动区分动/静 WebP，支持 3D 闪卡与游戏内上传裁剪 |
| **窄卡面** (`NarrowFigure`) | `Figure/NarrowFigure/` | `.mp4`, `.webp`, `.png` | `mp4` → `webp` → `png` | 四角切角，支持 3D 闪卡与游戏内上传裁剪 |
| **头像** (`Face`) | `Figure/Faces/` | `.mp4`, `.webp`, `.png` | `mp4` → `webp` → `png` | 左上+右上切角，支持 3D 闪卡与游戏内上传裁剪 |
| **状态立绘** (`Status`) | `Figure/Status/` | `.webp`, `.png`, `.astc`, `.astc.zstd` | `webp` → `png` → `astc` → `astc.zstd` | 支持静态 WebP 与游戏内上传裁剪（不支持动图） |
| **剧情立绘** (`CharaFigure`) | `Figure/CharaFigure/` | `.png`, `.astc`, `.astc.zstd` | `png` → `astc` → `astc.zstd` | 不支持动图（动态立绘请使用 Live2D） |
| **Live2D 动态立绘** (`Live2D`) | `Figure/Live2D/<imageId>/` | 资产包 (`manifest.json` + `model.json` + `parts/` + 可选 `scene/`) | 部件支持 `.webp` / `.png` 互退 | 支持 4096 2x 超采样、表情口型同步与全屏动态场景特效 |
| **大厅/房间自定义背景** (`CustomBg`) | `CustomBg/<terminal\|myroom>/` | 静态图片 (`png/jpg/webp/bmp/heic`) 或 Live2D 背景包 (`.zip`) | 角色自带 Live2D 场景优先于槽位自定义背景 | 不支持视频；通过 App「自定义背景」页裁剪预览并部署 |
| **UI 单精灵** (`UIReplace`) | `UI/` | `.png` | `<图集名>/<精灵名>.png` → `<精灵名>.png` | 仅日服，自动动态合页 |

### 各类型替换细节说明

1. **从者卡面、窄卡面、头像与状态立绘**
   - **通用命名规范**：`[从者 ID]@[突破数]`（突破数通常为 `1`~`4`，部分灵衣从 `11` 开始，具体以实际 ID 为准；部分灵衣的从者 ID 可能会变化）。例如：`4000100@4.png`（奥尔加玛丽满破卡面）。
   - **快捷替换方式**：卡面、头像、窄条与状态立绘除手动放入目录外，也支持在游戏内直接通过相册或文件选择器导入图片并实时裁剪（卡面、头像与窄条亦支持 MP4 视频），模块会自动按标准命名落盘与切换（详见 [3D 全息闪卡与自定义裁剪上传](#3d-全息闪卡与自定义裁剪上传)）。
   - **不确定命名时**：可临时开启对应的 `Auto*Download` 开关，待自动下载后查看 `AutoDownload/` 文件夹里的实际文件名。
   - **剧情立绘 (`CharaFigure`)**：
     - **文件名**：以游戏内实际资源名为准（不适用上述 `ID@突破数` 命名规范）。
     - **特定形态**：存放在 `Figure/CharaFigure/Form/[FormID]/` 子目录中。
     - **表情锁定**：放入 `Figure/CharaFigure/Lock/` 的立绘将强制锁定为默认表情，且优先级最高。

2. **御主头像与立绘**
   - **全局替换**（最高优先级）：`Figure/Master/Lock/`
   - **特定礼装替换**：`Figure/Master/[礼装 ID]/`（例如 `equip00441/`）
   - **文件要求**：头像使用 `face.mp4` 或 `face.png`（`mp4` 优先）；主立绘为 `figure.png`；蒙版遮罩为 `figure_a.png`。

3. **UI 界面单精灵替换（仅日服）**
   - 开启 `UIReplace=1` 后，将替换图片放入 `Mod/UI/` 即可在不重打整张图集的情况下单独替换任意 NGUI 按钮或图标精灵。
   - 放在 `Mod/UI/<原图集名>/<精灵名>.png` 仅对该图集生效（推荐，避免同名误替换）；直接放在 `Mod/UI/<精灵名>.png` 则对所有图集兜底生效。

4. **战斗模型、特效与宝具资源**
   - **战斗模型 / 贴图 / 动作 / 武器特效 / 音频**：放入 `Models/` 及对应子目录（`Motion/`、`Camera/`、`Effect/Weapon/`、`Audio/`），进入战斗加载时自动替换。详见 [模型修改工具](https://t.me/fgomod/898)。
   - **宝具资源与音频**：放入 `Np/` 及 `Np/Audio/` 目录，自动替换对应宝具文件。

5. **指令卡色卡文字图片替换**
   - 将色卡文字图片放入 `Mod/Figure/CommandCard/`。
   - 示例文件：[Telegram 示例](https://t.me/fgomod/830)

6. **指令卡宝具文本与人物贴图替换**
   - **放置路径**：`Mod/Figure/CommandCard/NpText/`（宝具文本）或 `Mod/Figure/CommandCard/SvtImg/`（人物贴图）。
   - **自动下载开关**：
     - `AutoCommandCardNpCardTextDownload=1`：自动下载中文宝具卡文本图至 `CommandCard/NpText/AutoDownload/` 并自动替换（国服无需开启）。
     - `AutoCommandCardSvtImgDownload=1`：仅用于拉取原图至 `CommandCard/SvtImg/AutoDownload/` 方便核对从者 ID 变体命名，不参与替换。
   - **宝具文本命名规范**：
     - **A · 标准**：运行时贴图名 `card_servant_np` → `NpText/<svtId>.png`
     - **B · 灵基覆写**：运行时贴图名纯数字（如 `405910`）→ `NpText/<svtId>@405910.png`
     - **C · 变身**：运行时贴图名 `card_servant_np_304802` → `NpText/<svtId>@304802.png`
     - **D · 序号**：运行时贴图名 `card_servant_np4` → `NpText/<svtId>@4.png`
   - **示例**：
     - 标准：AtlasAcademy 链接 `.../Servants/Commands/4000100/card_servant_np.png` → 命名为 `4000100.png`。
     - 灵基覆写：水摩根第二宝具 `.../Servants/Commands/505300/505310.png` → 命名为 `505300@505310.png`。
   - **指令卡人物贴图命名规范**：`<id>@<灵基阶段>.png`（如圣玛修等在详情页与战斗中 ID 不同的变体，可开启 `AutoCommandCardSvtImgDownload` 查看实际文件名）。

---

## 特色功能指南

### Live2D 动态立绘与个人空间同步

模块内置原生 OpenGL Live2D 动态立绘与通用数据驱动场景引擎（支持宽/高立绘 4096 2x 超采样渲染、多线程加速解码防切图闪原图、表情同步、语音五元音口型联动、手势追踪以及全屏前/后景特效渲染），并提供个人空间联动体验：

1. **Live2D 资产包放置**
   - 资产包可使用 [FGO Live2D 动态立绘制作工具](https://t.me/fgomod/1038) 制作或导入二次修改（详见下文 [工具与扩展接口](#fgo-live2d-动态立绘制作工具)）。
   - 将资产包按立绘 `imageId` 放入 `Mod/Figure/Live2D/<imageId>/`，目录结构如下：
     ```text
     Mod/Figure/Live2D/<imageId>/
     ├── manifest.json       # 资产清单与对齐视口参数 (必需)
     ├── model.json          # 图层、骨骼/形变与物理参数 (必需)
     ├── fgo_faces.json      # FGO 表情编号映射与口型配置 (可选)
     ├── voice_tracks.json   # 语音口型动画轨道 (可选)
     ├── scene/              # 角色专属动态背景与前景特效 (可选，含 scene.json 与 assets/)
     └── parts/              # 部件分层贴图 (.webp 或 .png)
     ```
   - 开启 `Live2DFigure=1` 后，个人空间、主大厅会自动以动态 Live2D 替代静态立绘（剧情默认回退静态/超分立绘，如需在剧情中也启用请开启 `Live2DScenario=1`），支持文件变更热重载（放置或更新 `.reload` 文件亦可触发）。
   - **通用动态场景与特效（`scene v1`）**：支持全屏 NGUI 前/后景平面无缝覆盖完整游戏窗口（适配宽屏无黑边），提供多层图像/序列帧、GPU 波浪与帷幕扭曲、无缝 UV 滚动、流光扫光与动态调色、柔边遮罩、2D 视差、粒子动力学（飘雪/花瓣/星爆/流星雨、面部保护淡化与自动帧率降级）及循环关键帧轨道；场景仅在游戏大厅与个人房间主界面显示，进入子界面自动隐藏。
   - 开启 `Live2DPointerTrack=1` 后，在屏幕滑动手指时角色视线与头部/身体会自然跟随追踪。
2. **主大厅同步个人空间从者与互动（`Live2DTerminalSync`）**
   - 开启后（默认开启），主大厅将改为展示你在 **个人空间设置的中意从者**，点击立绘会直接触发个人空间同款语音与表情互动，不再切换当前编队从者。
   - 该功能对普通静态立绘同样生效，即使未安装 Live2D 资产包也能单独使用；若习惯原版点击切换编队从者，在 App 配置页即时关闭此项即可。
3. **记住个人空间立绘形态（`Live2DRememberMyRoomLimit`）**
   - 开启后（默认开启），你在个人空间内手动切换的再临阶段或灵衣形态会被自动记录到 `Mod/live2d_myroom_limit.ini`，再次进入个人空间或返回主大厅时会自动恢复上次选择的形态。
4. **个人空间与主大厅长按待机表情与位置缩放（`MyRoomIdleFace`）**
   - 在个人空间（以及开启 `Live2DTerminalSync` 后的**主大厅**）**长按从者立绘**弹出面板，可自定义各形态的默认待机表情，并通过三滑条调节立绘的水平/垂直位移与缩放（静态立绘与 Live2D 均支持，自动保存并双端同步）。

### 游戏大厅与个人房间自定义背景

模块 App 底部导航内置 **「自定义背景」** 页面（日服与国服均支持，Root / Shizuku 均可使用），可分别为 **游戏大厅** 与 **个人房间** 设置不同的自定义背景：

- **支持格式**：
  - **静态图片**：通过系统媒体选择器或文件选择器导入 `PNG / JPG / WebP / BMP / HEIC` 图片，内置横屏预览与拖拽缩放裁剪，自动保留原图以便随时重新构图。
  - **Live2D 动态背景包（`.zip`）**：通过文件选择器导入由工作台「背景模式」导出的标准 Live2D 背景包（也兼容从角色成品包中自动提取 `scene/`），模块会自动安全解压并生成静态预览与可选裁剪；动态粒子/波浪等实时效果进入游戏即可呈现。
  - *注意：不支持视频文件（`.mp4` / `.webm` 等会被拦截提示）。*
- **部署与管理**：保存后自动写入 `Mod/CustomBg/terminal/`（游戏大厅）或 `Mod/CustomBg/myroom/`（个人房间）并触发 `.reload` 热重载，无需重启游戏；每个槽位均支持独立开关、重新裁剪或一键恢复游戏默认背景。
- **作用域与优先级规则**：
  - 仅在 **游戏大厅主界面** 与 **个人房间主界面** 显示，进入中意从者选择、图鉴、商店、关卡地图等其他子界面时自动隐藏，避免覆盖常规界面 UI。
  - 若当前展示的从者自带 **Live2D 角色专属背景**（资产包内包含 `scene/scene.json`），则 **角色自带背景优先级高于此处设置的自定义背景**。

### 3D 全息闪卡与自定义裁剪上传

在 App 配置页「扩展功能 → 3D 全息闪卡渲染」中可独立开启标准卡面（`HoloCharaGraph`）、从者头像（`HoloFace`）与编队窄条（`HoloNarrowFigure`）的常驻与全屏 3D 闪卡渲染（均按替换图真实分辨率动态渲染，兼顾清晰度与切卡流畅度）。

- **预览与自定义上传入口**：
  - **标准卡面 (`CharaGraph`)**：在从者或概念礼装详情界面 **点击卡面**。
  - **从者头像 (`Face`)**：在灵基一览常规查看模式下 **长按头像**。
  - **编队窄条 (`NarrowFigure`)**：**长按窄条卡框左上角的职阶图标**。
  - **状态立绘 (`Status`)**：在从者详情界面 **长按顶部状态图或下方任意灵基/灵衣肖像**（无需开启全息闪卡开关，仅支持静态图；裁剪时默认开启官方风格边缘柔化，可自由调整羽化范围、四周裁切与圆角弧度）。
- **游戏内自定义图片 / 视频裁剪上传**：
  - 打开预览面板后，在侧边控制台的 **「自定义卡面 / 头像 / 窄条 / 状态图 / 视频」** 面板中，可通过 **「相册 / 照片」** 或 **「文件选择器」** 直接导入本地图片或 MP4 视频。
  - 内置实时卡框套框裁剪编辑器：支持单指拖拽与双指缩放构图，保存后自动按规范导出至对应 `Mod/Figure/` 目录并立即生效，无需重启游戏。
  - **多方案自由切换与无损重编**：同一从者的同一突破阶段支持保存多张自定义方案并一键切换（未启用方案自动以 `.__disabled_` 命名隔离，原始文件备份于 `Mod/Cache/CustomCardOriginals/` 供随时重新构图）；点击 **「停用自定义」** 即可即时恢复原版或 `AutoDownload` 超分图。

### 无缝转场与全链路性能优化

- **转场优化（`FadeOptimize`，默认开启）**：
  - 将日常高频纯 UI 界面（礼物盒、任务清单、御主详情、商店/灵衣缝制等）与标题进大厅的常规黑/白屏遮罩替换为 **无缝定格转场**，大幅缩短视觉等待。
  - 消除进入主大厅关闭公告后的禁触硬直，并在日服安全跳过冷启动静态启动页与 Unity Logo 展示。
- **宝具前后白屏转黑屏（`NpWhiteFadeToBlack`，默认开启）**：
  - 将战斗中释放宝具前后的强光白屏过渡替换为护眼黑屏过渡，夜间游玩更舒适。
- **加载与底层全链路优化（`AssetLoadOptimize` / `RuntimePerfOptimize`，默认开启）**：
  - 针对冷启动进大厅、回主大厅、编队与灵基/关卡列表滑动、进战加载及战斗渲染热路径做了全链路深度优化，显著降低切场卡顿与掉帧。

### 自定义加载图像与交互编辑

样例参考与下载：[Load 资源样例](https://github.com/Jekyell/F_Replace/releases/tag/load)

1. 创建 `Mod/Figure/Load/` 目录，放入精灵图 `animation.png` 及帧配置 `animation.json`。
2. 保持 `LoadingOverlay=1`，即可替换游戏右下角默认芙芙加载动画。
3. **可视化调整位置与大小**：
   - 在 App 配置页开启「加载图交互编辑模式」（`LoadingOverlayEdit=1`）。
   - 进入游戏出现加载图时，**长按加载图**即可进入交互编辑状态：单指拖动调整位置、双指捏合缩放尺寸，点击保存后自动将 `MARGIN_RIGHT`、`MARGIN_BOTTOM`、`IMAGE_SIZE` 写回 `frep.config`。
   - 调整完毕建议关闭 `LoadingOverlayEdit`，防止游玩时误触。

### 超分图集按需自动下载

开启 `AutoCharaFigureDownload` / `AutoCharaGraphDownload` / `AutoNarrowFigureDownload` / `AutoFaceDownload` / `AutoStatusDownload` 等开关后，游戏在加载对应从者资源时会自动按需从云端拉取高画质超分图集（已适配高画质静态 WebP，体积更小、加载更快）并实时刷新显示。建议国内网络环境挂梯子使用以保证下载稳定。

> [!TIP]
> - **本地 MOD 始终优先**：若本地目录已手动放入自定义文件（例如 `Figure/CharaGraph/4000100@4.png`），或通过闪卡预览界面上传了自定义图/视频，模块会始终优先加载本地文件，不会触发该资源的自动下载，也不会覆盖你的文件。
> - **独立缓存与增量更新**：自动下载的资源统一存放在各子目录的 `AutoDownload/` 文件夹中（例如 `Figure/CharaGraph/AutoDownload/`），支持云端清单增量校验与异常自动重试。

---

## 工具与扩展接口

### FGO Live2D 动态立绘制作工具

工具下载：[Telegram 发布页](https://t.me/fgomod/1038)

- 仅适配 **Antigravity（反重力）+ Nano Banana 3**，或多模态模型 + 官方/中转站的 **Nano Banana 3 API**。
- 解压后用反重力打开目录，直接对话让 AI 制作指定从者（支持导入成品包二次修改）。
- 工作台内置 **角色模式** 与独立 **背景模式**，提供「眼眉/嘴型交互精调台」、「物理调参」以及「场景与特效」可视化编辑器（支持波浪帷幕、无缝滚动、流光扫光、粒子系统与循环关键帧）；可一键导出角色 Live2D 包放入 `Mod/Figure/Live2D/`，或导出独立 Live2D 背景 `.zip` 直接导入 App「自定义背景」页（亦支持 ADB 一键推送）。
- 有任何报错、拆件或效果问题，直接让 AI 自行修改排查即可。

### 剧情文本语音接口 (ScriptVoice)

#### 一、文件放置
创建 `Mod/ScriptVoice/` 文件夹，按剧情 ID 建立子目录（支持 `mp3` / `wav` 格式）：

```text
Mod/ScriptVoice/
└─ 9415901010                ← 剧情ID
   ├─ 1.mp3                  ← 语音文件，文件名对应编号
   ├─ 2.mp3
   ├─ 3.mp3
   └─ Mapping/mapping.json   ← 映射表（也可直接放 9415901010/mapping.json，二选一）
```

#### 二、mapping.json 写法
```json
{
  "id": "9415901010",
  "1": [ { "jp": "日文原文", "cn": "中文翻译" } ],
  "2": [ { "jp": "……", "cn": "……" } ]
}
```

**规则说明**：
1. 最外层的 `"1"`、`"2"`、`"3"` 是语音编号，必须与语音文件名一致（`1.mp3`、`2.mp3`…）。
2. 数组条数不限，键名任意（`jp`、`cn`、`en` 均可，只匹配值不校验键名），不同语言文本可共用同一条音频。
3. 文本需与游戏台词逐字一致（含标点）；剧情中的 `[r]`、`[charaFace]` 等控制符会自动忽略，JSON 中填写纯文本即可。

- **示例配置下载**：[Telegram 示例配置](https://t.me/fgomod/818)

<details>
<summary>📦 剧情文本打包工具 (FGSB Tool)（旧版工具，展开查看）</summary>

<br />

工具下载：[FGSB Tool Releases](https://github.com/Jekyell/F_Replace/releases/tag/tools)

- **封包**（目录打包为 `.fgsb`）：`./fgsb_tool.exe pack ./剧情文件夹 20250209.fgsb`
- **解包**（`.fgsb` 解压为目录）：`./fgsb_tool.exe unpack 20250209.fgsb ./剧情文件夹`
- **读取逻辑**：打包文件存放在 `Mod/ScriptBundle/`。模块会优先读取 `Mod/Script/` 下的 `.txt` 解压文件。推荐直接使用 App 自动拉取，非必要情况下无需手动打包 `.fgsb`。

</details>

---

## 常见问题 (FAQ)

<details>
<summary><b>Q: 无 Root（LSPatch）用户如何通过 App 修改配置？</b></summary>

<br />

* 启动 **Shizuku** 后打开 FRep App 并授予权限即可直接使用（无 Root 时自动走 Shizuku 通道）。
* *注意：Shizuku 模式下无法访问 `/data/media/0`，保持默认存储路径（`自动` 或 `/storage/emulated/0`）即可。*

</details>

<details>
<summary><b>Q: MuMu 模拟器国际版启动游戏卡死 / 闪退怎么办？</b></summary>

<br />

* **问题原因**：MuMu 模拟器自带的系统翻译插件 (`com.mumu.acc`) 与本模块发生冲突。
* **解决方法**：
  1. 打开模拟器中的 **MT 管理器**，进入侧边栏的 **终端模拟器**。
  2. 输入以下命令禁用该插件：
     ```bash
     su
     pm disable com.mumu.acc
     ```
  3. 彻底重启模拟器（需在 Windows 系统托盘右键退出 MuMu 模拟器主程序后重新打开）。

</details>

<details>
<summary><b>Q: AutoDownload 功能下载很慢或者下载失败怎么办？</b></summary>

<br />

* **解决方法**：开启网络代理（梯子）后再进入对应界面触发下载即可，模块支持自动重试。

</details>

<details>
<summary><b>Q: 在 App 里改了开关但游戏里没立刻变化怎么办？</b></summary>

<br />

* 带有 **「即时」** 标签的开关（如 Live2D 互动、3D 全息闪卡、筛选增强、动画跳过、转场与性能优化、超分自动下载等）会在游戏内自动热生效。
* 带有 **「需重启」** 标签的开关（如 `UnlockFPS`、`UIReplace`、`FontReplace`、各项核心替换总开关等）需要在彻底关闭并重启游戏后生效。

</details>

---

## 相关链接

- [Telegram 频道](https://t.me/fgomod)
- [日服汉化仓库 (Jekyell/mappings)](https://github.com/Jekyell/mappings)
- [模型修改工具](https://t.me/fgomod/898)
- [FGO Live2D 动态立绘制作工具](https://t.me/fgomod/1038)
