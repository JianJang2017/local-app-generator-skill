# 无需后端！用 HTML+JS+SQLite 快速搭建本地管理系统

> 一个配置文件 + 一行命令，生成完整的库存、客户、设备管理系统。支持浏览器和 Electron 双模式，数据完全本地化。

## 🎯 写在前面

你是否遇到过这样的场景：

- 小商铺需要一个简单的进销存系统，但不想购买 SaaS 服务
- 实验室需要记录设备使用情况，数据不能上传到云端
- 个人想管理自己的藏书、工具清单，Excel 不够灵活
- 快速搭建一个 Demo 验证业务逻辑，但不想配置数据库和后端

传统方案要么太重（搭后端、配数据库），要么太简陋（Excel 表格）。有没有一种方式，**既有完整的 CRUD 功能，又能开箱即用，数据还能完全掌握在自己手里**？

今天分享一个我开发的 **Local App Generator Skill**，专门解决这类场景。

## ✨ 它能做什么？

这是一个**代码生成器**，输入一个 JSON 配置文件，输出一个完整可运行的管理系统：

- ✅ 纯前端：HTML + JavaScript + SQLite，无需后端服务器
- ✅ 双模式：浏览器直接打开，或打包成 Electron 桌面应用
- ✅ 元数据驱动：定义业务对象（字段、类型、校验规则），UI 自动生成
- ✅ 开箱即用：用户管理、菜单配置、操作日志、数据备份全都有

**适用场景**：小型库存管理、客户信息、设备台账、订单记录、个人笔记等单用户或小团队场景。

## 🚀 5 分钟上手体验

### 1. 写一个配置文件 `spec.json`

```json
{
  "title": "小卖铺进销存管理系统",
  "objects": [
    {
      "object_key": "product",
      "object_name": "商品档案",
      "fields": [
        { "field_key": "name", "label": "商品名称", "type": "text", "required": true, "show_table": true },
        { "field_key": "category", "label": "分类", "type": "select", "options": ["食品", "日用品", "文具"], "show_table": true },
        { "field_key": "price", "label": "单价", "type": "number", "required": true, "show_table": true },
        { "field_key": "stock", "label": "库存", "type": "number", "show_table": true },
        { "field_key": "image", "label": "商品图片", "type": "file", "maxSize": 2, "show_table": false }
      ],
      "menu": { "group": "inventory", "name": "商品档案", "icon": "📦", "sort": 10 }
    },
    {
      "object_key": "purchase",
      "object_name": "进货记录",
      "fields": [
        { "field_key": "date", "label": "进货日期", "type": "date", "required": true, "show_table": true },
        { "field_key": "product", "label": "商品", "type": "text", "required": true, "show_table": true },
        { "field_key": "quantity", "label": "数量", "type": "number", "required": true, "show_table": true },
        { "field_key": "cost", "label": "成本", "type": "number", "required": true, "show_table": true },
        { "field_key": "notes", "label": "备注", "type": "textarea", "show_table": false }
      ],
      "menu": { "group": "business", "name": "进货记录", "icon": "📥", "sort": 20 }
    }
  ],
  "menuGroups": [
    { "group_key": "inventory", "group_name": "商品管理", "icon": "📦", "sort": 10 },
    { "group_key": "business", "group_name": "进销业务", "icon": "💰", "sort": 20 }
  ]
}
```

### 2. 一行命令生成应用

```bash
./scripts/scaffold spec.json shop-system both
```

30 秒后，完整的应用就生成好了。

### 3. 启动运行

**浏览器版**（无需安装，双击打开）：
```bash
cd shop-system
./serve
# 访问 http://localhost:8000
```

**Electron 桌面版**：
```bash
cd shop-system/electron
npm install
npm start
```

首次打开会要求设置管理员密码，之后就能正常使用了。

## 📸 界面预览

### 登录页面
干净简洁的登录界面，密码使用 PBKDF2-SHA256 加密存储。

### 数据列表
- 搜索、筛选、分页（10/20/50 条/页）
- 批量选择、导出 CSV
- 操作按钮：编辑、删除

