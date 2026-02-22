# ✨ 成功日记

一个简洁优雅的网页应用，帮助你每天记录自己的小成就，积累大自信。

## 🌟 功能特点

- **📝 轻松记录** - 写下每天让你感到自豪的事情
- **📅 日期显示** - 自动记录每条目的日期和时间
- **📊 统计数据** - 总记录数、本周记录、连续天数
- **💾 本地存储** - 数据保存在浏览器本地，安全私密
- **🎨 精美设计** - 渐变紫色主题，响应式布局
- **📱 移动友好** - 适配手机和平板

## 🚀 部署到 GitHub Pages

### 方法 1：使用 GitHub CLI（推荐）

```bash
# 1. 创建新仓库
gh repo create success-journal --public --source=. --remote=origin --push

# 2. 启用 GitHub Pages
# 访问 https://github.com/你的用户名/success-journal/settings/pages
# 选择 Source: Deploy from branch, Branch: master, Folder: /root

# 3. 访问你的网站
# https://你的用户名.github.io/success-journal/
```

### 方法 2：手动创建仓库

1. 访问 https://github.com/new
2. 仓库名：`success-journal`
3. 设为公开仓库（Public）
4. 不要初始化 README
5. 点击 "Create repository"
6. 按页面提示推送代码：

```bash
git remote add origin https://github.com/你的用户名/success-journal.git
git branch -M main
git push -u origin main
```

### 启用 GitHub Pages

1. 进入仓库的 **Settings** → **Pages**
2. Source 选择 **Deploy from a branch**
3. Branch 选择 **main** (或 master)，Folder 选择 **/ (root)**
4. 点击 **Save**
5. 几分钟后，你的网站就会上线！

访问地址：`https://你的用户名.github.io/success-journal/`

## 💡 使用建议

- 每天睡前花 5 分钟记录当天的成功
- 不论多小的成就都值得记录
- 定期回顾，看到自己的成长轨迹
- 连续记录形成习惯，建立自信

## 📁 文件结构

```
success-journal/
├── index.html      # 主页面（包含所有 HTML、CSS、JS）
└── README.md       # 说明文档
```

## 🔒 隐私说明

- 所有数据存储在浏览器本地（localStorage）
- 不会上传到任何服务器
- 清除浏览器数据会删除记录
- 建议定期导出备份

## 📝 备份数据

在浏览器控制台运行以下命令导出数据：

```javascript
console.log(localStorage.getItem('successJournal'));
```

## 🎨 自定义

你可以修改 `index.html` 中的 CSS 来改变主题颜色：

```css
/* 修改渐变色 */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

---

**开始记录你的成功吧！每一天都值得庆祝！✨**
