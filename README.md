# 网站门户

Jekyll 发布分支为 `master`。首选链接 https://dustincys.github.io/；中文博客由独立的 [cn](https://github.com/dustincys/cn) 仓库发布到 `/cn/`。

门户保留首页、404、`media/css/home.css`、`fontmin/` 字体、favicon、隐私说明、公钥和站长验证文件。博客的 CSS/JS 由 `/cn/media/` 与 `/cn/assets/` 提供；门户的两份字体和 favicon 仍供博客共用。

使用 Ruby 3.3：

```sh
bundle install
bundle exec jekyll build --safe
bundle exec jekyll serve --host 127.0.0.1
```

**部署前置条件：先合并中文站的资源迁移并确认其 Pages 构建成功，再删除门户中的旧博客资源。** 未完成中文站迁移时不要合并本仓库的清理变更，否则旧博客仍引用 `/media/css/cnstyle.css`。

`CNAME` 和 Pages 的当前自定义域名绑定保留。首页链接优先指向 `dustincys.github.io/cn/`；GitHub Pages 当前仍可能重定向到自定义域名。以后如切回默认域名，应同步处理 Pages 的 Custom domain、`CNAME` 及旧域名的访问方案；不要修改 `media.yanshuo.site` 图片代理。

`/slide/` 及其两个旧幻灯片入口仅作为兼容跳转；实际仓库是 `slides`，首选地址为 `https://dustincys.github.io/slides/`。跳转脚本保留查询参数和幻灯片页码 hash。
