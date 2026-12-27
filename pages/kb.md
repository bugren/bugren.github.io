---
layout: page
title: 知识库
subtitle: 现场排错、实施支持、Linux/网络、自动化与数据库学习记录
description: 按真实问题和验证结果组织的个人知识库。
keywords: 知识库, 现场排错, 实施工程师, 技术支持, Linux, 网络, Python, SQL
comments: false
menu: 知识库
permalink: /kb/
---

<style>
.kb-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:14px;margin:20px 0;}
.kb-card{display:block;border:1px solid #dce5e1;border-radius:14px;padding:16px 18px;background:#fbfdfc;color:inherit;transition:border-color .15s,transform .15s;}
.kb-card:hover{border-color:#0f766e;transform:translateY(-2px);text-decoration:none;}
.kb-card h3{margin:0 0 8px;color:#0f766e;font-size:17px;}
.kb-card p{margin:0;color:#5d6b67;font-size:13.5px;}
.kb-rule{border-left:4px solid #0f766e;background:#e6f4f1;padding:12px 16px;border-radius:10px;margin:16px 0;}
</style>

<div class="kb-rule">
  <strong>记录原则：</strong>先写现场现象和已确认信息，再写排查步骤；没有实测、官方手册或可靠来源支持的参数和结论，统一标记为“待验证”。
</div>

<div class="kb-rule">
  旧博客文章已从当前版本删除，不再保留旧文归档入口；如需查阅历史版本，请使用仓库的 Git 提交历史。
</div>

<div class="kb-grid">
{% for domain in site.data.kb_nav.domains %}
  <a class="kb-card" href="{{ site.url }}{{ domain.url }}">
    <h3>{{ domain.title }}</h3>
    <p>{{ domain.description }}</p>
  </a>
{% endfor %}
</div>

## 如何新增一条知识

1. 从 <code>_kb_templates/</code> 复制对应模板。
2. 填写适用设备、版本、现象、信息收集、排查步骤和验证结果。
3. 完成后把状态从 <code>draft</code> 改为 <code>reviewed</code> 或 <code>verified</code>。
4. 若结论只在特定型号、系统版本或环境下成立，必须写入 <code>applies_to</code> 和 <code>verified_at</code>。

## 状态说明

- <code>draft</code>：草稿或线索，尚未整理完整。
- <code>reviewed</code>：结构和来源已检查，但未在当前环境复现。
- <code>verified</code>：已实测复现，或有官方文档与可靠证据支持。
- <code>needs-recheck</code>：环境、版本或设备可能已变化，需要重新验证。
- <code>archived</code>：知识条目的旧版本已废止，仅保留修订记录，不代表保留旧博客文章。
