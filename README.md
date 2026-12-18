# 站点源码 / Site source

《骰子王国 · Dice Kingdom》的公开站点：**隐私政策**、**支持页**与**营销页**。App Store Connect 里填的就是这里部署出来的地址。

```
index.html          营销页（首页，含截图与隐私摘要）
privacy-policy.html 隐私政策（中英）
support.html        支持与常见问题（中英）
style.css           墨黑 + 骨白 + 黄铜的样式，暗色 / 亮色自适应
images/             首页与审核用的截图
.nojekyll           让 GitHub Pages 原样发布 HTML
```

## 发布

```bash
cd Docs/AppStore/site
git add -A && git commit -m "更新站点内容"
git push origin main          # GitHub Pages 约 1 分钟内生效
```

线上地址（仓库 `hgm778899/dicekingdom-site`）：

- 营销页：https://hgm778899.github.io/dicekingdom-site/
- 隐私政策：https://hgm778899.github.io/dicekingdom-site/privacy-policy.html
- 支持页：https://hgm778899.github.io/dicekingdom-site/support.html

## 约定

- 三个页面都必须保留**中英双语**，与 App 内 100% 纯净双语的要求一致。
- 隐私政策内容要与 `Docs/AppStore/privacy-policy.md` 保持一致（App 内实际行为为准）。
- 支持页里的联系方式目前是 `953133774@qq.com`，若更换邮箱，ASC 的「反馈电子邮件」「App 审核信息 → 联系信息」也要同步改。
- 首页截图用 `Screenshots/` 里的原图压到宽 700px 的 JPEG；新增页面素材请先 `sips -Z 700 xxx.png --out images/xxx.jpg -s format jpeg -s formatOptions 80`。
