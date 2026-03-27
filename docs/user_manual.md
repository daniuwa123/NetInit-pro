# 用户手册

## 目录

1. [系统要求](#系统要求)
2. [安装步骤](#安装步骤)
3. [首次配置](#首次配置)
4. [基本操作](#基本操作)
5. [高级功能](#高级功能)

---

## 系统要求

### 硬件要求

| 配置项 | 最低配置 | 推荐配置 |
|-------|--------|--------|
| 处理器 | Intel Pentium 4 | Intel Core i5 |
| 内存 | 512 MB | 2 GB |
| 磁盘 | 200 MB | 1 GB |
| 网络 | 百兆网络 | 千兆网络 |

### 软件要求

| 项目 | 版本 |
|-----|------|
| Windows | 7 SP1 及以上 |
| Linux | Ubuntu 16.04 / CentOS 7 及以上 |
| macOS | 10.12 及以上 |

---

## 安装步骤

### Windows 安装

1. 下载 `NetInit-Pro-1.0.0.exe`
2. 双击运行安装程序
3. 按照向导完成安装
4. 安装完成后自动启动

### Linux 安装

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3.8 python3-pip
pip3 install PyQt6 paramiko

git clone https://github.com/yourusername/netinit-pro.git
cd netinit-pro
python3 sw.py
```

### macOS 安装

```bash
# 使用 Homebrew
brew install python@3.8
pip3 install PyQt6 paramiko

git clone https://github.com/yourusername/netinit-pro.git
cd netinit-pro
python3 sw.py
```

---

## 首次配置

### 初始化步骤

1. 启动应用
2. 设置管理员密码
3. 配置网络参数
4. 完成初始化

---

## 基本操作

### 导入设备

1. **文件** → **导入设备**
2. 选择 CSV 或 Excel 文件
3. 确认导入

**CSV 格式：**
```csv
IP,Name,Username,Password,Vendor
192.168.1.1,交换机1,admin,password,Huawei
```

### 批量配置

1. 在设备列表中选择目标设备
2. 点击 **"批量配置"**
3. 选择配置模板
4. 点击 **"应用配置"**
5. 等待完成

### 验证配置

配置完成后，应用会自动：
1. 连接到设备
2. 验证配置是否生效
3. 显示验证结果

---

## 高级功能

### 自定义配置模板

1. **配置管理** → **新建模板**
2. 编写配置内容
3. 保存模板
4. 可在批量操作中使用

### VLAN 自动化

1. **配置管理** → **VLAN 配置**
2. 输入 VLAN 参数
3. 选择目标设备
4. 点击 **"应用"**

### 导出配置

支持导出格式：
- CSV（设备列表）
- Excel（详细信息）
- JSON（完整备份）

---

更多详见其他文档或微信公众号"理想壹点时间"。
