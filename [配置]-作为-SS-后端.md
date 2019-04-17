# 作为 普通SS 配置
## 节点配置

添加一个节点

节点类型为 Shadowsocks 或 Shadowsocks 中转。

单端口多用户启用 -> 修改为 -> **只启用普通端口**。

## 支持的加密方式

- aes-256-cfb
- aes-128-cfb
- chacha20
- chacha20-ietf
- aes-256-gcm
- aes-128-gcm
- chacha20-poly1305 或称 chacha20-ietf-poly1305
- xchacha20-ietf-poly1305

# 作为 SS + WS(tls) 配置，单端口
## 节点配置

添加一个节点

节点类型为 Shadowsocks - V2Ray-Plugin

节点地址写法：

```
// ws
xxx.com(非cf);端口;;ws;;path=/v2ray|server=xxxx(用这个重写请求地址可以), 暂时不支持通过地址栏自定义host，可以通过config.php来修改

// ws + tls
xxx.com(非cf);端口;;ws;tls;path=/v2ray|server=xxxx(用这个重写请求地址可以)
```

## 支持的加密方式

- aes-256-gcm
- aes-128-gcm
- chacha20-poly1305 或称 chacha20-ietf-poly1305
- xchacha20-ietf-poly1305


