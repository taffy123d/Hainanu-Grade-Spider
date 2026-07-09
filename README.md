# 海南大学教务系统成绩爬取全流程

> 强智科技教务系统 | 学生个人成绩爬取方法

## 概述

本指南记录了使用 Playwright 自动化工具爬取海南大学教务系统 (`jxgl.hainanu.edu.cn`) 成绩的完整流程。核心发现是：**课程成绩查询页只显示等级制成绩（ABCD），但学习完成情况页面显示了原始数字分数**。

---

## 环境准备

```bash
# 安装 playwright-cli（全局）
npm install -g @playwright/cli@latest

# 验证安装
playwright-cli --version
```

---

## 第一步：登录

### 1.1 打开浏览器并导航到登录页

```bash
playwright-cli open https://jxgl.hainanu.edu.cn/jsxsd/framework/xsMainV.htmlx
```

> ⚠️ 注意：`/jsxsd/js` 有时会返回 502 错误，直接用 `/jsxsd/framework/xsMainV.htmlx` 更稳定。

### 1.2 填写凭证

```bash
# 查看页面元素获取 ref
playwright-cli snapshot

# 填写账号和密码
playwright-cli fill <用户名输入框ref> "你的学号"
playwright-cli fill <密码输入框ref> "你的密码"
```

### 1.3 处理验证码

```bash
# 截取验证码图片
playwright-cli screenshot <验证码图片ref> --filename=captcha.png

# 查看截图后手动输入验证码
playwright-cli fill <验证码输入框ref> "验证码文字"
```

### 1.4 点击登录

```bash
playwright-cli click <登录按钮ref>
```

### 1.5 持久化会话（避免重复登录）

```bash
# 登录成功后保存状态
playwright-cli state-save hainanu_auth.json

# 下次使用时加载状态（替代重新登录）
playwright-cli state-load hainanu_auth.json
playwright-cli open https://jxgl.hainanu.edu.cn/jsxsd/framework/xsMainV.htmlx
```

---

## 第二步：获取等级制成绩（课程成绩查询）

### 2.1 导航到查询页面

```bash
playwright-cli goto "https://jxgl.hainanu.edu.cn/jsxsd/kscj/cjcx_frm"
```

### 2.2 查询全部成绩

页面加载后会自动在 iframe 中显示成绩列表，或直接访问数据页：

```bash
playwright-cli goto "https://jxgl.hainanu.edu.cn/jsxsd/kscj/cjcx_list?xsfs=all"
```

### 2.3 选择性查询（指定学期）

通过 POST 方式查询特定学期：

```javascript
fetch('/jsxsd/kscj/cjcx_list', {
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: 'kksj=2025-2026-2&xsfs=all'
}).then(r => r.text())
```

**参数说明：**

| 参数 | 含义 | 可选值 |
|------|------|--------|
| `kksj` | 开课学期 | 空=全部, `2025-2026-2`=指定学期 |
| `xsfs` | 显示方式 | `all`=显示全部, `best`=显示最好 |
| `zxsbjg` | 只显示不及格 | `1`=开启 |
| `sfxsbcxq` | 显示补重成绩 | `1`=开启 |
| `kcxz` | 课程性质 | 空=全部 |
| `kcsx` | 课程属性 | 空=全部 |
| `kcmc` | 课程名称 | 模糊搜索 |

### 2.4 查看学期选择器

页面中有一个隐藏的学期选择器，包含所有学期的 checkbox：

```javascript
// 查看所有可选的学期
document.querySelectorAll('input[name=kkxnxq01id_c]')
```

### 2.5 提取成绩数据

```javascript
// 从页面表格提取成绩
Array.from(document.querySelectorAll('table tr')).slice(1).map(tr =>
  Array.from(tr.querySelectorAll('td')).map(td => td.textContent.trim())
)
```

> ⚠️ **局限性**：此页面只显示**等级制成绩**（A/B/C/D），2025-2026-2 学期的成绩栏为空，因为尚未评定等级。

---

## 第三步：获取原始数字分数（核心发现 🔑）

### 3.1 访问学习完成情况页面

