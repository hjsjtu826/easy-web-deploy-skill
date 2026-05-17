---
name: easy-web-deploy
description: 一键部署 HTML 网页到互联网。专为电脑小白设计，自动处理所有技术细节（包括注册账号、获取 Token）。当用户说"部署网页"、"上传网站"、"把 HTML 发到网上"、"让网页上线"、"发布网页"时触发。
metadata:
  author: dumate
  version: "2.0.0"
  category: deployment
  difficulty: beginner
---

# 一键网页部署 Skill

让电脑小白也能一键将自己的 HTML 文件部署到互联网上，**全自动处理注册、登录、Token 获取**。

## 🎯 适用场景

- 有一个 HTML 文件（或包含 HTML 的文件夹）
- 想要快速生成一个公开访问的网址
- 不懂技术，不想配置服务器
- **没有腾讯云账号也能用**
- 希望免费、快速、稳定

## ⚡ 核心流程

```
用户说"部署网页" 
  → 检测 HTML 文件
  → 自动安装工具
  → 自动注册/登录（首次）
  → 自动获取 Token（首次）
  → 一键部署
  → 返回访问链接
```

## 📋 完整工作流程

### 第一步：检测项目

```bash
# 检查当前目录是否有 HTML 文件
ls *.html 2>/dev/null || ls index.html 2>/dev/null || echo "NO_HTML"
```

**如果没有 HTML 文件：**
- 询问用户：网页文件在哪里？
- 提供选项：
  1. 指定文件路径
  2. 创建一个示例网页
  3. 取消操作

### 第二步：安装部署工具

```bash
# 检查是否已安装 EdgeOne CLI
edgeone -v 2>/dev/null || echo "NOT_INSTALLED"
```

**如果未安装：**
```bash
# 自动安装（无需用户操作）
npm install -g edgeone@latest
```

**安装完成后验证：**
```bash
edgeone -v
```

### 第三步：自动注册/登录并获取 Token

```bash
# 检查是否已保存 Token
cat ~/.edgeone/.token 2>/dev/null || echo "NO_TOKEN"
```

**情况 A：已有 Token**
```bash
# 验证 Token 是否有效
export PAGES_SOURCE=skills
edgeone whoami
```

**情况 B：没有 Token 或 Token 失效 → 自动化流程**

#### 3.1 使用浏览器自动化

**调用 `dumate-browser-use` skill：**

```markdown
使用浏览器自动化打开腾讯云注册/登录页面，自动完成以下步骤：

1. 打开注册页面：https://cloud.tencent.com/register
2. 等待页面加载完成
3. 检测用户是否已登录：
   - 如果已登录 → 跳转到 Token 创建页面
   - 如果未登录 → 显示登录/注册界面
4. 截图当前页面，展示给用户
5. 提示用户扫码登录/注册：
   "请用微信扫描页面上的二维码完成登录/注册"
   "扫码后，我会自动继续下一步..."
6. 等待用户扫码完成（检测登录状态变化）
7. 登录成功后，自动跳转到：
   https://console.cloud.tencent.com/edgeone/pages?tab=settings
8. 找到"API Token"区域
9. 点击"创建 Token"按钮
10. 自动填写 Token 名称：`easy-web-deploy-{timestamp}`
11. 点击确认创建
12. 提取生成的 Token 字符串
13. 保存到本地：`~/.edgeone/.token`
14. 关闭浏览器
```

#### 3.2 浏览器自动化脚本（伪代码）

```javascript
// 使用 Playwright/Puppeteer 实现

async function autoRegisterAndGetToken() {
  // 1. 打开浏览器
  const browser = await launchBrowser();
  const page = await browser.newPage();
  
  // 2. 访问登录页面
  await page.goto('https://cloud.tencent.com/login');
  
  // 3. 截图并展示给用户
  const screenshot = await page.screenshot();
  showToUser(screenshot, "请用微信扫码登录/注册");
  
  // 4. 等待用户扫码完成（检测登录状态）
  await page.waitForSelector('.user-info', { timeout: 300000 }); // 5分钟超时
  
  // 5. 登录成功，跳转到 Token 页面
  await page.goto('https://console.cloud.tencent.com/edgeone/pages?tab=settings');
  
  // 6. 点击创建 Token
  await page.click('[data-testid="create-token-btn"]');
  
  // 7. 填写 Token 名称
  await page.fill('[data-testid="token-name"]', `easy-web-deploy-${Date.now()}`);
  
  // 8. 确认创建
  await page.click('[data-testid="confirm-btn"]');
  
  // 9. 提取 Token
  const tokenElement = await page.waitForSelector('[data-testid="token-value"]');
  const token = await tokenElement.textContent();
  
  // 10. 保存 Token
  saveToken(token);
  
  // 11. 关闭浏览器
  await browser.close();
  
  return token;
}
```

#### 3.3 用户交互提示

**在浏览器自动化过程中，实时告诉用户：**

