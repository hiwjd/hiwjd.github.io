---
layout: post
title:  "Godot导出加密版本"
date:   2026-12-17
categories: post
---

Godot导出加密版本需要自己编译导出模板，这里介绍下我在Mac上的操作流程

## 准备工作

- 下载Godot源码，从github上克隆或者下载你本地使用的Godot版本

```bash
git clone git@github.com:godotengine/godot.git -b 4.8
```

- 安装scons、vulkan_sdk、d3d12_sdk、mingw-w64 d3d和mingw用于交叉编译成windows版本

```bash
brew install scons

# 注意，安装完后打开安装目录版本号目录下的MaintenanceTool.app，勾选metal更新
python3 misc/scripts/install_vulkan_sdk_macos.sh

python3 misc/scripts/install_d3d12_sdk_windows.py

brew install mingw-w64
```

- 生成Encryption Key

```bash
openssl rand -hex 32
```

## 编译export_template

```bash
# 指定Encryption Key，在执行编译的终端内执行
export SCRIPT_AES256_ENCRYPTION_KEY="xxxxxx"

# 进入Godot源码目录
cd path/to/godot

# 编译windows下release和debug
scons platform=windows target=template_debug arch=x86_64 use_mingw=yes
scons platform=windows target=template_release arch=x86_64 use_mingw=yes

# 编译mac下intel、arm2平台的release和debug
scons platform=macos arch=x86_64 target=template_debug
scons platform=macos arch=x86_64 target=template_release
scons platform=macos arch=arm64 target=template_release
scons platform=macos arch=arm64 target=template_debug

# 合并mac下2平台文件，这样发布的universal版本在2平台都能跑
cp -r misc/dist/macos_template.app ./macos_template.app
lipo -create godot.macos.template_debug.x86_64 godot.macos.template_debug.arm64 -output macos_template.app/Contents/MacOS/godot_macos_debug.universal
lipo -create godot.macos.template_release.x86_64 godot.macos.template_release.arm64 -output macos_template.app/Contents/MacOS/godot_macos_release.universal
chmod +x macos_template.app/Contents/MacOS/*

# 压缩成zip，后面在Godot里指定时用
zip -r macos.zip macos_template.app
```

## 在Godot中配置
在Export窗口的Options页面：
- Custom Template下的Debug和Release选项都选择前面压缩的macos.zip
在Export窗口的Encryption页面，根据需求配置需要加密的文件：
- Filters to include files/folders：*.tscn,*.tres
- Encryption Key：输入前面生产的
