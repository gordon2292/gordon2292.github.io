# 记忆小岛

中文静态网站，适合 GitHub Pages。孩子每天完成词语、顺序和位置三种短练习；浏览器记录正确率、连续天数和趋势，并根据各类游戏最近表现调整下一次难度。家长可查看总结、编辑词库、导出或导入记录。

## 发布到 GitHub Pages

将本目录的 `index.html`、`style.css`、`app.js` 和 `.nojekyll` 放在仓库根目录，仓库 Settings → Pages → Build and deployment 选择 **Deploy from a branch**，选择 `main` / `(root)`。项目地址通常为 `https://<用户名>.github.io/<仓库名>/`。

这是纯静态网站。数据使用 `localStorage`，仅存在当前浏览器，不会随 GitHub Pages 账户同步。换设备时，在家长总结页导出 JSON 文件并在新设备导入。导出文件包含练习记录，妥善保管。清除浏览器站点数据会删除未导出的记录。家长页是界面区分，不是账户权限控制。

## 调整内容

家长总结页可以改词库（每行一个词，至少 12 个）。游戏规则和题库默认值在 `app.js` 中；更新网站代码不会覆盖用户浏览器里已有的练习记录。
