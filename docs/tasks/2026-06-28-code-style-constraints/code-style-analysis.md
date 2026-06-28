# 代码风格分析

## 分析范围

- `RuoYi-Vue` 后端 Java/Spring Boot/Maven 模块。
- `RuoYi-Vue/ruoyi-ui` Vue 2 + Element UI 管理端。
- `RuoYi-App` uni-app 移动端页面。
- 重点抽样文件包括用户管理 Controller、Service、实体、Mapper XML、Web 页面、API 文件和 App 设置页。

## 主要结论

项目整体是标准若依风格，强调清晰分层、中文业务注释、固定命名和统一封装。后端接口不直接暴露杂乱响应，而是通过 `AjaxResult`、`TableDataInfo`、`BaseController`、`ExcelUtil` 等基础设施封装。前端页面以后台管理操作流为中心，结构稳定：搜索表单、按钮工具栏、表格、分页、弹窗/抽屉。

## 后端风格

- Java 使用 4 空格缩进，大括号另起一行。
- 类和方法保留中文 Javadoc，接口、实体字段和 Controller 方法注释都偏业务说明。
- Controller 继承 `BaseController`，权限使用 `@PreAuthorize("@ss.hasPermi('system:user:list')")` 这类表达式。
- 写操作搭配 `@Log(title = "...", businessType = BusinessType.xxx)`。
- Service 接口以 `I` 开头，实现类以 `Impl` 结尾，Mapper 和 XML 方法名保持一致。
- 实体继承 `BaseEntity`，字段用 `@Excel`、`@JsonFormat`、校验注解等描述导入导出和校验规则。
- 工具类优先使用项目已有封装，如 `StringUtils`、`SecurityUtils`、`ExcelUtil`。

## MyBatis 风格

- XML 使用 `resultMap` 映射实体，`selectUserVo` 这类 SQL 片段复用公共查询。
- 动态查询使用 `<if>`，批量条件使用 `<foreach>`，更新使用 `<set>`。
- 表字段使用 snake_case，Java 属性使用 lowerCamelCase。
- 数据权限过滤以 `${params.dataScope}` 方式嵌入，并保留中文注释。

## Web 前端风格

- Vue 页面使用 Options API，顺序为 `<template>`、`<script>`、`<style>`。
- Element UI 组件为主，列表页使用 `el-form`、`el-row`、`el-table`、`pagination`、`el-dialog`。
- 页面状态命名稳定：`loading`、`ids`、`single`、`multiple`、`showSearch`、`total`、`queryParams`、`form`、`rules`。
- 页面方法命名稳定：`getList`、`handleQuery`、`resetQuery`、`handleAdd`、`handleUpdate`、`handleDelete`、`submitForm`。
- API 文件每个导出函数前都有中文注释，请求统一走 `@/utils/request`。
- 权限控制使用 `v-hasPermi`，字典使用 `dicts` 与 `dict.type.xxx`。

## App 端风格

- uni-app 页面使用 `view/text`，业务方法使用 `handleXxx`。
- 路由和反馈依赖项目封装：`this.$tab`、`this.$modal`、`this.$store`。
- 样式使用 `scss`、`rpx` 和 `scoped`。

## 已落地约束

根目录已新增 `AGENTS.md`，后续编码任务应以该文件作为强制约束入口。每次任务开始前，先创建 `docs/tasks/YYYY-MM-DD-任务名/`，并把该任务的需求、方案、验证记录等文档放入对应目录。
