# Gemini CLI 的 Google 搜索 扩展 · Ace Data Cloud

新安装使用 `gemini extensions install https://github.com/AceDataCloud/SerpMCP`。已有用户可运行 `gemini extensions update google-search-by-ace-data-cloud`，按提示更新至迁移版，再检查更新以切换来源。保留原有的扩展名称和凭据设置。固定旧标签的安装请改用新仓库 URL。

通过 Ace Data Cloud 调用 Google 网页、图片或新闻搜索，指定地区和语言并返回来源链接。 此扩展由 Ace Data Cloud 独立维护。

[English](../README.md) · [应用和 API Key](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini) · [当前价格](https://platform.acedata.cloud/models?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini)

在源码目录运行 `gemini extensions install .`。带版本的发行包发布后，可运行 `gemini extensions install https://github.com/AceDataCloud/SerpGemini`。

进入[应用页](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini)创建或复制 API Key，确认余额并授权所需接口 `/serp/google`。安装时在 **Ace Data Cloud Google Search API Token** 中填写原始 Key，可用 `gemini extensions config google-search-by-ace-data-cloud "Ace Data Cloud Google Search API Token"` 更新。请勿在对话中填写 Key。

先用 `gemini extensions list` 核对安装，再用 `gemini mcp list` 核对连接。在 Gemini CLI 中运行 `/serp-check` 可读取参考资料。主模型请求可能产生用量。

可明确指定网页、图片或新闻搜索及地区和语言；每次实际搜索可能扣费。
