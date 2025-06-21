# 自动化检查

| 通过[Husky](https://typicode.github.io/husky/zh/)在Git操作的各个阶段自动触发自定义脚本。

## pre-commit阶段

通过`npx lint-staged`检测暂存区代码，[lint-staged](https://github.com/lint-staged/lint-staged)根据配置对暂存区代码进行[eslint](https://eslint.org/)并自动修复。也可触发单元测试。

## commit-msg阶段

通过[commitlint](https://commitlint.js.org/guides/getting-started.html)对提交消息格式进行校验。

# 自动化发布

通过[semantic-release](https://semantic-release.gitbook.io/semantic-release)实现根据commit message自动升级并发布版本。