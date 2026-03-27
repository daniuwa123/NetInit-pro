# 故障排查指南

## 连接问题

### 无法连接到设备

**诊断步骤：**

1. 检查网络连通性
   ```bash
   ping <device_ip>
   ```

2. 检查 SSH 端口
   ```bash
   telnet <device_ip> 22
   ```

3. 验证用户凭证

4. 增加连接超时（设置 → 网络 → 超时时间）

---

## 配置问题

### 配置命令执行失败

**可能原因：**
- 命令不适用于该厂商设备
- 权限不足
- 设备繁忙

**解决方案：**
1. 查看日志了解具体错误
2. 逐台测试而不是批量操作
3. 检查用户权限

---

## 性能问题

### 批量操作缓慢

**解决方案：**
1. 减少同时配置的设备数
2. 检查网络延迟
3. 关闭不必要的程序

---

## 日志分析

### 日志位置

```
Windows: C:\Users\<username>\AppData\Roaming\netinit\logs\
Linux: ~/.config/netinit/logs/
macOS: ~/Library/Application Support/netinit/logs/
```

### 常见错误信息

| 错误 | 原因 | 解决 |
|-----|------|------|
| Connection refused | 端口未开放 | 检查SSH服务 |
| Auth failed | 凭证错误 | 重新检查用户名密码 |
| Timeout | 网络慢 | 增加超时时间 |

---

需要帮助？查看 [FAQ](../FAQ.md) 或在微信公众号"理想壹点时间"提问。
