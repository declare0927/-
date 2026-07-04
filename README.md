# 今天吃什么

Vite + React + TypeScript 本地首版。页面先做成一个可用的饭点决策台：吃饭/奶茶双模式、场景筛选、预算筛选、随机推荐、饭点候选、奶茶品牌池搜索。

## 本地运行

```bash
pnpm install
pnpm dev
```

构建检查：

```bash
pnpm build
```

## 首版方案

- 首页即工具页，不做营销落地页。
- 第一屏分为推荐结果和决策台，支持随机切换。
- 饭点数据先内置在前端，后续可替换成本地 JSON、接口或用户自定义菜单。
- 奶茶品牌池先覆盖中国高知名度品牌，支持搜索和点选成为当前推荐。
- 后续可以加入地理位置、外卖平台链接、口味黑名单、历史记录和多人投票。

## 奶茶品牌池

已内置品牌：蜜雪冰城、霸王茶姬、喜茶、奈雪的茶、古茗、茶百道、沪上阿姨、书亦烧仙草、茶颜悦色、一点点、CoCo都可、益禾堂、7分甜、快乐柠檬、乐乐茶、茉莉奶白。

资料参考方向：上市公司/招股资料、品牌公开介绍、百科和行业报道交叉整理。截至 2026-07-04，这份池子适合做产品原型，不建议直接当作精确市场排名。

参考链接：

- [Mixue Ice Cream & Tea](https://en.wikipedia.org/wiki/Mixue_Ice_Cream_%26_Tea)
- [Chagee](https://en.wikipedia.org/wiki/Chagee)
- [Heytea](https://en.wikipedia.org/wiki/Heytea)
- [Naisnow / 奈雪的茶](https://en.wikipedia.org/wiki/Nayuki)
- [ChaPanda / 茶百道](https://en.wikipedia.org/wiki/ChaPanda)
- [Auntea Jenny / 沪上阿姨](https://en.wikipedia.org/wiki/Auntea_Jenny)
- [Modern China Tea Shop / 茶颜悦色](https://en.wikipedia.org/wiki/Sexy_Tea)
- [CoCo Fresh Tea & Juice](https://en.wikipedia.org/wiki/CoCo_Fresh_Tea_%26_Juice)
