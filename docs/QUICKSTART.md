# NetInit Pro - 快速开始指南

## ⚡ 3 分钟快速入门

### 步骤 1：启动应用（1分钟）

1. 下载并安装 NetInit Pro
2. 启动应用
3. 完成初始化配置

### 步骤 2：导入交换机列表（1分钟）

**方式一：导入文件**
1. 文件 → 导入
2. 选择 CSV 或 Excel 文件
3. 确认导入

**CSV 文件格式：**
```csv
IP,Name,Username,Password,Vendor
192.168.1.1,核心交换机,admin,admin123,Huawei
192.168.1.2,接入交换机,admin,admin123,ZTE
```

**方式二：手动添加**
1. 点击"添加设备"
2. 输入设备信息
3. 保存

### 步骤 3：选择配置模板（1分钟）

1. 配置管理 → 模板库
2. 选择适用的模板：
   - "学校标准配置"
   - "企业网络配置"
   - "运营商标准配置"
   - 或自定义模板

3. 点击"预览"查看配置内容

### 步骤 4：批量配置（1分钟）

1. 在设备列表中选择目标设备（可多选）
2. 点击"批量配置"
3. 选择模板
4. 点击"应用配置"
5. 等待配置完成

## 常见命令参考

### 华为交换机

```bash
# 基本配置
display version
display system-information

# VLAN配置
display vlan all
vlan 100
name Management

# 接口配置
interface GigabitEthernet 1/0/1
port link-type access
port access vlan 100
```

### 中兴交换机

```bash
# 基本配置
show version
show system-information

# VLAN配置
show vlan all
vlan 100
name Management

# 接口配置
interface gigabit 1/0/1
switchport mode access
switchport access vlan 100
```

## 常见问题快速排查

| 问题 | 解决方案 |
|-----|--------|
| 无法连接设备 | 检查网络、SSH服务、凭证 |
| 配置失败 | 查看日志，检查命令是否适用 |
| 超时 | 增加超时时间，检查网络延迟 |
| 权限不足 | 使用管理员账户重试 |

## 快速参考卡

### 快捷键

| 快捷键 | 功能 |
|-------|------|
| Ctrl+I | 导入设备 |
| Ctrl+E | 导出配置 |
| Ctrl+S | 保存 |
| Ctrl+F | 搜索 |
| F5 | 刷新 |

### 默认凭证

| 厂商 | 用户名 | 密码 |
|-----|-------|------|
| 华为 | admin | admin |
| 中兴 | admin | admin |
| 神州数码 | admin | admin |
| 迈普 | admin | admin |

## 下一步

- 📖 阅读 [用户手册](user_manual.md)
- 🔧 查看 [配置指南](configuration.md)
- 🐛 遇到问题？[故障排查](troubleshooting.md)
- ❓ 有疑问？[常见问题](../FAQ.md)

---

**准备好了吗？现在就开始配置你的第一台交换机吧！** 🚀
