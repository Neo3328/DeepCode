# DeepCode · 本地 MCP

**Windows x64 · 免安装 · 无需账号或订阅**

[下载本地 MCP 1.0.0（ZIP）](https://github.com/Neo3328/DeepCode/releases/download/local-mcp-v1.0.0/DeepCode-Local-MCP-1.0.0-win-x64.zip) · [版本记录](https://github.com/Neo3328/DeepCode/releases)

这是独立的本地文件工具服务。通过标准输入输出（stdio）连接，不启动公网隧道，不要求登录、联网激活或付费。旧版桌面 Bridge 是另一套入口，不需要安装它。

## 连接客户端

1. 解压整个 ZIP，例如解压到 `D:\DeepCode\local-mcp`。保留旁边的 `bin` 目录。
2. 在支持 stdio 的 MCP 客户端中添加下列配置。请把 `D:\Projects\demo` 换成实际存在的工作目录。
3. 重启客户端，调用 `list_directory` 查看工作目录。不要双击 EXE 等待图形界面，它由客户端启动。

```json
{
  "mcpServers": {
    "deepcode-local": {
      "command": "D:\\DeepCode\\local-mcp\\DeepCode-MCP.exe",
      "args": ["D:\\Projects\\demo"]
    }
  }
}
```

## 功能

| 工具 | 用途 |
| --- | --- |
| `list_directory`、`find_files`、`search_files` | 列目录、匹配文件、搜索内容 |
| `read_files`、`read_file`、`read_image` | 读取文本和图片 |
| `apply_patch` | 对工作目录中的文件应用修改 |
| `batch_file_tools` | 批量调用工具 |

可在参数中传入 1–8 个工作目录。工具可以写文件，请只指定需要处理的目录。该版本不包含桌面 IDE、远程隧道或云端模型服务。

## 自愿赞助

如果 DeepCode 帮你省下了时间，欢迎用支付宝支持开发。**赞助不影响任何本地功能，无需兑换或激活。**

<img src="assets/alipay.jpg" alt="支付宝自愿赞助二维码" width="280">
