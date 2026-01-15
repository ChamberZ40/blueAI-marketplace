# BlueAI Marketplace

BlueAI 团队 Claude Code 插件市场。

## 添加市场

```bash
# 方式 1: 通过 GitHub
/plugin marketplace add ChamberZ40/blueAI-marketplace

# 方式 2: 通过 Git URL
/plugin marketplace add https://github.com/ChamberZ40/blueAI-marketplace.git
```

## 安装插件

添加市场后，使用以下命令安装插件：

```bash
/plugin install my-skills@blueAI-marketplace
```

## 可用插件

| 插件 | 描述 | 安装命令 |
|------|------|----------|
| [my-skills](https://github.com/ChamberZ40/my_skills) | 团队共享技能包，包含飞书开发工具 | `/plugin install my-skills@blueAI-marketplace` |

## 插件详情

### my-skills

团队共享的 Claude Code 技能和插件集合。

**包含内容：**
- **lark-dev skill**: 飞书(Lark)开发工具包
  - 多维表格(Bitable)操作
  - 交互式卡片消息
  - WebSocket 事件回调
  - API 参考文档和示例脚本

## 管理插件

```bash
# 查看已安装插件
claude plugins list

# 更新市场
/plugin marketplace update blueAI-marketplace

# 更新插件
claude plugins update my-skills

# 移除插件
claude plugins remove my-skills
```

## 贡献插件

想要添加你的插件到市场？

1. Fork 这个仓库
2. 编辑 `.claude-plugin/marketplace.json`
3. 在 `plugins` 数组中添加你的插件信息
4. 提交 Pull Request

### 插件条目格式

```json
{
  "name": "your-plugin-name",
  "source": {
    "source": "github",
    "repo": "your-username/your-plugin-repo"
  },
  "description": "插件描述",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  },
  "keywords": ["keyword1", "keyword2"],
  "category": "productivity"
}
```

## License

MIT
