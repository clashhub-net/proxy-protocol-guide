# 代理协议完全指南

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/proxy-protocol-guide.svg?style=flat-square)](https://github.com/clashhub-net/proxy-protocol-guide/stargazers)

> 代理协议完全指南 - Shadowsocks、V2Ray、Trojan、Hysteria 协议详解与配置教程
> 
> 从原理到实践的完整指南

**中文** | **[English](README_EN.md)**

---

## 目录

- [协议对比](#协议对比)
- [Shadowsocks](#shadowsocks)
- [V2Ray/VMess](#v2rayvmess)
- [Trojan](#trojan)
- [Hysteria](#hysteria)
- [协议选择建议](#协议选择建议)

---

## 协议对比

| 协议 | 特点 | 安全性 | 速度 | 推荐度 |
|------|------|--------|------|--------|
| **Shadowsocks** | 经典协议 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **V2Ray/VMess** | 功能强大 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Trojan** | 伪装HTTPS | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Hysteria** | 基于QUIC | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## Shadowsocks

### 原理

Shadowsocks 是一种加密代理协议，通过加密流量来保护数据传输。

### 服务端配置

```json
{
    "server": "0.0.0.0",
    "server_port": 8388,
    "password": "your_password",
    "timeout": 300,
    "method": "aes-256-gcm",
    "fast_open": true,
    "nameserver": "8.8.8.8",
    "mode": "tcp_and_udp"
}
```

### 客户端配置

```json
{
    "server": "your_server_ip",
    "server_port": 8388,
    "password": "your_password",
    "method": "aes-256-gcm"
}
```

### 推荐加密方式

| 加密方式 | 安全性 | 速度 |
|----------|--------|------|
| aes-256-gcm | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| aes-128-gcm | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| chacha20-ietf-poly1305 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## V2Ray/VMess

### 原理

V2Ray 是一个功能强大的代理平台，支持多种协议和传输方式。

### 服务端配置

```json
{
  "inbounds": [{
    "port": 443,
    "protocol": "vmess",
    "settings": {
      "clients": [{
        "id": "uuid-here",
        "alterId": 0
      }]
    },
    "streamSettings": {
      "network": "ws",
      "wsSettings": {
        "path": "/path"
      },
      "security": "tls",
      "tlsSettings": {
        "certificates": [{
          "certificateFile": "/path/to/cert.pem",
          "keyFile": "/path/to/key.pem"
        }]
      }
    }
  }]
}
```

### 传输方式

| 传输 | 特点 | 适用场景 |
|------|------|----------|
| TCP | 原生协议 | 稳定网络 |
| WebSocket | 伪装HTTP | 穿透防火墙 |
| HTTP/2 | 高效传输 | CDN支持 |
| gRPC | 高性能 | 现代网络 |

---

## Trojan

### 原理

Trojan 伪装成 HTTPS 流量，难以被检测。

### 服务端配置

```json
{
    "run_type": "server",
    "local_addr": "0.0.0.0",
    "local_port": 443,
    "remote_addr": "127.0.0.1",
    "remote_port": 80,
    "password": ["your_password"],
    "ssl": {
        "cert": "/path/to/cert.pem",
        "key": "/path/to/key.pem"
    }
}
```

### 特点

- ✅ 完全伪装成 HTTPS
- ✅ 难以被检测
- ✅ 支持多用户
- ✅ 性能优秀

---

## Hysteria

### 原理

Hysteria 基于_QUIC 协议，提供高速稳定的传输。

### 服务端配置

```yaml
listen: :443

tls:
  cert: /path/to/cert.pem
  key: /path/to/key.pem

auth:
  type: password
  password: your_password

masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com
    rewriteHost: true
```

### 特点

- ✅ 基于 QUIC 协议
- ✅ 高速传输
- ✅ 低延迟
- ✅ 抗丢包

---

## 协议选择建议

| 场景 | 推荐协议 | 原因 |
|------|----------|------|
| 日常使用 | Trojan/V2Ray | 稳定可靠 |
| 游戏 | Hysteria | 低延迟 |
| 高安全需求 | V2Ray+WebSocket+TLS | 难以检测 |
| 简单部署 | Shadowsocks | 配置简单 |

---

## 推荐机场

| 机场 | 特点 | 价格 | 链接 |
|------|------|------|------|
| **ClashVIP** | 高性价比 | ¥15/月起 | [官网](https://clashvip.net) |
| **ClashHub** | 专线优化 | ¥20/月起 | [官网](https://clashhub.net) |
| **机场导航** | 多机场对比 | 免费 | [导航](https://nav.clashvip.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a>
</p>