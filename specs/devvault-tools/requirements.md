# DevVault 需求规格

> 产品定位：隐私优先的开发者瑞士军刀，单文件 HTML，22+ 工具，完全离线可用
> 目标用户：处理敏感数据（API key、生产配置、JWT）的后端/全栈开发者
> 核心价值：零网络请求 + 零追踪 + 暗色主题 + 中文 UI

---

## REQ-001: 单文件部署
**用户故事**: 作为开发者，我想要下载一个 HTML 文件就能使用全部工具，以便在无网络/内网环境下也能工作
**验收标准**:
- WHEN 用户打开 index.html THEN 系统 SHALL 在纯浏览器环境下加载全部功能，无外部 CDN 依赖
- WHEN 用户断开网络 THEN 系统 SHALL 正常运行所有工具，不出现加载失败或功能降级
- IF 用户使用 Chrome/Firefox/Edge/Safari 最近两个大版本 THEN 系统 SHALL 正常渲染和交互
- WHILE 用户使用工具时 系统 SHALL 不发起任何 HTTP/HTTPS/WebSocket 请求（可通过 DevTools Network 面板验证）

## REQ-002: 侧边栏导航与搜索
**用户故事**: 作为开发者，我想要快速找到需要的工具，以便不浪费时间在翻找上
**验收标准**:
- WHEN 用户打开页面 THEN 系统 SHALL 在左侧展示按分类（格式化/编解码/转换/加密/生成/文本）分组的工具列表
- WHEN 用户在搜索框输入关键词 THEN 系统 SHALL 实时过滤匹配工具名（支持拼音首字母可选）
- WHEN 用户点击某个工具 THEN 系统 SHALL 在主区域展示该工具的界面，默认选中第一个工具
- WHILE 页面宽度 ≤ 768px THEN 系统 SHALL 将侧边栏折叠为顶部导航

## REQ-003: JSON 格式化/压缩/验证
**用户故事**: 作为后端开发者，我想要快速格式化和验证 JSON，以便调试 API 响应
**验收标准**:
- WHEN 用户粘贴有效 JSON 并点击"格式化" THEN 系统 SHALL 输出缩进 2 空格的格式化 JSON
- WHEN 用户粘贴有效 JSON 并点击"压缩" THEN 系统 SHALL 输出去除所有空白的单行 JSON
- WHEN 用户粘贴无效 JSON 并点击"验证" THEN 系统 SHALL 显示错误信息和错误位置
- WHEN 输出生成后 THEN 系统 SHALL 在输出区域右上角显示"复制"按钮

## REQ-004: Base64 编解码
**用户故事**: 作为开发者，我想要编解码 Base64 数据，以便调试 API 认证头
**验收标准**:
- WHEN 用户输入文本点击"编码" THEN 系统 SHALL 输出 Base64 编码结果，支持中文和 emoji
- WHEN 用户输入 Base64 字符串点击"解码" THEN 系统 SHALL 输出原始文本
- WHEN 输入包含非法 Base64 字符点击"解码" THEN 系统 SHALL 显示错误提示

## REQ-005: URL 编解码
**用户故事**: 作为 Web 开发者，我想要编解码 URL 参数，以便处理复杂的查询字符串
**验收标准**:
- WHEN 用户输入文本点击"编码" THEN 系统 SHALL 输出 encodeURIComponent 编码结果
- WHEN 用户输入编码字符串点击"解码" THEN 系统 SHALL 输出原始文本
- WHEN 输入包含中文、特殊字符 THEN 系统 SHALL 正确处理

## REQ-006: 时间戳转换
**用户故事**: 作为后端开发者，我想要在 Unix 时间戳和人类可读日期之间转换，以便分析日志
**验收标准**:
- WHEN 用户输入秒级时间戳并点击"时间戳→日期" THEN 系统 SHALL 显示本地时间、ISO 8601、UTC 三种格式
- WHEN 用户输入日期字符串并点击"日期→时间戳" THEN 系统 SHALL 输出秒级和毫秒级时间戳
- WHEN 用户点击"获取当前" THEN 系统 SHALL 填入当前时间戳和日期，并显示详情
- IF 输入时间戳长度 > 10 位 THEN 系统 SHALL 自动识别为毫秒级

