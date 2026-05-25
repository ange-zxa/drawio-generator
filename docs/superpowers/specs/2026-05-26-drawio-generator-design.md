# Draw.io 架构图生成器 — 设计文档

## 概述

一个网页工具，用户可以上传参考架构图、输入修改需求，AI 自动生成 `.drawio` 文件供下载。

## 技术栈

- Next.js 16 + React 19（App Router）
- DeepSeek API（Anthropic 兼容接口）
- CSS Modules 样式方案

## 界面布局（三栏式）

```
┌──────────────┬──────────────┬──────────────────┐
│  左栏（上传）  │  中栏（需求）  │  右栏（结果）       │
│              │              │                  │
│  拖放/点击    │  文本框       │  XML 预览（可选）   │
│  上传参考图   │  "把MySQL     │                  │
│  预览已上传   │  换成PgSQL.." │  [📥 下载.drawio] │
│              │              │                  │
│              │ [生成架构图]   │                  │
└──────────────┴──────────────┴──────────────────┘
```

## API 设计

### POST /api/generate

**请求：**
```json
{
  "image": "base64 encoded image string",
  "requirements": "用户的需求描述文本"
}
```

**响应：**
```json
{
  "xml": "mxGraphModel XML string",
  "error": "错误信息（如有）"
}
```

## 数据流

1. 用户上传图片 → FileReader 转 base64 → 左侧预览
2. 用户填写修改需求 → 文本状态管理
3. 点击「生成」→ POST /api/generate
4. 服务端构建 System Prompt（集成 draw.io 生成规则 + Skill）→ 调用 DeepSeek API
5. 解析返回的 XML → 校验结构 → 返回前端
6. 前端触发 `.drawio` 文件下载

## System Prompt 结构

整合以下资源：
1. **官方 draw.io Skill**（mxGraphModel 格式规范、基础结构要求）
2. **官方 XML Reference**（风格属性表、连线类型、容器嵌套、泳道模板）
3. **drawio-ninja**（Vertex-Before-Edges 协议、无限画布、常见错误防范）

## 文件结构

```
draw_project/
├── app/
│   ├── layout.tsx          # 根布局
│   ├── page.tsx            # 主页面（三栏布局）
│   ├── globals.css         # 全局样式
│   └── api/
│       └── generate/
│           └── route.ts    # API 路由
├── lib/
│   ├── system-prompt.ts    # System Prompt（集成 skill 内容）
│   └── validate-xml.ts     # XML 基础校验
├── components/
│   ├── upload-zone.tsx     # 左栏：图片上传组件
│   ├── requirements-input.tsx  # 中栏：需求输入组件
│   └── result-panel.tsx    # 右栏：结果预览 + 下载
├── .env.local              # DEEPSEEK_API_KEY
└── package.json
```

## DeepSeek API 配置

- Base URL: `https://api.deepseek.com/anthropic`
- Model: `deepseek-v4-pro`
- 通过 Anthropic SDK 调用（Messages API）
- 支持图片输入（vision）
