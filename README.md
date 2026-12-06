# bracelet · 手串 虎眼玉石手饰

一个纯静态的单页小网店，用于展示手串、编绳与黄铜/银小五金配件。
无需构建工具，**push 即上线**，可直接托管在 GitHub Pages。

## 文件结构

```
index.html      首页（单文件，样式与交互全部内联）
404.html        自定义 404 页
assets/         商品图（已压缩，单张约 60–200KB）
.nojekyll       关闭 Jekyll 处理，加快部署、避免下划线文件被忽略
```

## 本地预览

直接双击 `index.html` 即可。或在目录内起一个静态服务：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 上线（GitHub Pages）

1. 把本目录全部文件推到仓库的 `main` 分支根目录。
2. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，
   分支 `main`、目录 `/ (root)`，Save。
3. 等 1–2 分钟，访问 `https://huolongguo1688.github.io/bracelet/`。

### 绑定自己的域名

1. Pages 页面 Custom domain 填 `shop.你的域名.com`，Save（会生成 CNAME 文件，不要删）。
2. Cloudflare → DNS 添加记录：
   - 子域名：`CNAME  shop  huolongguo1688.github.io`（先设为 DNS only 灰云，证书签发后可改橙云）
   - 根域名：`A @ 185.199.108.153 / .109.153 / .110.153 / .111.153`
3. 回到 Pages 勾选 `Enforce HTTPS`。

## 改成自己的内容

- 商品：`index.html` 里 `const PRODUCTS = [...]`，改名称、价格、材质、`spec`、`img`。
- 图片：替换 `assets/` 里的同名文件即可，不用改代码；建议宽度 1200px、单张 200KB 以内。
- 文案：首屏标题、`关于` 段落、微信与发货说明都在 HTML 里直接改。
- 联系方式：搜 `sushengji_01`，换成你的微信号。

## 说明

本站为静态展示站，没有后端、数据库与在线支付。
下单通过「咨询清单 → 复制 → 微信沟通」完成；如需在线收款，
可接 Stripe 支付链接、Snipcart，或直接放平台店铺链接。

商品图与价格为示例，上线前请替换为实物图与真实售价，
并按当地法规完成经营主体与商品信息公示。