这是获取**原始数字分数**的关键页面：

```bash
playwright-cli goto "https://jxgl.hainanu.edu.cn/jsxsd/xxwcqk/xxwcqkOnkcxz.do?resource=gotoXxwcqkqr"
```

或者在主页菜单中点击：
> **学籍成绩 → 我的成绩 → 学习完成情况(性质)**

### 3.2 数据格式说明

此页面按**课程属性**（必修/公选/选修等）分组，每行包含：

| 字段 | 说明 |
|------|------|
| 课程编号 | 课程唯一标识 |
| 课程名称 | 课程中文名 |
| 学分 | 学分数 |
| 课程属性 | 必修/公选/选修等 |
| **总成绩** | **原始数字分数**（如 95、80、100） |
| 备注 | 状态信息 |

### 3.3 状态标记说明

| 标记 | 含义 |
|------|------|
| **数字**（如 95、80） | 已出分的**原始分数** |
| **修读中** | 课程还在进行中，尚未出分 |
| **空** | 无数据 |

### 3.4 提取数字分数

```javascript
// 提取所有课程及其数字成绩
const courses = [];
document.querySelectorAll('table tr').forEach(tr => {
  const cells = tr.querySelectorAll('td');
  if (cells.length >= 5) {
    const name = cells[1]?.textContent.trim();
    const score = cells[4]?.textContent.trim();
    if (name && score && name !== '课程名称') {
      courses.push({ name, score });
    }
  }
});
```

---

## 全流程脚本示例

```javascript
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext({
    storageState: './hainanu_auth.json' // 持久化登录
  });
  const page = await context.newPage();

  // 1. 获取等级制成绩
  await page.goto('https://jxgl.hainanu.edu.cn/jsxsd/kscj/cjcx_list?xsfs=all');
  const letterGrades = await page.evaluate(() => {
    return Array.from(document.querySelectorAll('table tr')).slice(1).map(tr =>
      Array.from(tr.querySelectorAll('td')).map(td => td.textContent.trim())
    );
  });

  // 2. 获取原始数字分数
  await page.goto('https://jxgl.hainanu.edu.cn/jsxsd/xxwcqk/xxwcqkOnkcxz.do?resource=gotoXxwcqkqr');
  const numericScores = await page.evaluate(() => {
    const results = [];
    document.querySelectorAll('table tr').forEach(tr => {
      const cells = tr.querySelectorAll('td');
      if (cells.length >= 5) {
        const name = cells[1]?.textContent.trim();
        const score = cells[4]?.textContent.trim();
        if (name && score && !isNaN(Number(score))) {
          results.push({ name, score: Number(score) });
        }
      }
    });
    return results;
  });

  console.log('数字成绩:', numericScores);
  await browser.close();
})();
```

---

## 页面与接口对照表

| 功能 | URL | 数据格式 |
|------|-----|---------|
| 🏠 首页 | `/jsxsd/framework/xsMainV.htmlx` | HTML |
| 🔑 登录 | `/jsxsd/js` | HTML + 验证码 |
| 📊 课程成绩查询（等级制） | `/jsxsd/kscj/cjcx_frm` | HTML (A/B/C/D) |
| 📊 成绩列表数据 | `/jsxsd/kscj/cjcx_list?xsfs=all` | HTML 表格 |
| 🔑 **数字分数（隐藏）** | `/jsxsd/xxwcqk/xxwcqkOnkcxz.do?resource=gotoXxwcqkqr` | HTML 表格 (数字) |
| 🖨️ 成绩单打印 | `/jsxsd/kscj/printXscjk*` | ❌ 未开放 |
| 📋 法成绩单 | `/jsxsd/kscj/facjdy_list` | ❌ 未开放 |

---

## 已知问题

1. **502 错误**：`/jsxsd/js` 偶尔返回 502，直接访问 `/jsxsd/framework/xsMainV.htmlx` 绕过
2. **权限限制**：部分功能（如成绩卡打印、法成绩单）显示"系统功能暂未开放"
3. **会话超时**：约 10 分钟无操作会提示重新登录，需要重新 load 状态

---

