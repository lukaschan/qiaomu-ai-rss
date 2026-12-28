## 中文

同步上游 0.32.14，保留 fork 修改：解除 5 MB XML 上限、每源条数/篇数/1 MB 累计/单篇截断、2,000 源上限与 20 MB 正文总量上限，适用于大型合并 feed。

- 可将当前列表中已加载、符合筛选条件的文章一次标为已读。确认前可取消；超过 5000 条已读记录时会先提示。
- 批量保存失败时可重试；失败的标记不会随其他保存写入磁盘。
- 刷新个人订阅时，当前打开的文章也会显示最新正文。

安装：下载下方 `main.js`、`manifest.json`、`styles.css`，放到 `.obsidian/plugins/qiaomu-ai-rss/` 替换原文件（插件 id 未变，设置与数据保留），重启 Obsidian。

## English

Synced with upstream 0.32.14, keeping the fork changes: no 5 MB XML cap, no per-feed item/count/1 MB/truncation limits, no 2,000-subscription cap, and no 20 MB total body cap.

- Mark all loaded articles that match the current list filters as read. You can cancel before confirming, and the reader warns when the 5,000-record limit would be exceeded.
- Retry after a failed batch save. A failed batch no longer leaks into subsequent saves.
- Refreshing a personal feed also updates the body of the open article.

Install: drop the three files below into `.obsidian/plugins/qiaomu-ai-rss/` (same plugin id, settings preserved), then restart Obsidian.
