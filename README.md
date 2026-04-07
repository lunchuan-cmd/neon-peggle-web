# neon-peggle-web

这是一个可静态部署的 H5 版本，手机浏览器可直接打开游玩。

## 文件
- `index.html` 游戏入口
- `manifest.webmanifest` PWA 清单
- `sw.js` 离线缓存

## 部署方式
把整个目录上传到任意静态托管即可：
- Cloudflare Pages
- Vercel
- GitHub Pages
- Netlify
- 任意 Nginx / OSS 静态站点

## 本地预览
```bash
cd /Users/kelesheying/projects/neon-peggle-web
python3 -m http.server 8080
```
然后打开：`http://localhost:8080`
