# 第三方聚合/转载站点（已验证可用）

> 以下站点经实测可绕过目标网站的反爬机制，获取热榜/排行榜数据。
> 更新日期：2026-05-21

## 通用聚合

| 站点 | URL | 覆盖范围 | 备注 |
|------|-----|---------|------|
| 今日热榜 (tophub) | https://tophub.today | 知乎、微博、百度、微信、抖音、淘宝热卖等 100+ 平台 | 最全聚合站。知乎热榜：/n/mproPpoq6O。需完整浏览器 headers 访问（curl不带headers只返回188字节壳） |
| ReadEP | https://readep.com/zhihu | 知乎热榜 | 纯文本热榜，更新时间标注清晰 |
| rebang.today | https://rebang.today | 知乎、微博、百度等多平台 | 有直接链接到原文 |

## 按平台

### 知乎
- https://tophub.today/n/mproPpoq6O — TOP50，带原文链接和万级热度
- https://readep.com/zhihu — TOP20+，带万级热度
- https://rebang.today?tab=zhihu — 热榜聚合

### 淘宝/天猫热卖
- https://tophub.today — 首页购物板块，有商品名/品牌/券后价
- tophub 的商品链接是动态加载的，curl 拿不到具体商品页 URL，只能用 web_extract 提取文本摘要

### 新浪博客
- 无有效第三方聚合。排行榜页面（/lm/rank/）可直接 curl+完整headers 访问，但编码乱码。从页面提取文章 URL 后逐个抓取单篇。

### 微博游戏领域价值榜
- https://games.sina.com.cn/zt_d/g/yxhr — 旧版专题
- 最新月度榜单发布在 https://www.sina.cn/news/ 搜索"微博游戏领域价值榜"
