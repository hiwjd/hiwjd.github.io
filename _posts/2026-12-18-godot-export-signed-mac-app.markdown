---
layout: post
title:  "Godot导出签名公正过的Mac版App"
date:   2026-12-17
categories: post
---

## 加入 Apple Developer Program
前往 https://developer.apple.com/cn/programs/enroll/ 按步骤填写资料、付款后，差不多隔1天就审核通过了

## 创建证书请求文件
- 打开钥匙串访问应用
- 点击顶部菜单栏 钥匙串访问 -> 证书助理 -> 从证书颁发机构请求证书
- 填写邮件、选择保存到磁盘
- 点击继续，会保存一个.certSigningRequest文件，记住文件位置

## 创建安装证书
- 登录苹果开发者并前往 https://developer.apple.com/account/resources/certificates/list
- 点击Certificates右侧的加号
- 找到勾选Software分类下的Developer ID Application
- 点击 Continue
- 文件选择上一步生成的证书请求文件（.certSigningRequest）
- 点击 Continue 生成证书（.cer文件）
- 双击生成的证书，导入到钥匙串登录项目

## 验证证书
- 在终端执行：security find-identity -v -p codesigning
- 如果输出了：xxxx "Developer ID Application: xxx (TEAMID)"说明证书有效
- 如果没有，去钥匙串应用登录/我的证书查看，如果看到“证书不受信任”，前往：https://www.apple.com/certificateauthority/
- 下载双击导入： Developer ID - G2
- 下载双击导入： Worldwide Developer Relations - G3
- 再次执行：security find-identity -v -p codesigning查看

## 生成Apple ID Password
- 前往：https://account.apple.com/account/manage
- 在“登录和安全性”找到App专用密码
- 点击加号，输入名称（可以输入游戏名称），点击创建
- 记住显示的文字（xxxx-xxxx-xxxx-xxxx格式）

## 在Godot配置
- 打开Project/Export界面，这里要添加苹果导出模板，不细说了
- Codesign选择Xcode codesign
- Apple Team ID填“验证证书”环节输出中括号内内容
- Identity填“验证证书”环节输出的冒号内的内容
- Notarization选择Xcode notarytool
- Apple ID Name填开发者邮箱
- Apple ID Password填“生成Apple ID Password”环节生成的内容
- 可以尝试导出看看，中间会提示输入电脑密码，还会卡一会，是正常的
- 导出后可以执行`spctl -a -vvv -t install "xxx.app"`看输出内容是不是有xxx.app accepted内容，有的话就OK了
