# 技能包清单

## 已包含文件

- `SKILL.md`：技能定义与执行规则
- `README.md`：技能包说明、目录结构、触发方式、默认行为
- `references/curl-analysis.md`：底层 curl / responses 请求为什么不适合作为默认方案的分析文档

## 当前定位

这是一个面向“免参数出图”的小型技能包，不是接口调试项目，不是通用应用仓库。

## 交付标准

- 用户一句话即可触发出图
- 默认不要求补鉴权或固定 JSON 字段
- 默认不暴露底层 SSE / codex responses 复杂度
- 需要解释底层问题时，再引用 `references/` 文档
