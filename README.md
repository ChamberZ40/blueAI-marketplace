# BlueAI Marketplace

BlueAI 团队 Claude Code 插件市场。

## 可用插件

| 插件 | 描述 | 安装命令 |
|------|------|----------|
| [my-skills](https://github.com/ChamberZ40/my_skills) | 团队共享技能包，包含飞书开发工具 | `claude plugins add https://github.com/ChamberZ40/my_skills.git` |

## 安装插件

```bash
# 安装 my-skills 插件
claude plugins add https://github.com/ChamberZ40/my_skills.git
```

## 管理插件

```bash
# 查看已安装插件
claude plugins list

# 更新插件
claude plugins update my-skills

# 移除插件
claude plugins remove my-skills
```

## 插件列表

### my-skills

团队共享的 Claude Code 技能和插件集合。

**包含内容：**
- **lark-dev skill**: 飞书(Lark)开发工具包
  - 多维表格(Bitable)操作
  - 交互式卡片消息
  - WebSocket 事件回调
  - API 参考文档和示例脚本

**安装：**
```bash
claude plugins add https://github.com/ChamberZ40/my_skills.git
```

## 贡献插件

想要添加你的插件到市场？

1. Fork 这个仓库
2. 在 `plugins/` 下创建你的插件目录
3. 添加 `manifest.json` 文件
4. 更新 `marketplace-index.json`
5. 提交 Pull Request

## License

MIT
