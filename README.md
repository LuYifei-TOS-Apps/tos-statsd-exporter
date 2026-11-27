# StatsD Exporter for TOS

StatsD Exporter receives StatsD events and aggregates them as Prometheus metrics. Install the package for your NAS architecture on TOS 7 with Docker Engine.

Send StatsD data to `127.0.0.1:19236` over UDP or TCP from the NAS. Prometheus can scrape the HTTP endpoint at `http://127.0.0.1:19235/metrics`. With netcat installed, try these sample events from the NAS terminal.

```sh
printf 'tos_example_udp_total:3|c\n' | nc -u -w 1 127.0.0.1 19236
printf 'tos_example_tcp_total:5|c\n' | nc -w 1 127.0.0.1 19236
curl -fsS http://127.0.0.1:19235/metrics | grep '^tos_example_'
```

All three listeners bind to NAS loopback. Use a trusted private network for remote StatsD senders, and restrict access to the HTTP endpoint when integrating remote scrapers. The exporter keeps current metrics in memory. Restarting it resets those values, and a separate Prometheus instance can retain history.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机向 `127.0.0.1:19236` 发送 UDP 或 TCP StatsD 事件，通过 `http://127.0.0.1:19235/metrics` 查看聚合指标。

三个监听都绑定 NAS 本机回环地址。远程上报请使用受信任的私有网络，跨设备抓取时请限制 HTTP 接口访问。导出器在内存中聚合指标，重启会清空当前值，历史数据由接入的 Prometheus 保存。

[Upstream usage / 上游使用说明](https://github.com/prometheus/statsd_exporter/tree/v0.31.0) · [Upstream license / 上游许可证](https://github.com/prometheus/statsd_exporter/blob/v0.31.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
