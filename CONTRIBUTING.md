# 贡献指南

## 如何提交插件

1. Fork 这个仓库
2. 在 `plugins/` 下创建以你的插件 ID 命名的目录
3. 创建 `manifest.json` 文件，包含插件元数据
4. 在 `marketplace-index.json` 中添加你的插件信息
5. 提交 Pull Request

## 插件要求

- 插件仓库必须包含 `.claude-plugin/plugin.json`
- 必须有清晰的 README.md 说明
- 应包含 LICENSE 文件
- 代码中不能包含硬编码的敏感信息（API keys, secrets 等）

## manifest.json 格式

```json
{
  "id": "your-plugin-id",
  "name": "Your Plugin Name",
  "version": "1.0.0",
  "description": "插件描述",
  "author": {
    "name": "Your Name",
    "url": "https://github.com/yourname"
  },
  "repository": "https://github.com/yourname/your-plugin.git",
  "license": "MIT",
  "keywords": ["keyword1", "keyword2"]
}
```

## 审核标准

- 代码质量和可读性
- 文档完整性
- 无安全漏洞
- 无恶意代码