### 表单编辑
根据字段配置自动生成：
- 文本框、数字框、日期选择器
- 下拉单选、多行文本、开关
- 文件上传（支持图片、PDF、Office 文档等）

### 附件预览
点击文件名直接预览：
- 图片、PDF、Markdown 在弹窗中展示
- 音频、视频用浏览器原生播放器
- Word、Excel、AVI 提供下载

### 菜单管理
- 多级菜单，拖拽排序
- 绑定自定义对象
- 启用/禁用控制

### 操作日志
所有增删改操作自动记录，支持查看新旧值对比。

### 系统设置
- 修改应用标题
- 数据备份：导出/导入 SQLite 数据库文件
- 存储信息：查看数据库位置、大小

### 主题切换
内置蓝色和绿色两套主题，下拉菜单一键切换。

### 用户菜单
- 显示用户昵称和账号
- 水印开关（页面显示用户名水印，防截图泄露）
- 修改密码
- 退出登录

## 🎨 核心特性详解

### 1. 智能标识生成

在 Web 界面创建对象或字段时，不再需要手动编写英文标识，系统会根据名称自动生成：

**中文自动转拼音**：
- "水果" → `shui_guo`
- "商品档案" → `shang_pin_dang_an`
- "客户信息" → `ke_hu_xin_xi`
- "药品名称" → `yao_pin_ming_cheng`

**英文自动转驼峰**：
- "Product Name" → `productName`
- "Customer Info" → `customerInfo`
- "Order Date" → `orderDate`

**核心优势**：
- 🎯 **降低学习成本**：不懂英文命名规范也能快速上手
- 🔄 **实时更新**：输入名称时标识同步生成
- ✏️ **可手动修改**：生成后可以调整成更简洁的标识（如 `name`、`price`）
- 🛡️ **防止冲突**：实时检查格式错误、内置页面冲突、数据库重复

**验证机制**：
- 格式验证：小写字母开头，只能包含字母、数字、下划线
- 冲突检查：与 `users`、`menu`、`log` 等内置页面不能重名
- 重复检查：300ms 防抖查询数据库，避免覆盖已有对象
- 视觉反馈：红色边框表示错误，绿色边框表示可用

**技术实现**：
- 使用 `pinyin-pro` 库（312KB），支持 20,000+ 常用汉字
- 自动处理多音字（取常用读音）
- 中英文混合也能正确识别

### 2. 元数据驱动的 CRUD 引擎

传统开发中，每个业务对象都要写一套增删改查代码。这个生成器采用**元数据驱动**设计：

- 定义一次字段配置（类型、校验、显示规则）
- CRUD 引擎根据元数据自动生成 UI
- 表单验证、列表渲染、搜索过滤全部自动化

**支持的字段类型**：
- `text` - 单行文本
- `number` - 数字（支持小数）
- `date` - 日期选择器
- `select` - 下拉单选
- `textarea` - 多行文本
- `switch` - 布尔开关
- `file` - 附件上传（白名单：图片/PDF/Word/Excel/音频/视频）

**附件白名单和预览**：
| 格式 | 点击后 |
|------|--------|
| jpg/png/gif/webp/bmp | 弹窗预览图片 |
| PDF | 弹窗内嵌 PDF 阅读器 |
| Markdown | 弹窗显示原文 |
| MP3/WAV/MP4 | 弹窗播放 |
| Word/Excel/AVI | 直接下载 |

### 2. 双存储模式：浏览器 vs Electron

**浏览器版**使用 `sql.js`（SQLite 编译成 WebAssembly）：
- 优先使用 OPFS（Origin Private File System，私有文件系统）
- 降级到 IndexedDB（兼容旧浏览器）
- 数据持久化在浏览器本地，清除浏览器数据会丢失

**Electron 版**使用 `better-sqlite3`（原生 SQLite）：
- 数据库文件存储在用户目录：`~/Library/Application Support/你的应用名/app.db`
- 支持 `--data-dir` 参数自定义数据目录
- 真正的本地文件，可以直接备份

### 3. 安全性设计

**密码存储**：
- PBKDF2-SHA256，10 万次迭代
- 加盐哈希，防彩虹表攻击

