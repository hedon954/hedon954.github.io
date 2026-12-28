请参考以下技术方案为我的个人博客构建一个低成本、防恶意刷量的 Cloudflare R2 图床

我希望你**自主完成整个图床的部署与迁移工作**，而不是仅仅提供教程、代码片段或操作建议。

请尽可能使用本地 CLI、官方 API、浏览器自动化等能力完成实际操作。除登录验证、授权、付费确认和高风险变更之外，不要把可以自动完成的操作交给我。

请先检查当前环境和已有配置，然后制定执行计划，逐步实施、验证，直至完成整个任务。

## **一、最终部署方案**

技术栈：

| 组件     | 方案                          |
| -------- | ----------------------------- |
| 博客     | GitHub Pages                  |
| 域名     | `hedon.top`，继续在阿里云注册 |
| DNS      | Cloudflare                    |
| 图床     | Cloudflare R2 Standard        |
| 图片域名 | `img.hedon.top`               |
| 图片访问 | Workers Free + 缓存           |
| 图片上传 | Typora → PicGo → R2           |

下面按顺序配置。

## **二、配置 Cloudflare 和 R2**

1. **将 hedon.top 接入 Cloudflare**

   在 [Cloudflare 控制台](https://dash.cloudflare.com/?utm_source=chatgpt.com) 添加 `hedon.top`，选择 Free 套餐。

   Cloudflare 会提供两个 Nameserver。在阿里云域名控制台，将原先的 DNS 服务器修改为 Cloudflare 提供的地址。

   修改前，务必确认 Cloudflare 已导入 GitHub Pages 对应的 A/CNAME 记录以及其他正在使用的 DNS 记录，避免博客中断。

   域名注册商仍然是阿里云。

2. **创建 R2 Bucket**

   进入 Cloudflare → R2 Object Storage → Create Bucket。使用如下配置：

   | 选项                   | 值             |
   | ---------------------- | -------------- |
   | Bucket Name            | `hedon-images` |
   | Storage Class          | Standard       |
   | Location               | Automatic      |
   | Public Development URL | Disabled       |
   | Public Custom Domain   | 不配置         |

   注意：这里**不要把** `img.hedon.top` **直接绑定到 R2 Bucket**，否则会绕过 Worker 的限额保护。R2 Bucket 默认是私有的，我们保持这个状态。

## **三、创建 Worker**

在本地创建一个项目。

```shell
mkdir hedon-image-worker
cd hedon-image-worker

npm init -y
npm install -D wrangler@latest

npx wrangler login
mkdir src
```

创建 `wrangler.jsonc`：

```json
{
  "name": "hedon-image",
  "main": "src/index.js",
  "compatibility_date": "2026-11-16",
  "workers_dev": false,
  "routes": [
    {
      "pattern": "img.hedon.top",
      "custom_domain": true
    }
  ],
  "r2_buckets": [
    {
      "binding": "IMAGES",
      "bucket_name": "hedon-images"
    }
  ],
  "cache": {
    "enabled": true
  }
}
```

这里有三个关键配置：

- `r2_buckets`：让 Worker 无需暴露 S3 密钥，就能访问私有 Bucket。
- `custom_domain`：Cloudflare 自动为 Worker 配置 `img.hedon.top` 的 DNS 和证书。
- `cache.enabled`：开启 Cloudflare Workers Cache，在执行 Worker 之前检查缓存，减少 R2 读取和首屏延迟。

新版 Workers Cache 支持多级缓存和同一缓存键的并发请求合并，特别适合静态图片。需要 Wrangler 4.69.0 或更高版本。

接下来创建 `src/index.js`：

```js
export default {
  async fetch(request, env) {
    if (!["GET", "HEAD"].includes(request.method)) {
      return new Response("Method Not Allowed", {
        status: 405,
        headers: { "Cache-Control": "no-store" }
      });
    }

    const url = new URL(request.url);

    let key;
    try {
      key = decodeURIComponent(url.pathname.slice(1));
    } catch {
      return new Response("Bad Request", { status: 400 });
    }

    if (!key || key.endsWith("/") || key.includes("\0")) {
      return new Response("Not Found", {
        status: 404,
        headers: { "Cache-Control": "no-store" }
      });
    }

    // 每次调用最多执行一次 R2 读取
    const object = await env.IMAGES.get(key);

    if (!object) {
      return new Response("Not Found", {
        status: 404,
        headers: { "Cache-Control": "no-store" }
      });
    }

    const headers = new Headers();
    object.writeHttpMetadata(headers);
    headers.set("ETag", object.httpEtag);
    headers.set(
      "Cache-Control",
      "public, max-age=86400, s-maxage=604800"
    );
    headers.set("X-Content-Type-Options", "nosniff");

    return new Response(
      request.method === "HEAD" ? null : object.body,
      { status: 200, headers }
    );
  }
};
```

这段代码没有额外调用其他付费服务，也没有将图片完整加载到 Worker 内存，而是直接以流的形式返回。

缓存策略是：

- 浏览器缓存：1 天。
- Cloudflare 边缘缓存：7 天。
- 每个未命中的图片请求：最多一次 `R2.get()`。

对于长期不修改的博客图片，7 天是合理的缓存时间。如果你会直接覆盖同名图片，需考虑缓存失效问题，最好使用带版本或哈希的文件名。

执行：

```shell
npx wrangler deploy
```

部署后，Cloudflare 会将 `img.hedon.top` 指向这个 Worker。你不需要手动再添加同名 CNAME。

## **四、配置免费额度保护**

进入 Cloudflare → Workers & Pages，确认使用的是 **Workers Free**，不要升级到 Paid。

Workers Free 当前每天有 100,000 次请求额度，超过后会返回 1027 错误。若使用 Routes 而不是本方案的 Custom Domain，务必选择 Fail closed，不能选择 Fail open。

理论上的公开读取次数上界（按 31 天计算）**310 万**，最多 R2 读取次数 **1,000 万**。

为了进一步避免攻击者使用随机查询参数制造大量缓存未命中，你还可以在 Cloudflare WAF 中添加针对 `img.hedon.top` 的规则，阻止带不必要查询参数的图片请求。

## **五、配置 PicGo + Typora**

进入 Cloudflare R2 → Manage API Tokens，创建一个只允许操作 `hedon-images` 的 Object Read & Write Token。

在 PicGo 的 S3 插件中配置：

| 字段              | 内容                                            |
| ----------------- | ----------------------------------------------- |
| Bucket            | `hedon-images`                                  |
| Region            | `auto`                                          |
| Endpoint          | `https://<ACCOUNT_ID>.r2.cloudflarestorage.com` |
| Access Key ID     | R2 提供的 Access Key ID                         |
| Secret Access Key | R2 提供的 Secret Access Key                     |
| 自定义图片域名    | `https://img.hedon.top`                         |
| 路径风格          | Path-style（插件支持时）                        |

注意 Secret Access Key 只保存在你自己的电脑上，不要写进博客仓库或 Worker 代码。

Typora 保持原配置：`Upload Image → PicGo(app)`。

完成后，先用 PicGo 上传一张测试图片，例如 `test.png`，然后访问：

```
https://img.hedon.top/test.png
```

实际路径以 PicGo 返回的对象 Key 为准。

可以使用以下命令测试：

```shell
curl -I https://img.hedon.top/test.png
```

确认返回 `200`，并检查 `Content-Type`、`Cache-Control`。连续请求后，也可以观察响应中的 `CF-Cache-Status` 是否出现 `HIT`。

## **六、迁移之前的 OSS 图片**

最后一步再迁移历史图片。

我建议使用 rclone，分别配置阿里云 OSS 和 Cloudflare R2 两个 Remote，然后使用 `rclone copy` 将对象迁移过去，保持原有目录及文件名。Cloudflare 官方提供了 R2 的 rclone 配置说明。

迁移过程遵循三个原则：先复制、再验证、最后批量修改 Markdown 的图片域名。不要立即删除 OSS 里的旧图，确认所有历史博文都正常显示后再关闭旧图床。

## **七、最终验收清单**

- [ ] hedon.top 在切换 Cloudflare DNS 后仍能正常访问
- [ ] R2 使用 Standard，且没有公开访问入口
- [ ] Worker 使用 Free 套餐，并且唯一公开图片域名指向 Worker
- [ ] Worker 的 R2 Binding、缓存和图片 Content-Type 正确
- [ ] PicGo 上传图片成功，Typora 自动替换 Markdown 链接
- [ ] 已设置 R2 用量和账单告警
- [ ] 迁移旧图后抽查历史文章，并保留 OSS 备份