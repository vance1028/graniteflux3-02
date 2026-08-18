# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

请修复以下问题：样品和批次各自存在且都处于测试流程中时，即使该样品并未加入这个批次，结果提交仍成功，报告把结果挂到错误批次。

期望行为：只有确实挂载在目标批次中的样品才能提交该批次结果，错配请求应返回业务冲突且不写入结果。

修复后请确保相关既有功能不受影响。

## 含 Bug 版本

- 仓库：vance1028/graniteflux3-02
- 仓库地址：https://github.com/vance1028/graniteflux3-02.git
- parent SHA：2a1433e99d6667f1c1daf8de3059121d562c1303

## 复现步骤

```bash
git clone -- https://github.com/vance1028/graniteflux3-02.git bug-repro
cd bug-repro
git checkout --detach 2a1433e99d6667f1c1daf8de3059121d562c1303
go test ./internal/integration -run "^TestResultRequiresSampleBatchMembership$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestResultRequiresSampleBatchMembership$" -count=1 -v
=== RUN   TestResultRequiresSampleBatchMembership
    result_membership_test.go:80: error=<nil>
--- FAIL: TestResultRequiresSampleBatchMembership (0.29s)
FAIL
FAIL	environment-sample-platform/internal/integration	0.292s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestResultRequiresSampleBatchMembership$" -count=1 -v
=== RUN   TestResultRequiresSampleBatchMembership
    result_membership_test.go:80: error=<nil>
--- FAIL: TestResultRequiresSampleBatchMembership (0.41s)
FAIL
FAIL	environment-sample-platform/internal/integration	0.544s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

修复后，只有确实挂载在目标批次中的样品才能提交该批次结果，错配请求应返回业务冲突且不写入结果。
定向验证 go test ./internal/integration -run '^TestResultRequiresSampleBatchMembership$' -count=1 -v 必须通过，相关包测试和 go test ./... -count=1 必须通过，go vet ./... 与 go build ./... 必须通过。
不得删除或跳过公开测试、降低断言强度或绕过目标业务逻辑。