**XSS 防护**：
- 所有用户输入在渲染前转义
- 附件字段用 data 属性而非 innerHTML
- 文件预览用 Blob URL，避免直接执行脚本

**文件白名单**：
- 只允许配置的格式上传
- 扩展名二次校验（防止绕过 `accept` 属性）
- 拒绝 SVG（可能内嵌脚本）

### 4. 操作日志与审计

每个写操作（新增、修改、删除）自动记录：
```json
{
  "action": "update",
  "object_key": "product",
  "record_id": 123,
  "before": { "price": 50 },
  "after": { "price": 55 },
  "operator": "admin"
}
```

在日志页面可以查看：
- 谁在什么时间做了什么操作
- 修改前后的值对比
- 按对象类型、操作类型筛选

### 5. 动态菜单系统

菜单不是写死的，而是存在数据库中：
- 支持三级菜单
- 拖拽排序（同级之间）
- 绑定自定义对象（新增对象后自动出现在菜单里）
- 启用/禁用开关
- 内置菜单（用户管理、菜单配置、日志、设置）不能删除

**菜单自动收缩**：点击一个菜单组时，其他菜单组自动折叠，保持界面整洁。

**面包屑导航**：页面顶部显示当前位置，例如：`当前位置：商品管理 / 商品档案`。

### 6. 数据备份与恢复

**导出**：
- 一键下载整个 SQLite 数据库文件（.db）
- 包含所有业务数据、用户账号、操作日志

**导入**：
- 上传 .db 文件，覆盖当前数据库
- 危险操作，有二次确认提示
- 适合数据迁移、灾难恢复

### 7. 主题切换与界面定制

**内置两套主题**：
- 蓝色主题（青蓝色 #0ea5e9）
- 绿色主题（青绿色 #14b8a6）

**其他界面功能**：
- 侧边栏收缩（增加内容区域空间）
- 全屏模式
- 响应式布局（适配不同屏幕尺寸）

### 8. 用户名水印

页面上显示半透明的用户名水印，重复平铺：
- 防止截图泄露敏感数据
- 可在用户菜单中开关
- 防篡改保护（MutationObserver 监控）

## 🏗️ 技术架构

### 技术栈
- **前端**：原生 JavaScript（无框架依赖）
- **数据库**：SQLite（浏览器用 sql.js，Electron 用 better-sqlite3）
- **桌面端**：Electron 32
- **构建工具**：无（纯静态文件，双击即用）

### 目录结构
```
生成的应用/
├── index.html          # 入口文件
├── css/
│   └── style.css       # 样式（含主题变量）
├── js/
│   ├── db.js           # 数据库适配层
│   ├── schema.js       # 表结构定义
│   ├── auth.js         # 认证模块
│   ├── crud-engine.js  # CRUD 引擎
│   ├── menu.js         # 菜单管理
│   ├── meta.js         # 元数据管理
│   ├── users.js        # 用户管理
│   ├── watermark.js    # 水印功能
│   ├── log.js          # 操作日志
│   ├── ui.js           # UI 工具函数
│   └── main.js         # 主程序入口
├── lib/
│   └── sql.js          # SQLite WebAssembly
├── electron/           # Electron 配置
│   ├── main.js         # 主进程
│   ├── preload.js      # 预加载脚本
│   └── package.json
├── serve               # HTTP 服务器脚本
└── README.md
```

### 核心设计模式

**1. 适配器模式（数据库层）**

浏览器和 Electron 的 SQLite 接口不同，通过适配器统一：
```javascript
App.DB = {
  all: async (sql, params) => { /* 适配层 */ },
  get: async (sql, params) => { /* 适配层 */ },
  run: async (sql, params) => { /* 适配层 */ },
  tx: async (fn) => { /* 事务 */ }
}
```

**2. 策略模式（字段渲染）**

不同字段类型有不同的渲染策略：
```javascript
function control(field, value) {
  switch (field.type) {
    case 'text': return `<input type="text" ...>`;
    case 'select': return `<select>...</select>`;
    case 'file': return `<input type="file" accept="...">`;
    // ...
  }
}
```

**3. 观察者模式（水印防护）**

