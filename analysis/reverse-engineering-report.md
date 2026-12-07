# 影库管家 (yingkuguanjia) v2.6.7 逆向分析报告

> AI生成

## 1. 基本信息

| 属性 | 值 |
|------|-----|
| 应用名称 | 影库管家 (yingkuguanjia) |
| 版本 | 2.6.7 |
| 文件名 | 影库管家-install.2.6.7.exe |
| 文件大小 | 770,998,090 字节 (734.8 MB) |
| SHA-256 | 9d630de3333c0bc48239c158778f2ee437693ba66eba0ff4e9f3aa78dc9ce071 |
| 格式 | PE32 (x86, 32位) |
| 架构 | Windows x86 |
| Image Base | 0x400000 |

## 2. 技术栈

### 2.1 编译器与框架

| 组件 | 详情 |
|------|------|
| 编译器 | Embarcadero Delphi for Win32 compiler version 36.0 (29.0.55362.2017) |
| UI 框架 | VCL (Visual Component Library) |
| 网络组件 | ICS (Internet Component Suite), WinHTTP |
| 安装器 | Inno Setup 6.7.0 (Setup Data), 6.5.0 (Messages) |
| 前端框架 | Web 前端 (Vite 打包, CSS 文件名含 content hash) |
| UI 组件库 | Mu 系列组件 (MuButton, MuChip, MuCoverImg, MuIcon, MuMarquee, MuSheet, MuSwitch) |
| UI 主题 | lumen |

### 2.2 PE 段结构

| 段名 | 起始地址 | 大小 | 属性 |
|------|----------|------|------|
| .text | 0x401000 | 704 KB | 可读/可执行 |
| .itext | 0x4b1000 | 8 KB | 可读/可执行 |
| .data | 0x4b3000 | 16 KB | 可读/可写 |
| .bss | 0x4b7000 | 32 KB | 可读/可写 |
| .idata | 0x4bf000 | 8 KB | 可读/可写 |
| .didata | 0x4c1000 | 4 KB | 可读/可写 |
| .edata | 0x4c2000 | 4 KB | 可读 |
| .tls | 0x4c3000 | 4 KB | 可读/可写 |
| .rdata | 0x4c4000 | 4 KB | 可读 |
| .reloc | 0x4c5000 | 72 KB | 可读 |
| .rsrc | 0x4d7000 | 388 KB | 可读 |

### 2.3 统计信息

- 分析函数数量: 2,523
- 字符串数量: 1,999
- 符号数量: 17,936
- PE 段总大小: ~4.3 MB
- 附加数据 (Inno Setup 载荷): ~766.5 MB

### 2.4 链接的系统库

kernel32, user32, advapi32, oleaut32, comctl32, winhttp, ncrypt, netapi32, urlmon, shell32, gdi32

## 3. 版本信息 (PE 资源)

| 字段 | 值 |
|------|-----|
| ProductName | yingkuguanjia |
| FileDescription | yingkuguanjia Setup |
| ProductVersion | 2.6.7 |
| CompanyName | (空) |
| FileVersion | (空) |
| LegalCopyright | (空) |

## 4. 功能模块分析

从内嵌 ZIP 归档的 61 个 CSS 文件名提取的完整功能列表:

### 4.1 视频管理
- VideoPlayer - 视频播放器
- VideoView - 视频浏览视图
- VideoDetail - 视频详情页
- VideoImport - 视频导入
- VideoDedup - 视频去重
- video-editor - 视频编辑器
- webPlayer - 网页播放器
- immersive-video - 沉浸式视频播放
- TranscodeDialog - 视频转码对话框
- SubtitleGenerateDialog - 字幕生成对话框
- FilmStripShorts - 影片条/短视频

### 4.2 图片管理
- image-view - 图片查看器
- ImageList - 图片列表
- ImagePreview - 图片预览
- ImageEdit - 图片编辑
- ImageImport - 图片导入
- ImageDedup - 图片去重
- CoverImg - 封面图片
- CoverPicker - 封面选择器

### 4.3 音乐管理
- MusicAppShell - 音乐应用外壳
- MusicCard - 音乐卡片
- MusicHomePage - 音乐首页
- TrackTable - 音轨表格

### 4.4 文章/漫画/小说
- ArticleList - 文章列表
- ArticleMediaLightbox - 文章媒体灯箱
- ComicDetail - 漫画详情
- novel - 小说阅读
- novel-ui - 小说界面
- ChapterEditor - 章节编辑器

### 4.5 艺术家管理
- ArtistDetailPage - 艺术家详情页
- ArtistsPage - 艺术家列表页

