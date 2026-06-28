# 项目编码约束

本文件是本工作区后续编码任务的强约束。执行任何代码修改前，必须先阅读本文件，并按这里的风格与流程落地。

## 任务文档目录

- 每次开始一个新的编码或分析任务时，先按任务内容创建独立目录：`docs/tasks/YYYY-MM-DD-简短任务名/`。
- 任务相关的需求记录、方案、风格分析、接口说明、测试记录、变更说明等文档，都放入该目录。
- 目录名使用小写英文、数字和连字符；中文需求先翻译成简短英文 slug，例如 `2026-06-28-code-style-constraints`。
- 不把临时分析文档散落到模块根目录、源码目录或桌面式路径中。

## 工作区结构

- 当前工作区包含 `RuoYi-Vue`、`RuoYi-Cloud`、`RuoYi-App` 三类若依项目。
- 修改代码前先确认目标模块，优先沿用目标模块已有结构，不跨项目复制不兼容写法。
- 后端按若依分层放置：`controller`、`service`、`service/impl`、`mapper`、`domain`、`resources/mapper`。
- 前端 Web 管理端位于 `ruoyi-ui`，采用 Vue 2、Vuex、Vue Router、Element UI。
- App 端位于 `RuoYi-App`，采用 uni-app 风格的 `pages`、`store`、`uni` API 和 rpx 单位。

## Java 后端风格

- 包名保持 `com.ruoyi...` 层级；类名使用 PascalCase，接口以 `I` 开头，例如 `ISysUserService`。
- 方法、字段和局部变量使用 lowerCamelCase；数据库字段和 XML SQL 使用 snake_case。
- Java 缩进使用 4 个空格，大括号另起一行：

```java
public AjaxResult add(@RequestBody SysUser user)
{
    return toAjax(userService.insertUser(user));
}
```

- 保留若依式 Javadoc。类、Controller 方法、Service 方法优先使用中文说明，必要时补 `@param`、`@return`。
- Controller 继承 `BaseController`；列表接口调用 `startPage()` 并返回 `getDataTable(list)`。
- Controller 统一返回 `AjaxResult` 或 `TableDataInfo`，成功/失败使用 `success()`、`error()`、`toAjax()`。
- 权限与日志注解跟随既有模式：`@PreAuthorize("@ss.hasPermi('模块:资源:动作')")`，写操作加 `@Log(title = "...", businessType = BusinessType.INSERT/UPDATE/DELETE/EXPORT/IMPORT)`。
- 业务校验优先放在 Service 或现有校验方法中；Controller 只做参数接收、权限范围检查和结果封装。
- 依赖注入沿用当前项目的 `@Autowired` 风格，不随意改成构造器注入。
- 字符串、集合、空值判断优先使用项目已有工具类，如 `StringUtils`、`CollectionUtils`、`SecurityUtils`。
- 实体继承和注解沿用若依：`BaseEntity`、`@Excel`、`@JsonFormat`、Bean Validation、XSS 注解等。

## MyBatis 与 SQL 风格

- Mapper 接口与 XML 一一对应，XML namespace 使用完整 Mapper 类名。
- `resultMap`、`sql id`、`select/insert/update/delete id` 命名与 Java 方法保持一致。
- 动态条件使用 MyBatis `<if>`、`<set>`、`<foreach>`；不要拼接用户输入 SQL。
- 查询保留数据权限片段时，沿用 `${params.dataScope}` 的既有位置和注释。
- 软删除、状态字段、时间字段沿用若依约定：`del_flag`、`status`、`create_time`、`update_time`、`sysdate()`。

## Vue Web 管理端风格

- 单文件组件保持 `<template>`、`<script>`、`<style>` 顺序。
- 页面容器优先使用 `app-container`，后台管理页面以搜索表单、工具栏、表格、分页、弹窗/抽屉为主。
- UI 使用 Element UI 组件；按钮保持 `type`、`plain`、`icon`、`size="mini"`、`v-hasPermi` 的若依风格。
- 页面方法命名沿用 `getList`、`handleQuery`、`resetQuery`、`handleAdd`、`handleUpdate`、`handleDelete`、`submitForm`、`cancel`、`reset`。
- 查询参数对象使用 `queryParams`，表单对象使用 `form`，校验规则使用 `rules`，加载状态使用 `loading`。
- 字典使用 `dicts` 和 `dict.type.xxx`；权限按钮使用 `v-hasPermi="['模块:资源:动作']"`。
- API 文件放在 `src/api/...`，每个函数上方保留中文注释；请求封装使用 `@/utils/request`。
- API 函数按“查询详情、新增、修改、删除、状态修改、导入导出”等业务顺序排列，请求路径与后端 Controller 保持一致。
- 前端缩进使用 2 个空格；字符串风格跟随所在文件，既有文件中不要做无关引号统一。

## uni-app 端风格

- 页面使用 `<view>`、`<text>`、`uni` API、`this.$modal`、`this.$tab`、`this.$store` 等现有封装。
- 样式使用 `scss`、`rpx`，并保持页面内 `scoped` 的局部样式习惯。
- 交互方法使用 `handleXxx` 命名，路由跳转使用项目已有 `$tab.navigateTo`、`$tab.reLaunch`。

## 变更原则

- 优先改最小范围，避免顺手重构、格式化整文件或调整无关依赖版本。
- 新增功能必须同时补齐后端接口、权限标识、前端 API、页面入口和必要的数据字典/SQL 变更说明。
- 不引入新的框架、状态管理、UI 组件库或格式化工具，除非需求明确要求并记录原因。
- 中文业务文案保持项目既有语气，按钮和提示使用“新增成功”“修改成功”“删除成功”等短句。
- 修改完成后按影响范围验证：Java 后端优先 Maven 编译/测试，Web 端优先 npm 构建或页面级检查，App 端优先语法和关键页面检查。
