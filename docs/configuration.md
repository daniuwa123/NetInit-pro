# 配置指南

## 配置文件位置

### Windows
```
C:\Users\<username>\AppData\Roaming\netinit\config.json
```

### Linux
```
~/.config/netinit/config.json
```

### macOS
```
~/Library/Application Support/netinit/config.json
```

---

## 网络配置

### SSH 配置

```json
{
  "network": {
    "ssh": {
      "port": 22,
      "timeout": 30,
      "encoding": "utf-8"
    }
  }
}
```

### 代理配置

```json
{
  "network": {
    "proxy": {
      "enable": false,
      "type": "socks5",
      "host": "proxy.example.com",
      "port": 1080
    }
  }
}
```

---

## 备份配置

### 启用自动备份

```json
{
  "backup": {
    "auto_backup": true,
    "backup_interval": 86400,
    "max_backups": 30
  }
}
```

---

## 性能调优

### 大规模部署

```json
{
  "performance": {
    "max_concurrent_connections": 20,
    "batch_size": 50,
    "timeout": 60
  }
}
```

---

## 更多配置

详见应用内的设置菜单。
