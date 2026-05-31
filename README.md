# htmlreader-legal

HTML 轻阅 · App 法律与支持页面

## 文件结构

- `index.html` - 首页（导航中心）
- `privacy.html` - 隐私政策（中文）
- `privacy-en.html` - Privacy Policy (English)
- `support.html` - 支持页与 FAQ
- `terms.html` - 使用条款

## 部署到 GitHub Pages

### 1. 创建仓库

```bash
# 在 GitHub 网页端创建公开仓库 htmlreader-legal
# 然后本地：
mkdir -p ~/projects/htmlreader-legal
cd ~/projects/htmlreader-legal
# 把本目录所有 .html 复制过来
cp /home/abc/Documents/obsidian/4-助理/AIReader/htmlreader-legal/*.html .
cp /home/abc/Documents/obsidian/4-助理/AIReader/htmlreader-legal/README.md .

git init
git add .
git commit -m "Initial commit: HTML 轻阅 legal pages"
git branch -M main
git remote add origin https://github.com/yishisanren/htmlreader-legal.git
git push -u origin main
```

### 2. 启用 GitHub Pages

GitHub 仓库 → Settings → Pages：
- Source: Deploy from a branch
- Branch: `main` / `(root)`
- Save

约 1-2 分钟后可访问：
- 首页：https://yishisanren.github.io/htmlreader-legal/
- 隐私政策：https://yishisanren.github.io/htmlreader-legal/privacy.html
- 英文版：https://yishisanren.github.io/htmlreader-legal/privacy-en.html
- 支持：https://yishisanren.github.io/htmlreader-legal/support.html
- 使用条款：https://yishisanren.github.io/htmlreader-legal/terms.html

### 3. 填到 App Store Connect

- TestFlight Test Information → Privacy Policy URL：https://yishisanren.github.io/htmlreader-legal/privacy.html
- 正式上架 → Privacy Policy URL：同上
- 正式上架 → Support URL：https://yishisanren.github.io/htmlreader-legal/support.html
- 正式上架 → Marketing URL（可选）：https://yishisanren.github.io/htmlreader-legal/

## 部署前必须填的占位符

打开每个文件搜索 `____`，填入：

| 占位符位置 | 应填内容 |
|---|---|
| `privacy.html` 最后更新日期 | 实际部署日期 |
| `privacy.html` 联系邮箱 | 你的反馈邮箱 |
| `privacy-en.html` 同上（英文） | 同上 |
| `support.html` 邮箱 | 你的反馈邮箱 |
| `terms.html` 最后更新日期 | 实际部署日期 |
| `terms.html` 联系邮箱 | 同上 |

**统一填法**：在仓库目录跑：

```bash
# 假设邮箱为 htmlreader.feedback@gmail.com，日期为 2026-06-01
sed -i 's/____________/htmlreader.feedback@gmail.com/g' *.html
sed -i 's/____ 年 __ 月 __ 日/2026 年 6 月 1 日/g' *.html
sed -i 's/__ __, 2026/Jun 1, 2026/g' *.html
```

## 设计规范

所有页面遵循 HTML 轻阅 品牌规范（详见 `2026-05-31-htmlreader-v1.2-brand-design.md`）：

- 配色：珊瑚橘 #D97757 / 深赭石 #B8542A / 深褐墨 #2C2825 + 米色三档
- 字体：Georgia / Times New Roman（衬线），Songti SC / STSong 中文衬线
- 风格：杂志感、人文阅读气质，与 App 内品牌一致

## 后续维护

- 每次产品行为变更（如接入新 SDK / 新权限） → 同步更新 `privacy.html` + ASC App Privacy 问卷 + `PrivacyInfo.xcprivacy`
- 三者必须严格一致，否则触发 5.1.1 拒审
- 重大版本更新时更新 "最后更新日期"
