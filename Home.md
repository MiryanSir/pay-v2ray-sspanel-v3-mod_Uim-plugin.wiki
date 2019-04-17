Welcome to the v2ray-sspanel-v3-mod_Uim-plugin wiki!

## 项目状态

支持 [ss-panel-v3-mod_Uim](https://github.com/NimaQu/ss-panel-v3-mod_Uim)，使用 WEBAPI 或 数据库连接。

亦支持 [SSRPanel](https://github.com/ssrpanel/SSRPanel)，使用数据库连接。

**作为 ss-panel-v3-mod 后端目前支持：**

- 限速
- 流量记录
- 在线人数
- 节点负载
- 流量中转
- 在线 IP 上报
- 服务器是否在线
- 后端根据前端的设定自动调用 API 增加用户。

## 使用重点

1. 后端端口设置为 0 或为空，才会监听本地，不再是 443。
2. 后端支持中转，但必须使用我自己维护的 [ss-panel-v3-mod_Uim](https://github.com/MiryanSir/ss-panel-v3-mod_Uim)。

## 安装使用

安装前请注意先行查看 [作为 SS 后端](https://github.com/MiryanSir/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B配置%5D-作为-SS-后端) 或 [作为 V2Ray 后端](https://github.com/MiryanSir/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B配置%5D-作为-V2Ray-后端) 使用，在前端面板添加好节点之后再进行后端的安装。

[[推荐] docker-compose 安装后端](https://github.com/MiryanSir/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/docker-%E5%AE%89%E8%A3%85%E5%90%8E%E7%AB%AF%EF%BC%88%E4%BA%8C%E9%80%89%E4%B8%80%E6%8E%A8%E8%8D%90docker%EF%BC%89)

[普通安装后端](https://github.com/MiryanSir/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/普通安装后端)