# sample-tested-service

这是 `super-jacoco` 的被测示例服务，用于演示和验证：

- Unit / Env / Local 覆盖率采集
- 全量 / 增量覆盖率
- 跨 commit 累计覆盖率

## 对应主项目

- super-jacoco: https://github.com/Master-Frank/super-jacoco

## 模块说明

- `sample-tested-service-core`：核心业务与单元测试
- `sample-tested-service-web`：Web 层
- `sample-tested-service-app`：启动模块

## 本地构建

```bash
mvn -DskipTests package
```
