# K50 Ultra（diting）临时 root 实机验证记录

**日期**：2026-12-25
**机型**：Redmi K50 Ultra（22081212C / diting / 骁龙8+ Gen 1 SM8475）
**系统**：HyperOS OS1.0.16.0.ULFCNXM（Android 14）
**内核**：`5.10.209-android12-9-00019-g4ea09a298bb4-ab12292661`
**BL**：锁定未解，dm-verity Enforcing（全程未动 boot 分支）
**管理器**：KernelSU v3.3.2，LKM 越狱模式

## 偏移来源（为什么这套地址是对的）

1. **结构体偏移 = matisse（K50 Pro）profile 原样复用**。依据：两个内核的 kallsyms 共 142102 个符号逐一比对完全一致，且 root_user / init_user_ns / init_groups 三个数据地址逐位命中——这是同一份 GKI 内核二进制。
2. **物理地址 = diting 自己推导**：UEFI 内存表给出 DRAM 基址 0x80000000、内核加载位 0xA8000000。
3. **运行日志反验**：成功那次的 `p0 profile` 行打印出与档案完全一致的换算（delta=0x28000000、init_task=ffffff802a79bec0），KASLR slide 解算正常。

## 执行结果（20261225-215613 号运行）

| 阶段 | 结果 |
|---|---|
| W1 SELinux | permissive ✓，Write 1 complete |
| W2 凭据 | 第 1 次：路由成功、写入未生效，验证器如实报 uid=2000；自动重试 → 第 2 次 **child uid = 0**，child is root! |
| W3 | 跳过（adb/shell 路径无 seccomp）|
| 交接 | root 脚本 uid=0 → policy fixup rc=0 → late-load exit=0 |
| 收尾 | KernelSU 模块加载，**SELinux 自动恢复 Enforcing**，native exit=0 |

**内核侧证据**（同一份 dump 里的 dmesg）：整个 boot 零 panic、零 oops、零 BUG；`/proc/modules` 可见 `kernelsu 380928 (O+)`。

## 本日志证明的修复效果

fd 修复（移植自 Haoyu-UT ghostlock-app PR #403）生效的直接证据：

- **修复前**（多台设备 + 本机此前）：W2 路由报 success 但管道被误关，验证静默失败，重试即 panic
- **修复后**（本日志）：W2 第 1 次未生效时，fd 位图两轮操作（`post-select ret=0 ×2`）安全完成、管道完好、验证器如实返回 uid=2000、自动重试命中——**全程无 panic**

## ⚠️ 已知坑：uname 撞车

本内核版本串与 matisse（K50 Pro）逐字节相同，而 v2 profile 的 match 规则没有"机型"档位，**自动匹配无法区分这两台机器**：

- diting 的物理地址（0xA8000000）拿到 K50 Pro 上必 panic（那边是 0x80000000）
- **两台机器都必须手动固定各自的 profile，不要用自动模式**（conf 文件头部有同款警告）
