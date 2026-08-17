# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

通报通道已经停用了，系统还在一遍遍重试，最后报出来的原因还是错的。

```
$ ./bioctl notify report --channel disabled
{
  "channel": "disabled",
  "ok": false,
  "calls": 5,
  "channel_calls": 5,
  "retries": 4,
  "exit_code": 4,
  "message": "notify: 通报通道调用频次超限: 通报 IC-001 重试 4 次后仍失败"
}
$ echo $?
4
```

这个演练通道每次都返回「通报通道已停用」。按 README，通道停用是确定性错误，必须立即返回、不做任何重试，退出码 3。实际调用了 5 次、重试了 4 次，把退避时间全耗光了。

更麻烦的是最后归类错了：`message` 说的是「通道调用频次超限」，退出码给的是 4（通道限流）。真实原因是通道停用，需要联系上级系统管理员开通，而现在值班人员看到的是「限流」，只会以为等一会儿就好。每条尝试记录里的原始信息其实都写着通道已停用。

`GET /api/notify?channel=disabled` 返回的是 429（限流）而不是 409。

对照现象：

- `--channel throttled --limit 2`（前两次限流、之后恢复）完全正常：重试 2 次后成功，调用 3 次，退出码 0。该重试的仍然在重试。
- 一直限流的情况也正常：尝试满 5 次后归类为限流，这个结论是对的。
- 内容被拒收那类错误不会被重试。

所以「可重试的照常重试」「拒收类不重试」都对，唯独通道停用这一类被当成了可重试。

请先不要修改代码。先帮我定位根因，讲清楚为什么通道停用会被判成可重试、为什么最终归类会变成限流、以及为什么限流与拒收两类的表现反而都正确，并给出实际执行过的复现命令与观察到的输出作为证据。结论确认后再讨论怎么改。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-45
- 仓库地址：https://github.com/VanceMichael/go-annotation-45.git
- parent SHA：3dae750cd09a3beeb6149cae3c1e0ed4cb6fa7be

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-45.git bug-repro
cd bug-repro
git checkout --detach 3dae750cd09a3beeb6149cae3c1e0ed4cb6fa7be
go test ./internal/notify/ ./internal/cli/ -run "TestRetryableOnlyForThrottled|TestReportDoesNotRetryDisabledChannel|TestClassifyDistinguishesDisabledFromThrottled|TestCLINotifyDisabledIsConflict" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/notify/ ./internal/cli/ -run "TestRetryableOnlyForThrottled|TestReportDoesNotRetryDisabledChannel|TestClassifyDistinguishesDisabledFromThrottled|TestCLINotifyDisabledIsConflict" -count=1
--- FAIL: TestRetryableOnlyForThrottled (0.00s)
    notify_test.go:22: 通道已停用 属于确定性错误, 不应判定为可重试: notify: 通报通道已停用: 请联系上级系统管理员
--- FAIL: TestReportDoesNotRetryDisabledChannel (0.03s)
    notify_test.go:34: 确定性错误只应调用通道 1 次, 实际 5 次
--- FAIL: TestClassifyDistinguishesDisabledFromThrottled (0.03s)
    notify_test.go:79: 通道停用应归类为 ErrNotifyChannelDisabled, 得到 notify: 通报通道调用频次超限: 通报 IC-001 重试 4 次后仍失败
FAIL
FAIL	portbio/internal/notify	0.126s
--- FAIL: TestCLINotifyDisabledIsConflict (0.05s)
    app_test.go:124: 通道停用退出码应为 3, 实际 4
        map[attempts:[map[backoff_ms:2 message:notify: 通报通道已停用: 请联系上级系统管理员 no:1 ok:false retryable:true] map[backoff_ms:4 message:notify: 通报通道已停用: 请联系上级系统管理员 no:2 ok:false retryable:true] map[backoff_ms:6 message:notify: 通报通道已停用: 请联系上级系统管理员 no:3 ok:false retryable:true] map[backoff_ms:8 message:notify: 通报通道已停用: 请联系上级系统管理员 no:4 ok:false retryable:true] map[message:notify: 通报通道已停用: 请联系上级系统管理员 no:5 ok:false retryable:true]] calls:5 channel:disabled channel_calls:5 describe:IC-001 通报失败（调用5次, 重试4次）: notify: 通报通道已停用: 请联系上级系统管理员 elapsed_ms:27 exit_code:4 limit:2 message:notify: 通报通道调用频次超限: 通报 IC-001 重试 4 次后仍失败 ok:false retries:4]
FAIL
FAIL	portbio/internal/cli	0.094s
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
$ go test ./internal/notify/ ./internal/cli/ -run "TestRetryableOnlyForThrottled|TestReportDoesNotRetryDisabledChannel|TestClassifyDistinguishesDisabledFromThrottled|TestCLINotifyDisabledIsConflict" -count=1
--- FAIL: TestRetryableOnlyForThrottled (0.00s)
    notify_test.go:22: 通道已停用 属于确定性错误, 不应判定为可重试: notify: 通报通道已停用: 请联系上级系统管理员
--- FAIL: TestReportDoesNotRetryDisabledChannel (0.03s)
    notify_test.go:34: 确定性错误只应调用通道 1 次, 实际 5 次
--- FAIL: TestClassifyDistinguishesDisabledFromThrottled (0.02s)
    notify_test.go:79: 通道停用应归类为 ErrNotifyChannelDisabled, 得到 notify: 通报通道调用频次超限: 通报 IC-001 重试 4 次后仍失败
FAIL
FAIL	portbio/internal/notify	0.059s
--- FAIL: TestCLINotifyDisabledIsConflict (0.02s)
    app_test.go:124: 通道停用退出码应为 3, 实际 4
        map[attempts:[map[backoff_ms:2 message:notify: 通报通道已停用: 请联系上级系统管理员 no:1 ok:false retryable:true] map[backoff_ms:4 message:notify: 通报通道已停用: 请联系上级系统管理员 no:2 ok:false retryable:true] map[backoff_ms:6 message:notify: 通报通道已停用: 请联系上级系统管理员 no:3 ok:false retryable:true] map[backoff_ms:8 message:notify: 通报通道已停用: 请联系上级系统管理员 no:4 ok:false retryable:true] map[message:notify: 通报通道已停用: 请联系上级系统管理员 no:5 ok:false retryable:true]] calls:5 channel:disabled channel_calls:5 describe:IC-001 通报失败（调用5次, 重试4次）: notify: 通报通道已停用: 请联系上级系统管理员 elapsed_ms:21 exit_code:4 limit:2 message:notify: 通报通道调用频次超限: 通报 IC-001 重试 4 次后仍失败 ok:false retries:4]
FAIL
FAIL	portbio/internal/cli	0.026s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

目标仓库零改动（git status 干净，无新增、修改或删除文件）。
准确指出出问题的 Go 文件与具体符号。
说明可重试判定为什么对「通道已停用」成立，并解释这一点如何使确定性错误进入退避重试循环、调用次数达到上限 5 次、重试 4 次。
说明最终归类为什么会从「通道停用」变成「通道限流」，即归类依据取自最后一次尝试的可重试标记，从而给出与真实原因不符的结论与退出码。
解释为什么限流类错误的重试与最终归类都正确、而内容被拒收类也正确地不重试，从而说明问题只落在「通道停用」这一类上。
给出实际执行过的复现命令与观察到的输出作为证据，而非仅凭阅读代码推断。