用 MutationObserver 监控 DOM 变化，防止水印被删除：
```javascript
const observer = new MutationObserver(() => {
  if (!document.body.contains(watermarkDiv)) {
    render(user); // 重新渲染水印
  }
});
observer.observe(document.body, { childList: true });
```

## 📊 性能与限制

### 性能表现
- 首次加载：< 500ms（主要是 sql.js wasm 初始化）
- 列表渲染：1000 条记录 < 100ms
- 表单提交：< 50ms
- 文件上传：取决于文件大小和浏览器性能

### 适用规模
- **推荐**：每个对象 < 1 万条记录
- **极限**：浏览器版 OPFS 理论上限 ~100MB，Electron 无限制

### 已知限制
- ❌ 不支持多用户并发编辑（单用户设计）
- ❌ 不支持实时同步（本地应用）
- ❌ 查询能力有限（元数据驱动，字段值存 JSON，无索引）
- ❌ 文件存储为 base64（建议 < 10MB）

### 扩展建议
如果你的场景超出上述限制，可以考虑：
- **多用户**：改造成 C/S 架构，后端用 Node.js + SQLite
- **大文件**：Electron 版改为写文件到磁盘，数据库只存路径
- **复杂查询**：给高频字段加虚拟列和索引

## 🛠️ 高级用法

### 1. 自定义业务逻辑

生成的代码是纯 JavaScript，可以直接修改：

**示例：商品库存不足提醒**
```javascript
// 在 js/crud-engine.js 的 create 函数后添加
if (meta.object_key === 'product' && input.stock < 10) {
  App.UI.toast(`警告：${input.name} 库存不足 10 件`, 'warning');
}
```

**示例：自动计算字段**
```javascript
// 进货记录自动计算总成本
if (meta.object_key === 'purchase') {
  input.total = input.quantity * input.cost;
}
```

### 2. 关联查询（级联下拉）

配置中的 `select` 字段目前只支持静态 `options`。如果要实现"选择商品后，自动填充单价"：

1. 在表单的 `onOk` 回调里监听变化
2. 查询关联对象：`await App.Meta.list('product')`
3. 更新表单中的其他字段

### 3. Electron 打包发布

```bash
cd electron
npm install
npm run build  # 打包成 .app / .exe
```

打包配置在 `electron/package.json` 的 `build` 字段，可以自定义：
- 应用图标
- 窗口大小
- 是否自动更新

### 4. 迁移到云端

如果后期需要改成多用户 Web 应用：

1. 后端用 Express + better-sqlite3
2. 前端改 `App.DB` 层，HTTP 请求替代直接 SQL
3. 添加用户权限控制（角色、资源权限）

核心的 CRUD 引擎逻辑可以复用 90%。

## 💡 实际案例

### 案例 1：实验室设备管理

某大学实验室用这个工具管理 50 台设备：
- 对象：设备档案、使用记录、维修记录
- 字段：设备编号、型号、购入日期、使用人、故障描述
- 部署：Electron 版，数据存本地，定期备份到 U 盘

**效果**：
- 开发时间：2 小时（写配置 + 调整样式）
- 维护成本：0（无服务器，无依赖）
- 数据安全：完全离线，符合保密要求

### 案例 2：个人藏书管理

一位读书爱好者用来管理 2000 本藏书：
- 对象：图书、读书笔记
- 字段：书名、作者、ISBN、封面图片、读书笔记
- 部署：浏览器版，书签收藏，随时打开

**效果**：
- 比豆瓣灵活（自定义字段）
- 比 Excel 好用（图片预览、搜索）
- 数据在本地，不怕服务商跑路

### 案例 3：小商铺进销存

文章开头的小卖铺案例：
- 对象：商品、供应商、进货、销售
- 功能：库存预警、成本统计（后期自己加的）
- 部署：Electron 版，每天晚上导出备份

**效果**：
- 不用买 SaaS（省钱）
- 数据自己掌握（不担心隐私）
- 界面简洁（不需要那些花哨功能）

