# NetInit Pro - 交换机快速初始化和配置工具

<div align="center">

![logo](images/logo.png)

**专业的交换机快速初始化和标准化配置解决方案**

[English](#english) | [中文](#中文)

---

### 官方公众号
<img src="images/wechat_qrcode.png" alt="理想壹点时间" width="200"/>

**微信公众号：给理想壹点时间**

关注我们获取最新功能更新、使用教程和行业资讯。

---

</div>

## 中文

### 📋 功能特性

NetInit Pro 是一个功能完整的交换机快速初始化和配置工具，支持多厂商、多协议的批量部署：

#### 核心功能
- **快速初始化**：一键初始化新交换机，自动配置基本参数
- **标准化配置**：预设业界标准配置模板，快速部署
- **多厂商支持**：华为、中兴、神州数码、迈普等主流厂商
- **批量操作**：批量配置多台交换机，提升效率10倍
- **配置模板**：可视化编辑和保存常用配置模板
- **VLAN配置**：自动化创建和配置VLAN
- **端口管理**：批量配置端口速率、模式、状态
- **验证和诊断**：自动检测配置是否正确
- **配置备份**：保存配置历史，快速恢复
- **数据导入/导出**：支持Excel、CSV格式的批量导入

#### 高级功能
- **脚本自动化**：支持编写和执行配置脚本
- **配置对比**：自动对比设备间的配置差异
- **日志记录**：详细记录所有操作和变更
- **性能监控**：实时监控交换机性能指标
- **告警通知**：异常情况自动告警

### 🎯 应用场景

- 🏫 **学校网络部署** - 快速初始化校园网交换机
- 🏢 **企业网络建设** - 标准化部署企业网络
- 🌐 **运营商扩容** - 批量初始化新增设备
- 🔧 **网络维护** - 快速修复和重新配置设备
- 📊 **容量规划** - 监控和优化网络容量

### 💻 系统要求

- **操作系统**：Windows 7及以上 / Linux / macOS
- **Python**：3.8+（仅用于开发）
- **内存**：最低512MB，建议2GB+
- **网络**：支持管理IPv4/IPv6网络设备

### 📦 安装与使用

#### 方式一：使用预编译版本（推荐）
```bash
1. 下载最新版本的 NetInit-Pro.exe
2. 直接运行安装程序
3. 启动应用即可使用
```

#### 方式二：从源代码运行
```bash
git clone https://github.com/yourusername/netinit-pro.git
cd netinit-pro
pip install -r requirements.txt
python sw.py
```

### 🚀 快速开始

1. **启动应用**
   - 运行 NetInit Pro

2. **导入交换机列表**
   - 文件 → 导入 → 选择CSV或Excel文件
   - 或手动添加单台交换机

3. **选择配置模板**
   - 从预设模板中选择（如"学校标准配置"）
   - 或使用自定义模板

4. **批量配置**
   - 选择目标交换机
   - 点击"应用配置"
   - 等待配置完成

5. **验证和备份**
   - 检查配置是否成功
   - 备份配置文件

### 📸 主要界面

- **首页**：快速导入和批量操作
- **配置管理**：创建、编辑、保存配置模板
- **批量操作**：一次配置多台设备
- **监控面板**：实时显示设备状态
- **日志查看**：查看所有操作记录

### ⚙️ 支持的厂商

- 华为 (Huawei) - S系列、CE系列
- 中兴 (ZTE) - ZXR系列
- 神州数码 (Dawning) - DCN系列
- 迈普 (Maipu) - MPE系列
- 其他标准Cisco/HP兼容设备

### 🔒 安全特性

- 密码AES-256加密存储
- 操作审计日志
- 支持TLS加密通信
- 会话超时自动锁定

### 📊 性能指标

- 支持批量配置100+台设备
- 单台配置平均耗时：30秒-2分钟
- 批量配置效率：提升10倍

### 📝 版本历史

#### v1.0.0 (2024年3月)
- 初版发布
- 支持4个主流厂商
- 完整的配置模板库
- 批量操作功能

### 📚 文档

- [用户手册](docs/user_manual.md)
- [快速开始](docs/QUICKSTART.md)
- [常见问题](FAQ.md)
- [故障排查](docs/troubleshooting.md)
- [配置指南](docs/configuration.md)

### 🤝 贡献

欢迎提交Issue和Pull Request！

- [贡献指南](CONTRIBUTING.md)

### 📄 许可证

本项目采用 MIT License - 详见 [LICENSE](LICENSE) 文件

### 💬 联系方式

- **微信公众号**：理想壹点时间
- **Email**：support@example.com
- **Issues**：[GitHub Issues](https://github.com/yourusername/netinit-pro/issues)

---

## English

### 📋 Features

A comprehensive network switch initialization and configuration tool supporting multiple vendors and protocols:

#### Core Features
- **Quick Initialization**: One-click initialization for new switches
- **Standardized Configuration**: Pre-configured templates for quick deployment
- **Multi-Vendor Support**: Huawei, ZTE, Dawning, Maipu, and more
- **Batch Operations**: Configure 100+ switches simultaneously
- **Configuration Templates**: Visual editor for custom templates
- **VLAN Management**: Automatic VLAN creation and configuration
- **Port Management**: Bulk port configuration
- **Verification**: Auto-detection of configuration issues
- **Configuration Backup**: Save and restore configurations
- **Data Import/Export**: Support for Excel and CSV formats

#### Advanced Features
- **Script Automation**: Write and execute custom scripts
- **Configuration Compare**: Compare configurations across devices
- **Audit Logging**: Detailed operation logging
- **Performance Monitoring**: Real-time monitoring
- **Alert Management**: Automatic anomaly alerts

### 🎯 Use Cases

- School network deployment
- Enterprise network setup
- ISP expansion and provisioning
- Network maintenance and recovery
- Capacity planning

### 💻 System Requirements

- **OS**: Windows 7+ / Linux / macOS
- **Python**: 3.8+ (development only)
- **Memory**: Minimum 512MB, recommended 2GB+
- **Network**: IPv4/IPv6 support

### 📦 Installation

#### Using Pre-built Executable (Recommended)
1. Download NetInit-Pro.exe
2. Run the installer
3. Launch the application

#### From Source Code
```bash
git clone https://github.com/yourusername/netinit-pro.git
cd netinit-pro
pip install -r requirements.txt
python sw.py
```

### 🚀 Quick Start

1. **Launch Application**
2. **Import Switch List** (CSV/Excel)
3. **Select Configuration Template**
4. **Apply Configuration**
5. **Verify and Backup**

### 🔒 Security

- AES-256 password encryption
- Operation audit logging
- TLS encrypted communication
- Session timeout protection

### 📝 License

MIT License - See [LICENSE](LICENSE) file

### 💬 Contact

- **WeChat Official Account**: 理想壹点时间
- **Email**: support@example.com
- **Issues**: [GitHub Issues](https://github.com/yourusername/netinit-pro/issues)

---

<div align="center">

Made with ❤️ by the Network Team

</div>
