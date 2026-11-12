# PS Portal 旁路由联网助手

Portal Local Proxy 是运行在 OpenWrt 旁路由上的独立 HTTP / HTTPS CONNECT 代理。它只转发客户端明确发给它的请求，不接管 UDP、不解密 TLS、不修改全家网关。

- [安装与配置](Install)
- [故障排查](Troubleshooting)
- [安全与兼容范围](Security)

维护者在实际串流中观察到 1–5 ms 的延迟读数；没有同条件对照，不能把该结果归因于代理，也不保证其他环境复现。