```
⏳ 正在打开浏览器...
✅ 浏览器已打开

📱 请用微信扫描页面上的二维码完成登录/注册
   （如果没有腾讯云账号，扫码后会自动引导注册）

⏳ 等待你扫码完成...
⏳ 检测到登录成功！
⏳ 正在自动创建 API Token...
✅ Token 已创建并保存

🎉 准备就绪，开始部署！
```

#### 3.4 备用方案：手动获取 Token

**如果浏览器自动化失败，提供手动引导：**

```
⚠️ 自动化遇到问题，需要手动操作：

1. 打开这个链接：
   https://console.cloud.tencent.com/edgeone/pages?tab=settings

2. 如果提示登录：
   - 点击"微信登录"
   - 用微信扫码登录
   - 如果没有账号，扫码后会自动引导注册

3. 登录成功后：
   - 找到"API Token"区域
   - 点击"创建 Token"
   - 复制生成的 Token

4. 把 Token 发给我，我会继续部署
```

### 第四步：一键部署

```bash
# 设置环境变量
export PAGES_SOURCE=skills

# 自动生成项目名称（基于当前目录名）
PROJECT_NAME=$(basename "$PWD" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9-]//g')

# 如果目录名不合适，使用时间戳
if [ -z "$PROJECT_NAME" ] || [ ${#PROJECT_NAME} -lt 3 ]; then
  PROJECT_NAME="my-web-$(date +%Y%m%d%H%M%S)"
fi

# 读取保存的 Token
TOKEN=$(cat ~/.edgeone/.token)

# 执行部署
edgeone pages deploy . -n "$PROJECT_NAME" -t "$TOKEN" --env production
```

### 第五步：返回结果

**成功部署后，提取关键信息：**

```bash
# 从输出中提取 URL
DEPLOY_URL=$(edgeone pages deploy ... | grep "EDGEONE_DEPLOY_URL=" | cut -d'=' -f2)
```

**向用户展示：**

---

🎉 **部署成功！你的网页已经上线！**

**访问地址：**
```
https://你的项目名-随机码.edgeone.run?eo_token=访问凭证
```

**点击上面的链接即可访问你的网页！**

**管理后台：**
```
https://console.cloud.tencent.com/edgeone/pages
```

**温馨提示：**
- 链接中的 `eo_token` 是访问凭证，请完整保留
- 可以把链接分享给朋友，他们也能访问
- 如需更新网页，再次运行"部署网页"即可

---

## 🔄 后续更新流程

用户再次说"部署网页"时：

```bash
# 1. 检测 HTML 文件（同第一步）
# 2. 检查工具（已安装，跳过）
# 3. 检查 Token（已保存，自动读取）
# 4. 一键部署（自动更新到同一项目）
# 5. 返回新的访问链接
```

**无需再次登录或注册！**

## 🛠️ 错误处理

### 错误 1：没有 HTML 文件

**提示：**
> 当前目录没有找到 HTML 文件。
> 
> 请告诉我：
> 1. 网页文件的完整路径（例如：`/Users/你的名字/Desktop/my-web.html`）
> 2. 或者，我可以帮你创建一个示例网页

### 错误 2：浏览器自动化失败

**自动降级：**
> ⚠️ 自动化遇到问题，切换到手动模式
> 
> 我会打开浏览器，你只需要：
> 1. 扫码登录（如果没有账号，扫码会自动引导注册）
> 2. 点击"创建 Token"
> 3. 把 Token 发给我

### 错误 3：Token 无效

**自动重新获取：**
> ⚠️ 登录凭证已过期
> 
> 我会自动重新获取 Token，请稍候...
> 
> [自动触发浏览器自动化流程]

### 错误 4：网络问题

**提示：**
> 网络连接失败，请检查：
> 1. 电脑是否联网
> 2. 是否需要配置代理
> 
> 我可以帮你重试，或者稍后再试。

### 错误 5：项目名称冲突

**自动处理：**
```bash
# 自动添加时间戳后缀
PROJECT_NAME="${PROJECT_NAME}-$(date +%H%M%S)"
```

## 💡 智能优化

### 自动检测项目类型

```bash
# 检测是否是单文件还是文件夹
if [ -f "*.html" ] && [ ! -d "assets" ]; then
  echo "单 HTML 文件部署"
else
  echo "完整网站项目部署"
fi
```

### 自动优化文件

```bash
# 如果有 index.html，优先部署
if [ -f "index.html" ]; then
  echo "检测到 index.html，将作为首页"
fi
```

### 自动命名项目

```bash
# 优先使用目录名
# 如果目录名是中文或特殊字符，转换为拼音或使用时间戳
# 确保项目名符合规范：小写字母、数字、连字符
```

## 📚 用户教育

**首次部署成功后，告诉用户：**

---

**✅ 你已经学会了网页部署！**

**下次更新网页：**
1. 修改你的 HTML 文件
2. 对我说"部署网页"
3. 等待几秒钟，获得新链接

