# Chat01 模型筛选器

一个用于 Chat01 发现页的 Tampermonkey 油猴脚本。它按问答卡片左上角显示的模型名称筛选页面内容，不会调用 Chat01 的私有接口，也不会主动加载更多会话。

## 功能

- 按模型多选筛选，显示每个模型当前已加载的卡片数量。
- 提供“全选”和“清空”，并在页面重新加载后保留上次选择。
- 自动识别网站后续新增的卡片。
- 面板使用 Shadow DOM，样式与页面隔离，并适配深色模式和窄屏。
- 不发送网络请求，不收集分析数据；筛选条件只保存在 Chat01 站点的 `localStorage` 中。

## 安装

1. 在浏览器中安装 Tampermonkey 扩展。
2. 打开脚本安装地址：<https://raw.githubusercontent.com/zhishanqiongli/chat01-model-filter/main/chat01-model-filter.user.js>
3. 在 Tampermonkey 的安装页面确认安装，然后打开或刷新 Chat01 发现页。

脚本加载后会出现在发现页标题与问答卡片之间。勾选要显示的模型即可筛选；取消所有模型后页面会暂时不显示问答卡片。

`v1.1.1` 的运行时逻辑与最初可用的 `v1.0.0` 完全一致，只增加版本号、自动更新和仓库元数据。已经安装 `v1.1.0` 或更早手动版本的用户，从上面的地址重新安装一次即可确保立即切换；之后可由 Tampermonkey 按更新设置检查新版。

## 版本与回退

- `main`：当前稳定版本，当前为 `v1.1.1`。
- [`v1.1.1`](https://github.com/zhishanqiongli/chat01-model-filter/releases/tag/v1.1.1)：将运行时退回 `v1.0.0` 的修复版，只保留版本和更新元数据变化。
- [`v1.1.0`](https://github.com/zhishanqiongli/chat01-model-filter/releases/tag/v1.1.0)：实测不可用，已撤回，仅保留用于审计差异。
- [`v1.0.0`](https://github.com/zhishanqiongli/chat01-model-filter/releases/tag/v1.0.0)：最初交付的基线，脚本内容与首次交付时完全一致。

固定版本安装地址：

- `v1.1.1`：<https://raw.githubusercontent.com/zhishanqiongli/chat01-model-filter/v1.1.1/chat01-model-filter.user.js>
- `v1.1.0`（不可用，不建议安装）：<https://raw.githubusercontent.com/zhishanqiongli/chat01-model-filter/v1.1.0/chat01-model-filter.user.js>
- `v1.0.0`：<https://raw.githubusercontent.com/zhishanqiongli/chat01-model-filter/v1.0.0/chat01-model-filter.user.js>

`v1.0.0` 没有 `@updateURL`，安装这个固定地址后不会被新版自动覆盖，可作为简洁的稳定回退文本。`v1.1.1` 带有指向 `main` 的更新地址，未来发布更高版本时由 Tampermonkey 按其设置提示或执行更新。

## 工作方式

脚本只读取当前页面已经渲染出来的 DOM。Chat01 网站自己决定是否翻页、滚动加载或保留卡片；网站把新卡片加入页面后，脚本会重新统计并应用当前筛选条件。它不会为了某个模型主动翻页，也不会从其他页面预先抓取内容。

如果在模型筛选之外隐藏了部分问答，再取消筛选时，脚本只解除自己添加的隐藏类，不修改卡片原有内容和链接。

## 已知边界

- 网站调整发现页 DOM、模型标签或卡片地址后，脚本可能需要更新。
- 模型名称来自卡片标签，不读取回答正文，也不会判断回答质量。
- 筛选只影响当前已经加载的卡片；未请求到浏览器的卡片不在统计范围内。

## 文件

- `chat01-model-filter.user.js`：可安装脚本，同时包含更新元数据。
- `CHANGELOG.md`：版本变化。

## 开发检查

```sh
node --check chat01-model-filter.user.js
```

`v1.1.0` 的离线 DOM 复核没有复现真实浏览器中的失败，但用户实测确认它不可用，因此该版本已经撤回。`v1.1.1` 不再尝试定位或保留那组运行时改动，而是完整恢复 `v1.0.0` 的代码路径；两者的非元数据差异为零。

## License

MIT
