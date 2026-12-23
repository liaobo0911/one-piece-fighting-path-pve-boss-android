# GitHub Issues

需求和任务统一记录在 GitHub Issues，使用 gh 操作。
每次会话首次建单前，用 `gh repo view --json nameWithOwner` 核对目标为
`liaobo0911/one-piece-fighting-path-pve-boss-android`。不一致时先确认。

- 发布任务用 `gh issue create`，查询用 `gh issue list` 和
  `gh issue view <编号> --json number,title,body,labels,comments`。
- 用 `--parent` 建子任务，用 `--blocked-by` 标记前置任务。
  所有前置任务关闭后才解除阻塞。
- 用 `gh issue edit` 增删标签。关闭前先用 `gh issue comment`
  说明结论，再用 `gh issue close` 关闭。
- 公开内容只写脱敏结论。私人录屏、截图、设备标识、签名密钥和本地配置不得上传。

**PRs as a request surface: no.**
外部拉取请求不进入需求分类队列。