**进阶功能（可选）：**
- 绑定自定义域名（例如：`www.你的名字.com`）
- 查看访问统计
- 设置密码保护

**需要帮助？**
- 说"查看部署帮助"获取详细文档
- 说"管理我的网页"打开控制台

---

## 🔐 安全最佳实践

1. **Token 存储**
   - 保存在 `~/.edgeone/.token`
   - 文件权限设置为 600（仅所有者可读写）
   - 不记录在对话历史中

2. **访问链接**
   - 包含访问凭证，不要公开分享
   - 可以在控制台设置密码保护

3. **文件过滤**
   - 自动排除敏感文件（`.env`, `.git`, `node_modules`）
   - 只上传网页相关文件

4. **浏览器自动化**
   - 使用用户自己的浏览器（Extension 模式）
   - 不存储用户密码
   - 自动清理浏览器痕迹

## 🎨 用户体验优化

### 进度提示

部署过程中，实时告诉用户：

```
⏳ 正在准备部署...
⏳ 正在打开浏览器...
📱 请扫码登录/注册...
⏳ 等待登录完成...
✅ 登录成功！
⏳ 正在创建 API Token...
✅ Token 已保存
⏳ 正在上传文件...
⏳ 正在配置服务器...
✅ 部署完成！
```

### 时间估算

```
首次部署：约 2-3 分钟（包括注册/登录）
后续部署：约 30-60 秒
```

### 成功反馈

```
🎉 部署成功！
📁 文件数量：3 个
🌐 访问地址：https://...
⏱️ 部署用时：45 秒
```

## 📖 示例对话

### 首次使用（无账号）

**用户：** 帮我把这个 HTML 文件部署到网上

**助手：** 
好的！我来帮你部署网页。

检测到当前目录有 `index.html`，准备部署...

⏳ 正在检查部署工具...
✅ 工具已就绪

⏳ 检测到这是首次部署，需要获取 API Token
⏳ 正在打开浏览器...

✅ 浏览器已打开

📱 **请用微信扫描页面上的二维码完成登录/注册**
   （如果没有腾讯云账号，扫码后会自动引导注册，只需 1 分钟）

⏳ 等待你扫码完成...

[用户扫码完成]

✅ 登录成功！
⏳ 正在自动创建 API Token...
✅ Token 已创建并保存

⏳ 正在上传文件...
✅ 文件上传完成

⏳ 正在配置服务器...
✅ 服务器配置完成

🎉 **部署成功！**

**你的网页地址：**
```
https://my-web-20260517.edgeone.run?eo_token=abc123...
```

点击上面的链接即可访问！

**提示：** 下次更新网页，直接对我说"部署网页"即可，无需再次登录。

---

### 后续使用

**用户：** 部署网页

**助手：**
⏳ 正在部署...

✅ 检测到已有登录凭证
✅ 更新到项目：my-web-20260517
✅ 部署完成

**访问地址：**
```
https://my-web-20260517.edgeone.run?eo_token=abc123...
```

---

## 🚀 快速开始

**用户只需：**
1. 准备好 HTML 文件
2. 对我说："部署网页"
3. 扫码登录/注册（首次）
4. 等待 2 分钟
5. 获得访问链接

**无需了解：**
- 服务器配置
- 域名解析
- 命令行操作
- Git 或版本控制
- 如何注册腾讯云账号
- 如何创建 API Token

**完全自动化：**
- 工具安装
- 浏览器打开
- 登录/注册引导
- Token 创建
- 文件上传
- 服务器配置
- 链接生成

## 🔧 技术实现

### 依赖

- **EdgeOne CLI**: `npm install -g edgeone@latest`
- **dumate-browser-use skill**: 用于浏览器自动化
- **Playwright/Puppeteer**: 浏览器自动化引擎

### 浏览器自动化流程

1. **检测环境**：判断使用 Extension 模式（用户浏览器）还是 CDP 模式（独立浏览器）
2. **打开页面**：访问腾讯云登录页
3. **用户交互**：展示二维码，等待扫码
4. **状态检测**：轮询登录状态
5. **自动导航**：跳转到 Token 创建页面
6. **自动操作**：填写表单、点击按钮
7. **数据提取**：获取生成的 Token
8. **本地存储**：保存 Token 到 `~/.edgeone/.token`

### 降级策略

```
浏览器自动化失败
  → 提供手动操作链接
  → 引导用户手动创建 Token
  → 用户粘贴 Token
  → 继续部署流程
```

## 📝 版本历史

### v2.0.0 (2026-05-17)
- ✨ 新增浏览器自动化，自动注册/登录/获取 Token
- 🎯 真正实现"一键部署"，无需用户手动操作
- 🛡️ 增强错误处理和降级策略
- 📱 优化用户交互提示

### v1.0.0 (2026-05-17)
- 🎉 初始版本
- ✅ 基础部署功能
- ⚠️ 需要用户手动获取 Token
