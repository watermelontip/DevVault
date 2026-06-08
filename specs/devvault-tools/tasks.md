# DevVault 任务计划

> 总计 10 个任务，预计总工时 12-18 小时
> 依赖关系：Task-001 是所有任务的前置，其余任务可并行

---

## Task-001: 单文件骨架 + 暗色主题 + 响应式布局
- **边界**: index.html 的 HTML 结构、CSS 变量、sidebar/main 布局
- **依赖**: 无
- **需求映射**: REQ-001, REQ-002(布局部分)
- **预计工时**: 1.5h
- **验收标准**:
  - 打开 index.html 显示暗色主题页面
  - 左侧 sidebar 260px，右侧 main 区域
  - 窗口 ≤ 768px 时 sidebar 折叠
  - 无外部 CDN 请求（DevTools Network 验证）
  - CSS 变量驱动颜色（--bg, --card, --border, --text, --accent）

## Task-002: 侧边栏导航 + 搜索 + 隐私徽章 + 复制按钮
- **边界**: buildNav(), selectTool(), filterTools(), copyText(), addCopyBtn()
- **依赖**: Task-001
- **需求映射**: REQ-002, REQ-022
- **预计工时**: 1.5h
- **验收标准**:
  - TOOLS[] 数组定义工具注册表
  - 侧边栏按分组显示工具列表
  - 搜索框实时过滤（oninput）
  - 点击工具切换主区域内容
  - 每个工具标题显示"🔒 离线可用"徽章
  - 输出区域右上角"复制"按钮，点击后显示"✓ 已复制" 1.5s

## Task-003: JSON 格式化 + Base64 + URL 编解码
- **边界**: jsonFormat/jsonMinify/jsonValidate, b64Encode/b64Decode, urlEncode/urlDecode
- **依赖**: Task-002
- **需求映射**: REQ-003, REQ-004, REQ-005
- **预计工时**: 1.5h
- **验收标准**:
  - JSON 格式化输出缩进 2 空格
  - JSON 压缩输出单行
  - JSON 验证显示错误位置
  - Base64 支持中文/emoji
  - URL 编解码使用 encodeURIComponent
  - 所有输出有复制按钮

## Task-004: 时间戳转换
- **边界**: tsToDate, dateToTs, tsNow
- **依赖**: Task-002
- **需求映射**: REQ-006
- **预计工时**: 1h
- **验收标准**:
  - 秒级/毫秒级时间戳自动识别（>10位为毫秒）
  - 输出本地时间、ISO 8601、UTC 三种格式
  - "获取当前"按钮填入当前时间

## Task-005: Hash + UUID + 密码生成器
- **边界**: genHash, genUUID, genPassword
- **依赖**: Task-002
- **需求映射**: REQ-007, REQ-008, REQ-009
- **预计工时**: 2h
- **验收标准**:
  - Hash 使用 crypto.subtle.digest 输出 SHA-1/SHA-256
  - UUID 使用 crypto.randomUUID，支持大写/无连字符格式
  - 密码使用 crypto.getRandomValues，可配置长度和字符集
  - 空字符集时默认小写字母

## Task-006: 正则测试 + 文本 Diff + 字数统计
- **边界**: testRegex, doDiff, countWords
- **依赖**: Task-002
- **需求映射**: REQ-010, REQ-011, REQ-012
- **预计工时**: 2h
- **验收标准**:
  - 正则实时匹配（oninput），显示匹配数和捕获组
  - 正则语法错误显示错误信息不崩溃
  - Diff 逐行对比，绿色新增/红色删除
  - 字数统计实时更新：字符/无空格字符/单词/行/段落/UTF-8字节

## Task-007: JWT 解析
- **边界**: parseJWT
- **依赖**: Task-002
- **需求映射**: REQ-013
- **预计工时**: 1h
- **验收标准**:
  - 粘贴 JWT 实时解析 Header + Payload
  - 显示 exp/iat 的人类可读时间
  - 非 3 段格式显示错误
  - 不发送任何网络请求

## Task-008: 颜色转换 + Markdown 预览
- **边界**: colorFromHex/RGB/HSL, renderMD
- **依赖**: Task-002
- **需求映射**: REQ-014, REQ-015
- **预计工时**: 2h
- **验收标准**:
  - 颜色 HEX/RGB/HSL 双向实时转换 + 色块预览
  - Markdown 渲染：标题/粗体/斜体/代码块/引用/列表/表格
  - 两者都是 oninput 实时更新

## Task-009: Cron 解析 + HTML 实体 + 进制转换 + CSS 单位
- **边界**: parseCron, htmlEncode/htmlDecode, convertRadix, convertCSS
- **依赖**: Task-002
- **需求映射**: REQ-016, REQ-017, REQ-018, REQ-019
- **预计工时**: 2h
- **验收标准**:
  - Cron 5 段逐字段解析含义
  - HTML 实体编解码 < > & " '
  - 进制 2/8/10/16 实时转换 + ASCII 显示
  - CSS px/rem/em/vw 可配置基准字号和视口宽度

## Task-010: Unicode 编解码 + Lorem 生成 + 字符串转义
- **边界**: uniEncode/uniDecode, genLorem, strEscape/strUnescape/sqlEscape
- **依赖**: Task-002
- **需求映射**: REQ-017(Unicode部分), REQ-020, REQ-021
- **预计工时**: 1h
- **验收标准**:
  - Unicode \uXXXX 双向转换
  - Lorem 中文/英文占位文本
  - JS 转义 \ \' " \n \r \t
  - SQL 转义单引号→双引号