## REQ-007: Hash 生成
**用户故事**: 作为开发者，我想要计算文本的哈希值，以便校验数据完整性
**验收标准**:
- WHEN 用户输入文本并点击"生成 Hash" THEN 系统 SHALL 输出 SHA-1 和 SHA-256 两种哈希值
- WHEN 输入为空 THEN 系统 SHALL 提示输入内容
- WHILE 用户输入变化 THEN 系统 SHALL 使用浏览器内置安全随机数生成器确保计算安全

## REQ-008: UUID 生成
**用户故事**: 作为开发者，我想要批量生成 UUID，以便在数据库和 API 中使用
**验收标准**:
- WHEN 用户设置数量和格式点击"生成" THEN 系统 SHALL 生成指定数量的 UUID v4
- WHEN 用户选择"大写"格式 THEN 系统 SHALL 输出大写 UUID
- WHEN 用户选择"无连字符"格式 THEN 系统 SHALL 输出去除连字符的 UUID
- IF 数量 > 100 THEN 系统 SHALL 限制为 100

## REQ-009: 密码生成器
**用户故事**: 作为开发者，我想要生成安全随机密码，以便用于测试和生产环境
**验收标准**:
- WHEN 用户配置长度、字符类型点击"生成" THEN 系统 SHALL 生成指定数量的随机密码
- WHEN 用户取消勾选所有字符类型 THEN 系统 SHALL 默认使用小写字母
- WHILE 生成密码时 系统 SHALL 使用密码学安全的随机数生成器

## REQ-010: 正则表达式测试
**用户故事**: 作为开发者，我想要实时测试正则表达式，以便编写和调试 pattern
**验收标准**:
- WHEN 用户输入正则表达式和测试文本 THEN 系统 SHALL 实时高亮显示所有匹配
- WHEN 正则包含捕获组 THEN 系统 SHALL 分别显示每个组的匹配内容
- WHEN 正则表达式语法错误 THEN 系统 SHALL 显示错误信息而不崩溃
- WHILE 用户输入变化 THEN 系统 SHALL 自动重新匹配（oninput 事件）

## REQ-011: 文本 Diff 对比
**用户故事**: 作为开发者，我想要对比两段文本的差异，以便 review 代码变更
**验收标准**:
- WHEN 用户在左右两侧输入文本并点击"对比" THEN 系统 SHALL 逐行高亮差异（绿色新增/红色删除）
- WHEN 两段文本完全相同 THEN 系统 SHALL 显示"完全相同"提示
- WHEN 一侧文本行数多于另一侧 THEN 系统 SHALL 正确显示多出的行

## REQ-012: 字数统计
**用户故事**: 作为内容创作者，我想要统计文本的各种指标，以便控制篇幅
**验收标准**:
- WHEN 用户输入文本 THEN 系统 SHALL 实时显示字符数、字符数(无空格)、单词数、行数、段落数、UTF-8 字节数
- WHILE 用户输入变化 THEN 系统 SHALL 自动更新统计（oninput 事件）

## REQ-013: JWT 解析
**用户故事**: 作为后端开发者，我想要解析 JWT Token，以便调试认证问题
**验收标准**:
- WHEN 用户粘贴 JWT Token THEN 系统 SHALL 实时解析并显示 Header 和 Payload 的 JSON 内容
- WHEN Payload 包含 exp/iat 字段 THEN 系统 SHALL 显示对应的过期时间和签发时间
- WHEN Token 格式无效（非 3 段） THEN 系统 SHALL 显示错误提示
- WHILE 解析时 系统 SHALL 不发送 Token 到任何服务器

## REQ-014: 颜色转换
**用户故事**: 作为前端开发者，我想要在 HEX/RGB/HSL 之间转换颜色，以便快速获取色值
**验收标准**:
- WHEN 用户在任一输入框修改颜色值 THEN 系统 SHALL 实时更新其他格式和颜色预览
- WHEN 用户输入无效颜色值 THEN 系统 SHALL 保持上一个有效状态
- WHILE 任一字段变化 THEN 系统 SHALL 显示色块预览

