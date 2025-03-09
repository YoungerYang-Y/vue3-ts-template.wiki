# 基础代码质量规则
* no-console：限值使用console【Warn】
* no-debugger: 禁用debugger语句
* no-unused-vars: 标记未使用的变量
* eqeqeq: 强制使用===和!===
* curly: 强制条件语句使用大括号
* default-case: 强制switch语句包含default分支

# 代码风格规则
* quotes: 单引号
* semi: 无分号
* comma-dangle: 控制对象/数组尾随逗号
* indent: 2空格缩进
* arrow-parens: 箭头括号

# Vue规则
* vue/component-tags-order: 强制租间模板标签顺序
* vue/no-duplicate-attributes: 禁止重复属性
* vue/no-unused-components: 标记未使用的组件
* vue/multi-word-component-names: 组件名必须包含多个单词，避免与HTML标签冲突
* vue/require-default-prop: Props需设置默认值

# Typescript规则
* @typescript-eslint/no-explicit-any: 禁止使用any类型，强制类型安全
* @typescript-eslint/ban-types: 禁用特定类型
* @typescript-eslint/no-unused-vars: 替代ESLint原生的未使用变量检查
* @typescript-eslint/explicit-function-return-type: 函数需明确返回类型
* @typescript-eslint/consistent-type-imports: 统一使用type导入类型