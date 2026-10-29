# Reelax 助手 · Wiki

> 浏览器扩展 **Reelax 助手** 的完整使用手册。适用于 **Chrome / Edge**（Manifest V3）。

- 仓库：<https://github.com/Bigbo12138/reelax-script-dev>
- 最新版本：**v1.14.9**
- 下载：[Releases](https://github.com/Bigbo12138/reelax-script-dev/releases)
- 变更历史：[CHANGELOG](https://github.com/Bigbo12138/reelax-script-dev/blob/main/CHANGELOG.md)

---

## 它是什么

扩展在浏览器启动时自动打开 [reelax.cn](https://reelax.cn/)，并向该站点注入一组可配置的 JS 脚本（等价油猴 `@grant none`，可直接访问页面全局 `window.arcaneReelax`），实现挂机钓鱼的全流程自动化：

```
开页 → 登录 → 切图/换饵 → 补满杆数 → 加点/专精 → 保底监控 → 出售/献祭 → 市场挂单 → 通知
```

---

## 文档目录

| 页面 | 内容 |
|---|---|
| [1. 安装与更新](1.-安装与更新) | 解压安装、开发者模式加载、如何更新到新版本 |
| [2. 快速上手](2.-快速上手) | 五分钟配置跑通，第一次打开游戏看什么 |
| [3. 设置项参考](3.-设置项参考) | 全部 `storage.local` 配置键、默认值、含义 |
| [4. 自动切图与补杆](4.-自动切图与补杆) | 选图优先级、船可达判定（等级 + 转生木桶）、补杆调度机制 |
| [5. 加点·专精·保底](5.-加点·专精·保底) | 自动加点阈值策略、专精投资、保底监控与洗点触发 |
| [6. 世界 Boss](6.-世界-Boss) | 属性择优口径、战前洗点、战后恢复、补杆 |
| [7. 一键市场](7.-一键市场) | 批量挂单、捡漏、价格检测、可议价重挂、全选与自动取消勾选 |
| [8. 自动出售与献祭](8.-自动出售与献祭) | 鱼/装备出售规则、献祭门槛百分比（0 = 关闭） |
| [9. 通知与日报](9.-通知与日报) | 企业微信 webhook、飞书自建应用、日报定时推送 |
| [10. Python 桥与 devtools](10.-Python-桥与-devtools) | 请求签名原理、ws 桥、CLI 用法、排障 |
| [11. 常见问题 FAQ](11.-常见问题-FAQ) | 插件不生效、掉线、市场挂不上、编码问题等 |
| [12. 开发与发布](12.-开发与发布) | 目录结构、改脚本守则、版本规则、Release 流程 |

---

## 三十秒上手

1. 到 [Releases](https://github.com/Bigbo12138/reelax-script-dev/releases) 下载 `reelax-script-dev-vX.Y.Z.zip` 解压。
2. `chrome://extensions` → 开启**开发者模式** → **加载已解压的扩展程序** → 选择含 `manifest.json` 的目录。
3. 固定扩展图标 → 点开 → **打开设置** → 填企业微信 webhook（可选）→ 保存。
4. 打开 `https://reelax.cn/`，右下角出现控制面板即成功。

---

## 重要提醒

- 临时加载的扩展在浏览器**完全退出**后不会自动加载，重启后需重新「加载已解压的扩展程序」。
- 修改扩展版本后必须到 `chrome://extensions` 点该扩展的**重新加载**，仅刷新页面不够。
- 本扩展仅作用于 `reelax.cn`，不读取其它站点数据；登录凭据只在本地运行期文件 `scripts/login_credentials.js` 中存在，已被 `.gitignore` 排除。