## REQ-015: Markdown 预览
**用户故事**: 作为开发者，我想要快速预览 Markdown 效果，以便编写文档
**验收标准**:
- WHEN 用户在左侧输入 Markdown THEN 系统 SHALL 在右侧实时渲染 HTML 预览
- WHEN Markdown 包含标题、粗体、斜体、代码块、引用、列表 THEN 系统 SHALL 正确渲染
- WHILE 用户输入变化 THEN 系统 SHALL 自动更新预览（oninput 事件）

## REQ-016: Cron 表达式解析
**用户故事**: 作为运维开发者，我想要理解 Cron 表达式的含义，以便配置定时任务
**验收标准**:
- WHEN 用户输入 5 段 Cron 表达式 THEN 系统 SHALL 逐字段解析含义并显示
- WHEN 表达式包含 *、/、-、, 等特殊符号 THEN 系统 SHALL 正确解释
- WHEN 字段数不是 5 个 THEN 系统 SHALL 显示错误提示

## REQ-017: HTML/Unicode 实体编解码
**用户故事**: 作为 Web 开发者，我想要编解码 HTML 实体和 Unicode 转义序列
**验收标准**:
- WHEN 用户输入文本点击"HTML 编码" THEN 系统 SHALL 将 < > & " ' 转为实体
- WHEN 用户输入实体字符串点击"HTML 解码" THEN 系统 SHALL 还原为原始字符
- WHEN 用户输入文本点击"Unicode 转义" THEN 系统 SHALL 输出 \uXXXX 格式

## REQ-018: 进制转换
**用户故事**: 作为开发者，我想要在不同进制之间转换数值
**验收标准**:
- WHEN 用户输入数值并选择输入进制 THEN 系统 SHALL 实时显示 2/8/10/16 进制结果
- WHEN 输入值在 ASCII 可显示范围内 THEN 系统 SHALL 额外显示对应 ASCII 字符
- WHEN 输入无效数值 THEN 系统 SHALL 显示错误提示

## REQ-019: CSS 单位转换
**用户故事**: 作为前端开发者，我想要在 px/rem/em/vw 之间转换
**验收标准**:
- WHEN 用户输入 px 值 THEN 系统 SHALL 实时显示 rem/em/vw 换算结果
- WHEN 用户修改基准字号或视口宽度 THEN 系统 SHALL 重新计算所有结果

## REQ-020: Lorem 占位文本生成
**用户故事**: 作为开发者，我想要生成占位文本用于原型设计
**验收标准**:
- WHEN 用户设置段落数和语言点击"生成" THEN 系统 SHALL 生成指定数量的占位段落
- WHEN 选择"中文" THEN 系统 SHALL 生成中文技术相关占位文本
- WHEN 选择"英文" THEN 系统 SHALL 生成标准 Lorem ipsum 文本

## REQ-021: 字符串转义
**用户故事**: 作为开发者，我想要转义和反转义字符串，以便处理特殊字符
**验收标准**:
- WHEN 用户输入文本点击"JS 转义" THEN 系统 SHALL 转义 \ ' " \n \r \t 等特殊字符
- WHEN 用户输入转义字符串点击"反转义" THEN 系统 SHALL 还原为原始文本
- WHEN 用户点击"SQL 转义" THEN 系统 SHALL 将单引号转为双引号

## REQ-022: 隐私徽章与复制功能
**用户故事**: 作为关注隐私的开发者，我想要确认工具是离线的，并方便复制结果
**验收标准**:
- WHEN 用户查看任意工具标题 THEN 系统 SHALL 显示"🔒 离线可用"徽章
- WHEN 输出区域有内容 THEN 系统 SHALL 在右上角显示"复制"按钮
- WHEN 用户点击"复制" THEN 系统 SHALL 将内容写入剪贴板并显示"✓ 已复制"反馈（持续 1.5 秒）