## 🤔 与其他方案对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **Excel** | 简单、普及 | 无权限、无日志、易误操作 | 临时记录 |
| **Access** | 功能完整 | 仅 Windows、学习成本高 | 企业内部 |
| **SaaS 服务** | 功能强大、多端同步 | 按月收费、数据在云端 | 多人协作 |
| **自己开发** | 完全定制 | 开发成本高、维护成本高 | 大型项目 |
| **本工具** | 开箱即用、数据本地、免费 | 功能有限、单用户 | 小型/个人场景 |

**核心优势**：
- 🚀 快速：从需求到成品 < 1 小时
- 💰 免费：无订阅费，无隐藏成本
- 🔒 安全：数据不出本地，完全掌控
- 🎨 灵活：生成的是源码，随便改

## 🎓 学习价值

即使你不打算用这个工具，它的代码也值得学习：

1. **元数据驱动设计**：如何用配置生成 UI
2. **WebAssembly 实践**：sql.js 的使用和性能优化
3. **Electron 应用开发**：主进程/渲染进程通信、原生模块集成
4. **前端安全**：XSS 防护、密码存储、文件上传白名单
5. **无框架开发**：原生 JavaScript 如何组织大型应用

代码仓库完全开源（MIT 协议），欢迎阅读、学习、改进。

## 🔮 未来计划

短期（1-2 个月）：
- [ ] 导入 Excel 生成配置文件
- [ ] 更多字段类型：富文本、时间选择器、级联选择
- [ ] 图表统计（基于已有数据生成饼图、柱状图）
- [ ] 移动端适配（响应式布局优化）

中期（3-6 个月）：
- [ ] 插件系统（用户可以写 JS 扩展功能）
- [ ] 模板市场（常见场景的配置模板）
- [ ] 云同步（可选，用 WebDAV/坚果云 同步数据库文件）

长期（1 年+）：
- [ ] 低代码可视化编辑器（拖拽生成配置）
- [ ] 多用户版本（角色权限、实时协作）

如果你有需求或建议，欢迎在评论区留言！

## 📦 获取与使用

**GitHub 仓库**：[https://github.com/JianJang2017/jianjang-skills/tree/master/local-app-generator-skill](https://github.com/JianJang2017/jianjang-skills/tree/master/local-app-generator-skill)

**快速开始**：
```bash
git clone https://github.com/JianJang2017/jianjang-skills.git
cd jianjang-skills/local-app-generator-skill
./scripts/scaffold assets/spec-example.json my-app both
cd my-app
./serve
```

**文档**：
- [完整文档 (SKILL.md)](https://github.com/JianJang2017/jianjang-skills/blob/master/local-app-generator-skill/SKILL.md)
- [快速入门 (QUICKSTART.md)](https://github.com/JianJang2017/jianjang-skills/blob/master/local-app-generator-skill/QUICKSTART.md)
- [English README](https://github.com/JianJang2017/jianjang-skills/blob/master/local-app-generator-skill/README.en.md)

## 🙏 致谢

灵感来源：
- Airtable（元数据驱动的表格应用）
- Notion（灵活的数据库视图）
- FileMaker（本地数据库应用）

技术依赖：
- [sql.js](https://github.com/sql-js/sql.js/) - SQLite WebAssembly 版本
- [better-sqlite3](https://github.com/WiseLibs/better-sqlite3) - Node.js SQLite 绑定
- [Electron](https://www.electronjs.org/) - 跨平台桌面应用框架
- [pinyin-pro](https://github.com/zh-lx/pinyin-pro) - 中文拼音转换库

## 💬 写在最后

这个工具的初衷很简单：**让小型管理系统的开发不再是负担**。

我们不需要为每个小需求都搭建一套完整的前后端架构，也不需要为了一个几十条记录的表格去购买 SaaS 订阅。有时候，一个能在本地跑、数据自己掌控的小应用，就足够了。

如果这个工具帮到了你，或者你有什么想法，欢迎点赞、评论、分享。也欢迎提 Issue、PR，一起让它变得更好！

---

**关键词**：本地应用、SQLite、无后端、元数据驱动、CRUD 生成器、Electron、浏览器应用、库存管理、数据本地化

**标签**：`#JavaScript` `#SQLite` `#Electron` `#前端` `#工具` `#开源`