### 4.6 画廊
- GalleryDetail - 画廊详情

### 4.7 用户界面
- HomeView - 首页视图
- LoginView - 登录视图
- ConfigView - 配置视图
- LicenseView - 许可证视图
- FeedbackView - 反馈视图
- HistoryPage - 历史页面
- FavoritesPage - 收藏页面
- FavoriteList - 收藏列表
- FoldersPage - 文件夹页面
- CategoryView - 分类视图
- UnifiedSearchBar - 统一搜索栏
- ListPageTemplate - 列表页模板
- EmptyState - 空状态提示
- HotspotListSection - 热点列表区域

### 4.8 标签管理
- tag-manage - 标签管理
- TagSelector - 标签选择器

### 4.9 批量操作与导出
- batch-edit - 批量编辑
- ClipExportDialog - 片段导出对话框
- GifExportDialog - GIF 导出对话框

### 4.10 多用户支持
- MultiUserHelp - 多用户帮助

### 4.11 UI 组件库 (Mu 系列)
- MuButton, MuChip, MuCoverImg, MuIcon, MuMarquee, MuSheet, MuSwitch
- lumen (UI 主题/设计系统)

## 5. 架构推断

```
┌─────────────────────────────────────────┐
│         Inno Setup 6.7.0 安装器          │
│  ┌───────────────────────────────────┐  │
│  │     Delphi VCL 应用程序 (x86)      │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │    Web 前端 (Vite 打包)      │  │  │
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │  Mu UI 组件库          │  │  │  │
│  │  │  │  lumen 主题           │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  │  CSS (61 文件) + JS + HTML  │  │  │
│  │  └─────────────────────────────┘  │  │
│  │  ICS 网络组件 / WinHTTP          │  │
│  │  VCL UI 框架                     │  │
│  └───────────────────────────────────┘  │
│  嵌入 ZIP 归档 (前端资源)               │
└─────────────────────────────────────────┘
```

### 架构特点:
1. **Delphi 原生后端**: 使用 Delphi VCL 构建桌面应用核心逻辑
2. **Web 前端嵌入**: 通过内嵌 ZIP 归档打包 Vite 构建的 Web 前端资源
3. **混合架构**: 可能是 Delphi 内嵌 WebView 加载前端页面，或通过内置 HTTP 服务器提供 Web 界面
4. **媒体处理能力**: 支持视频转码、字幕生成、图片去重等专业媒体处理功能
5. **多格式支持**: 视频、图片、音乐、文章、漫画、小说等多种媒体格式统一管理

## 6. 分析方法

### 6.1 使用工具
- **REA (Reverse Engineer Anything)**: Ghidra 12.2 驱动的二进制分析
  - `open_binary` - 加载 PE 可执行文件
  - `binary_overview` - 获取段结构和函数统计
  - `inspect_managed_artifact` - 排除 .NET 可能性
  - `search_strings` - 搜索关键字符串
  - `list_procedures` / `list_names` - 函数和符号清单
  - `list_segments` - 内存段详情

### 6.2 直接文件分析
- PowerShell 字节搜索: 定位 Inno Setup 签名、Delphi 编译器标识、UTF-16 版本信息
- ZIP 本地文件头解析: 提取内嵌前端资源文件名
- PE 资源段分析: 提取版本信息字符串

### 6.3 关键发现路径
1. REA binary_overview → PE32 x86, 2523 函数, 1999 字符串
2. inspect_managed_artifact → 非 .NET 程序
3. PowerShell 搜索 "Inno Setup Setup Data" → 确认 Inno Setup 6.7.0 安装器
4. PowerShell 搜索 "Embarcadero Delphi" → 确认 Delphi 36.0 编译器
5. UTF-16 搜索 PE 资源 → 提取 ProductName=yingkuguanjia, ProductVersion=2.6.7
6. ZIP 头解析 → 61 个 CSS 文件名揭示完整功能模块

## 7. 限制与未知

1. **内嵌 ZIP 归档不完整**: Inno Setup 压缩格式包裹的 ZIP 数据无法直接解压，需要 Inno Setup 工具链提取
2. **Delphi 源码不可恢复**: Ghidra 反编译可还原伪代码，但无法恢复原始 Delphi 源代码
3. **运行时行为未验证**: 本次分析为静态分析，未执行程序验证运行时行为
4. **具体数据库/存储方案未知**: 虽搜索到 DB 相关字符串，但具体数据库引擎未确认
5. **网络通信协议未知**: 虽发现 WinHTTP/ICS 组件，但具体 API 端点和协议未确认

> AI生成
