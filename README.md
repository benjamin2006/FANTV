# TV / IPTV 接口源@用清单

> 整理日期：2026-12-12
> 用途：把订阅地址直接复制到 TVBox / OK影视 / TiviMate / PotPlayer / VLC 等客户端使用。
> 说明：本仓库只收录公开的第三方配置与直播订阅链接，不存储任何视频文件；源的可用性、版权由对应发布方负责，失效属正常现象，换一条即可。

## 目录

- [一、TVBox 影视配置（点播源 JSON）](#一tvbox-影视配置点播源-json)
- [二、IPTV 直播源（M3U / TXT）](#二iptv-直播源m3u--txt)
- [三、EPG 节目单](#三epg-节目单)
- [四、客户端 App（开源壳）](#四客户端-app开源壳)
- [五、使用方法](#五使用方法)
- [六、失效处理与镜像](#六失效处理与镜像)

---

## 一、TVBox 影视配置（点播源 JSON）

在客户端「设置 → 配置地址 / 站点数据源」填入以下任一 JSON 地址，刷新即可。

| 名称 | 配置地址 | 备注 |
| --- | --- | --- |
| TV-Player 官方 | https://raw.githubusercontent.com/tv-player/TvBox/main/tvbox.json | 官方示例配置 |
| TV-Player 镜像 | https://ghproxy.com/https://raw.githubusercontent.com/tv-player/TvBox/main/tvbox.json | 上面直连失败时用 |
| FongMi CatVodSpider 配置 | https://raw.githubusercontent.com/FongMi/CatVodSpider/main/json/config.json | OK影视/FongMi 系 |
| Liu673cn Box | https://raw.githubusercontent.com/liu673cn/box/main/m.json | 大而全 |
| GaoTian 0828 | https://raw.githubusercontent.com/gaotianliuyun/gao/master/0828.json | FongMi 风格 |
| Dxawi tvbox | https://dxawi.github.io/tvbox/tvbox.json | GitHub Pages |
| Dxawi 0.json | https://dxawi.github.io/0/0.json | GitHub Pages |
| Xisohi Mao | https://raw.githubusercontent.com/xisohi/mao/main/tvbox.json | 猫源风格 |
| YuanHsing Meow | https://raw.githubusercontent.com/YuanHsing/freed/master/TVBox/meow.json | 猫源 |
| 刚刚.live 猫源 | http://刚刚.live/猫 | 短链 |
| 巧技接口 | http://cdn.qiaoji8.com/tvbox.json | 社区分享 |
| 王小二 | https://9280.kstore.vip/newwex.json | 社区分享 |
| 宝盒影视 | https://jihulab.com/ygbh1/box/-/raw/main/ys.json | 极狐 GitLab |
| 宝盒多仓 | https://jihulab.com/ygbh1/box/-/raw/main/dcang/dc2.json | 极狐 GitLab |
| 饭太硬 | http://www.饭太硬.top/tv | 社区分享 |
| 菜妮丝 | https://tvbox.cainisi.cf | 社区分享 |

> 社区源（非官方仓库）变动、失效较频繁，优先试用表格前 8 条 GitHub 源。

## 二、IPTV 直播源（M3U / TXT）

### 2.1 综合 / 全球公网

| 名称 | 订阅地址 | 格式 | 备注 |
| --- | --- | --- | --- |
| iptv-org 全球总表 | https://iptv-org.github.io/iptv/index.m3u | M3U | 全球公开频道，数量最大 |
| iptv-org 中国 | https://iptv-org.github.io/iptv/countries/cn.m3u | M3U | 中国频道 |
| FanMingMing Global | https://live.fanmingming.com/tv/m3u/global.m3u | M3U | 国内直连，全球频道 |
| YanG-1989 Gather | https://raw.githubusercontent.com/YanG-1989/m3u/main/Gather.m3u | M3U | 集合源，含部分 IPv6 |
| YueChan Live | https://raw.githubusercontent.com/YueChan/Live/main/IPTV.m3u | M3U | 纯 IPv6 为主 |
| 肥羊 IPTV 主表 | https://raw.githubusercontent.com/youshandefeiyang/IPTV/main/main/IPTV.m3u | M3U | 4K/8K 向 |
| 肥羊 百视通 | https://raw.githubusercontent.com/youshandefeiyang/IPTV/main/main/bestv.m3u | M3U | 百视通线路 |
| 肥羊 CQYX | https://raw.githubusercontent.com/youshandefeiyang/IPTV/main/main/cqyx.m3u | M3U | CQYX 线路 |
| yonsm 公网精选 | https://yonsm.github.io/IPTV/iptv.m3u8 | M3U8 | 含台标扫描，公网可访问 |
| yonsm TXT | https://yonsm.github.io/IPTV/lists.txt | TXT | 仅支持 TXT/CSV 的播放器用 |

### 2.2 国内 IPv6 / 运营商专网

> 以下多为 IPv6 或运营商组播源，需对应网络环境；组播一般要接光猫 IPTV 口或用 udpxy / rtp2httpd 转单播。

| 名称 | 订阅地址 | 格式 | 备注 |
| --- | --- | --- | --- |
| FanMingMing IPv6 | https://live.fanmingming.com/tv/m3u/ipv6.m3u | M3U | 纯 IPv6 |
| FanMingMing ITV | https://live.fanmingming.com/tv/m3u/itv.m3u | M3U | 运营商 IPTV |
| FanMingMing 索引 | https://live.fanmingming.com/tv/m3u/index.m3u | M3U | 频道索引 |
| whpsky chinatv | https://raw.githubusercontent.com/whpsky/iptv/main/chinatv.m3u | M3U | 纯 IPv6 |
| ZhangHongGuang IPv6 | https://raw.githubusercontent.com/zhanghongguang/zhanghongguang.github.io/main/IPV6_IPTV.m3u | M3U | 纯 IPv6 |
| Kimentanm aptv | https://raw.githubusercontent.com/Kimentanm/aptv/master/m3u/iptv.m3u | M3U | 部分 IPv6 |
| BigBigGrandG | https://raw.githubusercontent.com/BigBigGrandG/IPTV-URL/release/Gather.m3u | M3U | 部分 IPv6 |

### 2.3 广播电台

| 名称 | 订阅地址 | 格式 | 备注 |
| --- | --- | --- | --- |
| FanMingMing Radio | https://live.fanmingming.com/radio/m3u/index.m3u | M3U | 300+ 广播电台 |

### 2.4 TVBox 内置直播线路（可直接填进 TVBox 配置的 live 段）

| 名称 | 地址 | 格式 |
| --- | --- | --- |
| YuanHsing Freed live | https://raw.githubusercontent.com/YuanHsing/freed/master/TVBox/live.txt | TXT |
| GaoTian live | https://raw.githubusercontent.com/gaotianliuyun/gao/master/live.txt | TXT |
| GaoTian live 镜像 | https://mirror.ghproxy.com/https://raw.githubusercontent.com/gaotianliuyun/gao/master/live.txt | TXT |
| ZhangHong TVBOXZY live | https://raw.githubusercontent.com/zhanghong1983/TVBOXZY/main/tv/live.txt | TXT |
| Liu673cn live | https://raw.githubusercontent.com/liu673cn/box/main/live.txt | TXT |
| FongMi live.json | https://raw.githubusercontent.com/FongMi/CatVodSpider/main/json/live.json | JSON |
| Rihou live | http://rihou.vip:81/tv/tv.txt | TXT |
| Jundie live | http://home.jundie.top:81/top/tvzb.txt | TXT |

## 三、EPG 节目单

| 名称 | 地址 | 备注 |
| --- | --- | --- |
| FanMingMing EPG | https://live.fanmingming.com/e.xml | XMLTV |
| 51zmt EPG | http://epg.51zmt.top:8000/e.xml | XMLTV |
| 112114 EPG | https://epg.112114.xyz/pp.xml | XMLTV |

## 四、客户端 App（开源壳）

客户端本身不含资源，装上后再填上面的配置地址。

| 客户端 | 项目地址 | 特点 |
| --- | --- | --- |
| FongMi / OK影视 | https://github.com/FongMi/TV | 直播多线路、自动换源、倍速、投屏 |
| FongMi Release | https://github.com/FongMi/Release | 编译好的 APK 发布页 |
| TVBoxOSC | https://github.com/o0HalfLife0o/TVBoxOSC | 直播回放 |
| takagen99 Box | https://github.com/takagen99/Box | 界面美观、直播回放 |
| q215613905 TVBoxOS | https://github.com/q215613905/TVBoxOS | 经典 TVBox 壳 |
| 猫影视 CatVodOpen | https://github.com/catvod/CatVodOpen | 界面简洁、多平台 |
| 手机竖屏版 | https://github.com/XiaoRanLiu3119/TVBoxOS-Mobile | 手机竖屏 |

## 五、使用方法

### TVBox / OK影视
1. 安装上表任一客户端。
2. 进入「设置 → 配置地址 / 站点数据源」。
3. 复制第一节任一 JSON 地址粘贴进去，确定后返回首页刷新。
4. 直播线路一般随配置自动带入；若没有，再把第 2.4 节的 live.txt 地址填到直播源位置。

### 纯 IPTV 播放器（TiviMate / PotPlayer / VLC / AerialTV 等）
1. 复制第 2.1 / 2.2 节任一 m3u 地址。
2. 在播放器「添加播放列表 / 订阅链接」处粘贴。
3. IPv6 源打不开时，确认当前网络是否支持 IPv6。

## 六、失效处理与镜像

- GitHub raw 直连慢或失败时，在原地址前加镜像前缀：
  - `https://mirror.ghproxy.com/`
  - `https://ghproxy.com/`
  - `https://raw.kkgithub.com/`（把 raw.githubusercontent.com 替换为 raw.kkgithub.com）
- 单条源失效：换同分类下另一条；不要在一条失效源上反复重试。
- 组播源在普通宽带上打不开属正常，不是源的问题。
- 源会随时间变动，建议隔几个月回来对照本清单更新一次。
