# 影库管家 (yingkuguanjia) 逆向分析项目

> AI生成

## 项目简介

本项目是对 **影库管家 v2.6.7** Windows 可执行文件的逆向分析记录。

## 分析对象

- **文件**: 影库管家-install.2.6.7.exe
- **大小**: 734.8 MB
- **SHA-256**: `9d630de3333c0bc48239c158778f2ee437693ba66eba0ff4e9f3aa78dc9ce071`
- **格式**: PE32 x86

## 技术栈

- **后端**: Embarcadero Delphi 36.0 (VCL 框架)
- **前端**: Web 前端 (Vite 打包, Mu UI 组件库, lumen 主题)
- **安装器**: Inno Setup 6.7.0
- **平台**: Windows x86 (32位)

## 功能模块

视频管理、图片管理、音乐管理、文章/漫画/小说阅读、艺术家管理、画廊、标签管理、批量编辑、字幕生成、视频转码、多用户支持等。

## 详细报告

完整分析报告见 [analysis/reverse-engineering-report.md](analysis/reverse-engineering-report.md)

## 分析工具

- REA (Reverse Engineer Anything) + Ghidra 12.2
- PowerShell 直接文件分析

## 许可证

本项目仅用于安全研究和技术分析目的。

> AI生成
