# 开发环境

## 获取仓库

已有本地副本时直接进入仓库根目录。首次获取时执行

```sh
git clone https://github.com/YoshinoJin/KyouNoGohan.git
cd KyouNoGohan
git status -sb
```

## 工具与检查

| 工具 | 用途 | 检查方式 |
| --- | --- | --- |
| Git | 同步版本 | `git remote -v` |
| Node.js LTS 和 npm | 后续开发与测试 | `node --version` 和 `npm --version`，Windows 可用 `npm.cmd` |
| 微信开发者工具稳定版 | 本地编译、模拟器和真机预览 | 启动并检查项目列表 |

目前没有依赖清单或小程序工程，无需安装 npm 依赖。计划采用微信原生小程序、TypeScript、WXML 和 WXSS。工程建立后，在包含依赖清单和 npm 锁文件的目录运行 `npm ci`，以实际脚本为准执行测试。

## 数据与配置

首轮使用本地模拟数据，无需连接生产数据库或开通云服务。示例配置只写占位符。真实配置和数据库文件保存在仓库外，服务端密钥不得打包进小程序。微信开发者工具的个人配置不参与同步。

Codex Cloud 可用于审查代码和运行自动化检查。涉及微信身份、设备权限和真机交互的结果需在本地单独验证。
