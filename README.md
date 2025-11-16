# Favicon-Fetch

这是一个简洁的web工具，用来获取网站的标签页图标

## 功能说明

1. **用户界面**：
   - 简洁现代的渐变背景设计
   - 清晰的输入区域和按钮
   - 响应式布局，适配各种屏幕尺寸

2. **主要功能**：
   - 输入网站URL获取favicon
   - 显示获取到的图标及其详细信息（URL、尺寸、域名）
   - 错误处理和用户提示

3. **技术实现**：
   - 使用代理服务绕过CORS限制
   - 自动检测多种favicon位置
   - 优雅的错误处理和加载状态

## 使用方法

1. 找到HTML文件并在浏览器中打开
2. 在输入框中输入完整的网站URL（例如：https://www.google.com）
3. 点击"获取网站图标"按钮
4. 查看获取到的favicon及其相关信息

### 当然，也可以使用本地服务器

如果您已安装Python，可以在终端中导航到HTML文件所在目录，然后运行`python -m http.server 8000`。如果您使用Node.js，可以安装http-server包：`npm install -g http-server`，然后运行`http-server`。
