
下面这张图展示了完整的两级查找：

```mermaid
flowchart TD
    START(["当前寄存器<br/>regs.ip = 绝对 PC"])

    PID["根据 TGID 查询<br/>process_shard_list_table"]
    HAS_LIST{"找到该进程的<br/>shard_list？"}

    START --> PID --> HAS_LIST
    HAS_LIST -->|"否"| FP["没有 DWARF CFI<br/>尝试 FP 回溯"]
    HAS_LIST -->|"是"| FS

    subgraph SHARD["第一级：PC 查找 shard"]
        FS["find_shard(entries, 0, len, PC)"]
        KEY["比较 shard 绝对起始地址<br/>offset + pc_min ≤ PC"]
        RIGHT["记录当前候选 found = mid<br/>继续向右查找"]
        LEFT["起始地址大于 PC<br/>继续向左查找"]
        CANDIDATE["得到最右侧候选 shard_index"]
        RANGE{"范围验证<br/>offset + pc_min ≤ PC<br/>且 PC ＜ offset + pc_max"}

        FS --> KEY
        KEY -->|"成立"| RIGHT --> CANDIDATE
        KEY -->|"不成立"| LEFT --> CANDIDATE
        CANDIDATE --> RANGE
    end

    RANGE -->|"不成立：PC 位于 shard 空洞"| FP
    RANGE -->|"成立"| LOAD

    LOAD["通过 shard_info.id 查询<br/>unwind_entry_shard_table[id]"]
    HAS_SHARD{"找到 entry shard？"}

    LOAD --> HAS_SHARD
    HAS_SHARD -->|"否"| FP
    HAS_SHARD -->|"是"| RELPC

    subgraph ENTRY["第二级：在 shard 内查找 CFI entry"]
        RELPC["计算模块内相对 PC<br/>relative_pc = PC - shard.offset"]
        FE["find_unwind_entry(entries,<br/>entry_start, entry_end, relative_pc)"]
        EKEY["比较 entry.pc ≤ relative_pc"]
        ERIGHT["记录当前候选 entry<br/>继续向右查找"]
        ELEFT["entry.pc 大于 relative_pc<br/>继续向左查找"]
        RESULT["得到最右侧 CFI entry"]

        RELPC --> FE --> EKEY
        EKEY -->|"成立"| ERIGHT --> RESULT
        EKEY -->|"不成立"| ELEFT --> RESULT
    end

    RESULT --> VALID{"找到 entry 且<br/>cfa_type 不是 NO_ENTRY？"}

    VALID -->|"否"| FP
    VALID -->|"是"| STANDARD{"CFI 是否描述<br/>标准 FP 帧？"}

    STANDARD -->|"是"| FPFAST["优先 fp_unwind_step"]
    FPFAST -->|"成功"| NEXT["恢复 caller IP/SP/BP"]
    FPFAST -->|"失败"| DWARF

    STANDARD -->|"否"| DWARF["按照 CFI 计算 CFA<br/>恢复 caller IP/SP/BP"]
    DWARF -->|"成功"| NEXT
    DWARF -->|"失败"| STOP(["停止回溯"])

    FP -->|"成功"| NEXT
    FP -->|"失败"| STOP

    NEXT --> LOOP{"还有栈深度<br/>且 caller IP ≠ 0？"}
    LOOP -->|"是"| START
    LOOP -->|"否"| STOP
```

具体地址示例：

```text
模块装载偏移 offset = 0x7f0000000000
当前绝对 PC          = 0x7f0000001358

relative_pc = PC - offset
            = 0x1358
```

第一级找到 shard：

```text
shard-0: [0x0000, 0x1000)
shard-1: [0x1000, 0x2000)  ← 命中
shard-2: [0x3000, 0x4000)
```

第二级在 `shard-1` 中查找：

```text
entry[0].pc = 0x1000
entry[1].pc = 0x1120
entry[2].pc = 0x1300  ← 最后一个 ≤ 0x1358 的 entry
entry[3].pc = 0x1400
```

所以 `relative_pc = 0x1358` 使用 `entry[2]` 的 CFI 规则：

```text
entry[2] 生效范围约为：

[0x1300, 0x1400)
```

最终执行的可能是：

```text
CFA = SP + 32
caller IP = *(CFA - 8)
caller BP = *(CFA - 16)
caller SP = CFA
```

关键点是：

```text
绝对 PC
  → 查 shard：使用 offset + pc_min/pc_max
  → 转成 relative_pc = PC - offset
  → 查 CFI entry：使用 entry.pc
  → 根据 entry 恢复调用者寄存器
```

`CFI entry` 表示某个 PC 范围内的栈恢复规则，不是方法或汇编函数的唯一标识。

## 1. 文档概要

本文解读 [MR !7610](https://gitlab.yunshan.net/yunshan/deepflow-core/-/merge_requests/7610/diffs)
引入的 Java DWARF/Frame Pointer（FP）混合栈回溯能力。该修改的核心目标是：

> 让同一条用户态调用栈可以逐帧在 DWARF CFI 回溯和 Frame Pointer 回溯之间切换，
> 从而完整采集 Java JIT 代码与 JVM Native 代码组成的混合栈。

相关提交：

- 上游源提交：`aa86833a46ef2e15f48250e745ed7ed6dd0c430f`
- 上游合并提交：`75a3359fb8b3a422992204a01faa9dd7d87c26d7`
- 当前分支 cherry-pick 提交：`05d572b`

该功能解决的是“如何完整获得栈上的 PC 地址”，不是“如何将 PC 解析成函数名”。

```text
内核态 DWARF/FP 混合回溯
    ↓
获得完整 PC 栈
    ↓
用户态符号化
    ├─ Java CodeCache PC → HotSpot JIT Symbolizer
    └─ ELF/SO Native PC  → BCC
```

因此，它和“进程外 HotSpot JIT 符号化”是上下游关系：

- DWARF/FP 混合回溯负责获得 Java JIT 和 Native PC；
- HotSpot JIT Symbolizer 负责将 CodeCache PC 解析成 Java 方法；
- BCC 继续解析 `libjvm.so`、`libc.so` 等 Native 符号。

## 2. 变更范围

MR 共修改 5 个文件：

| 文件 | 作用 |
| --- | --- |
| `agent/src/ebpf/kernel/perf_profiler.bpf.c` | 实现 DWARF/FP 逐帧混合回溯 |
| `agent/src/ebpf/user/unwind_tracer.c` | 取消“Java 进程禁止加载 DWARF 表”的特判 |
| `agent/src/ebpf/test/test_profiler_fp_unwind.py` | 新增 x86_64、AArch64 混合回溯测试 |
| `agent/src/ebpf/test/test_profiler_proc_cache_contracts.py` | 增加 Java 不得绕过 DWARF 选择流程的契约检查 |
| `agent/src/ebpf/test/Makefile` | 将 `test_profiler_fp_unwind` 加入默认测试目标 |

## 3. Java 为什么需要 DWARF + FP 混合回溯

典型 Java 调用栈不是纯 JIT 栈，而是 JIT 代码和 Native 代码交替出现：

```text
Java JIT 方法
libjvm.so Native 函数
Java JIT 方法
libpthread/libc
Java JIT 方法
```

两类代码的回溯条件不同：

- HotSpot JIT CodeCache 通常没有标准 DWARF CFI；
- 使用 `-XX:+PreserveFramePointer` 后，JIT 方法可以通过 FP 链回溯；
- `libjvm.so`、`libc.so` 等 Native 库通常具有 DWARF CFI；
- Native 库可能使用 `-fomit-frame-pointer`，不能可靠地只沿 FP 链回溯。

纯 FP 回溯的问题：

```text
JIT 可以回溯
    ↓
遇到省略 FP 的 Native 函数
    ↓
栈中断或跳帧
```

纯 DWARF 回溯的问题：

```text
Native 可以回溯
    ↓
进入没有 CFI 的 JIT CodeCache
    ↓
栈中断
```

新实现改为每帧独立决策：

```mermaid
flowchart TD
    A["记录当前 PC"] --> B{"当前 PC 有有效 CFI 吗？"}
    B -->|"没有 shard / entry / NoEntry"| C{"允许 FP fallback？"}
    C -->|"是"| D["读取 FP frame record"]
    C -->|"否，V8 交接场景"| Z["停止，保留寄存器给 V8 unwinder"]
    B -->|"有 CFI"| E{"CFI 是否证明这是标准 FP 帧？"}
    E -->|"是"| F["优先执行 FP step"]
    F -->|"FP 读取失败"| G["回退到 DWARF CFI"]
    F -->|"成功"| H["进入调用者帧"]
    E -->|"否"| G
    D -->|"成功"| H
    D -->|"失败"| Z
    G -->|"成功"| H
    G -->|"失败"| Z
    H --> A
```
```
用户态创建 PERF_COUNT_SW_CPU_CLOCK 事件
    ↓
program__attach_perf_event()
    ↓
bpf_attach_perf_event()
    ↓
perf_event_open()
    ↓
CPU 时钟采样触发
    ↓
oncpu_profile(ctx)                 ← 整个 eBPF Perf Event 入口
    ↓
采集进程、线程、CPU、时间等信息
    ↓
extended_interpreter_unwind()
    │
    ├─ 查询 Python 配置
    │    └─ pre_python_unwind()
    │         ├─ 获取 PyThreadState
    │         ├─ 获取当前 Python Frame
    │         └─ Tail Call → python_unwind
    │
    ├─ 查询 Lua/LuaJIT 配置
    │    ├─ 从 uprobe 缓存获取 lua_State*
    │    ├─ 必要时从寄存器恢复 lua_State*
    │    └─ Tail Call → lua_unwind
    │
    ├─ 查询 PHP 配置
    │    ├─ 获取 execute_data
    │    ├─ 保存用户态寄存器
    │    └─ Tail Call → DWARF → php_unwind
    │
    └─ 查询 V8/Node.js 配置
         ├─ 保存用户态寄存器
         └─ Tail Call → DWARF/V8 unwind
   上面没有命中 Python/Lua/PHP/V8
    ↓
查询 process_shard_list_table（eBPF Hash Map 某个进程已经加载了哪些 DWARF/CFI 栈展开数据分片，Key = tgid，Value = process_shard_list_t 这个结构里面有个 shard_info_t entries[1024] 成员， 一个entry是 shard_info_t 保存 entry id, start, end, offset, pc_min, pc_max 看 ①）
    ├─ 有 DWARF 展开表
    │    ↓
    │  get_usermode_regs()
    │    ↓
    │  Tail Call: PROG_DWARF_UNWIND_PE_IDX
    │    ↓
    │  PROGPE(dwarf_unwind)        ← 第二阶段入口
    │    ↓
    │  dwarf_unwind()
    │    ↓
    │  DWARF / FP 混合回溯
    │
    └─ 没有 DWARF 展开表
         ↓
       collect_stack_and_send_output()
         ↓
       bpf_get_stackid() / 普通 FP 栈

备注：

① 
PID
└── process_shard_list
    ├── shard_info 1
    │   ├── 覆盖 PC 范围 [pc_min, pc_max)
    │   └── id → unwind_entry_shard_table[id]
    │       ├── unwind_entry 1
    │       ├── unwind_entry 2
    │       └── ...
    └── shard_info 2
字段含义：
- shard_info.id：用于查询 unwind_entry_shard_table 的 key。
- pc_min/pc_max：该分片覆盖的机器码地址范围。
- entry_start/entry_end：分片中有效的 CFI 条目范围。
- unwind_entry.pc：某条回溯规则开始生效的 PC，不是方法 ID。

```
例如 Java 进程包含：
Java JIT CodeCache       非 Native ELF 区域
libjvm.so                Native ELF
libc.so                  Native ELF
应用依赖的其他 SO         Native ELF

因为 libjvm.so、libc.so 有 CFI 数据，所以 Java 进程也会存在于 process_shard_list_table，因此会进入 PROGPE(dwarf_unwind)。

真正的逐帧判断

进入 dwarf_unwind() 后，才针对每一层的 regs->ip 查找分片：

```
__u32 shard_index =
    find_shard(
        shard_list->entries,
        0,
        shard_list->len,
        regs->ip
    );
```

找到分片后，再查具体的 CFI entry：

```
shard = unwind_entry_shard_table__lookup(&info->id);

index = find_unwind_entry(
    shard->entries,
    shard_info->entry_start,
    shard_info->entry_end,
    regs->ip - shard_info->offset
);
```
```
当前 PC
    ↓
能找到 shard 和 UnwindEntry？
    ├─ 能
    │   ├─ 标准 FP 帧 → 优先 FP step
    │   └─ 非标准帧   → 使用 DWARF CFI
    │
    └─ 不能
        ↓
      认为该 PC 没有可用的 DWARF CFI
        ↓
      尝试 FP fallback
```
`FP fallback` 的核心就是：

> 把当前 `BP/FP` 指向的栈帧记录读出来，从中取得“上一层 BP”和“返回地址”，构造下一层寄存器状态。

代码入口：

```c
if (ue == NULL || ue->cfa_type == CFA_TYPE_NO_ENTRY) {
    if (!allow_fp_fallback || fp_unwind_step(regs) != 0)
        goto finish;

    continue;
}
```

即当前 PC 没有 CFI 时：

```text
当前 PC
  ↓
没有 DWARF entry
  ↓
fp_unwind_step(regs)
  ↓
成功：更新 IP/SP/BP，进入下一轮
失败：停止回溯
```

### 1. 标准 FP 栈帧长什么样

以 x86_64 为例，函数通常执行：

```asm
push %rbp
mov  %rsp, %rbp
```

形成的栈帧：

```text
低地址
                  当前 SP
                    ↓
          ┌──────────────────┐
          │ 当前函数局部变量   │
          ├──────────────────┤
BP + 0 →  │ 上一层 BP         │  saved BP
          ├──────────────────┤
BP + 8 →  │ 返回地址           │  return address
          ├──────────────────┤
BP + 16 → │ 调用者 SP         │  caller SP
          └──────────────────┘
高地址
```

所以只要知道当前 `BP`，就能读取：

```c
previous_bp   = *(uint64_t *)(BP + 0);
return_address = *(uint64_t *)(BP + 8);
```

### 2. `fp_unwind_step()` 实现

```c
static inline __attribute__((always_inline))
int fp_unwind_step(regs_t *regs)
{
    __u64 bp = regs->bp;

#if defined(__aarch64__)
    const __u64 alignment = 16;
#else
    const __u64 alignment = sizeof(__u64);
#endif

    if (bp == 0 ||
        (bp & (alignment - 1)) ||
        bp < regs->sp ||
        bp - regs->sp > FP_UNWIND_MAX_DISTANCE)
        return -1;

    __u64 frame[2] = {};

    if (bpf_probe_read_user(
            frame, sizeof(frame), (void *)bp) != 0)
        return -1;

    __u64 next_bp = frame[0];
    __u64 next_ip = frame[1];

    if (next_ip == 0)
        return -1;

    regs->ip = next_ip;
    regs->sp = bp + 2 * sizeof(__u64);
    regs->bp = next_bp;

#if defined(__aarch64__)
    regs->lr = 0;
#endif

    return 0;
}
```

### 3. 第一步：验证当前 BP

```c
__u64 bp = regs->bp;
```

然后检查。

#### BP 不能是 0

```c
bp == 0
```

`BP == 0` 通常表示：

- 已经到达栈底；
- 没有有效 FP 链；
- 当前寄存器值不可用。

#### BP 必须正确对齐

x86_64：

```text
BP % 8 == 0
```

AArch64：

```text
BP % 16 == 0
```

代码：

```c
bp & (alignment - 1)
```

非零表示未对齐。

#### BP 不能低于 SP

```c
bp < regs->sp
```

用户栈通常从高地址向低地址增长。当前函数的局部变量在 `SP` 和 `BP` 之间，所以通常要求：

```text
SP <= BP
```

#### BP 与 SP 不能距离太远

```c
bp - regs->sp > 1 MiB
```

限制为：

```c
#define FP_UNWIND_MAX_DISTANCE (1ULL << 20)
```

避免错误 BP 指向远离当前栈的位置。

### 4. 第二步：读取 FP record

```c
__u64 frame[2] = {};

bpf_probe_read_user(
    frame,
    sizeof(frame),
    (void *)bp
);
```

一次读取 16 字节：

```text
frame[0] = *(BP + 0) = previous BP
frame[1] = *(BP + 8) = return address
```

对应：

```text
BP
 ↓
┌──────────────────┐
│ frame[0]          │ → next_bp
├──────────────────┤
│ frame[1]          │ → next_ip
└──────────────────┘
```

必须使用 `bpf_probe_read_user()`，因为这里读取的是目标进程用户态栈内存，eBPF 不能直接解引用用户地址。

读取失败立即返回：

```c
return -1;
```

并且不会修改原寄存器。

### 5. 第三步：验证返回地址

```c
if (next_ip == 0)
    return -1;
```

返回地址为 0，通常表示：

- 已到栈底；
- FP 链损坏；
- 当前 BP 并不是真正的帧指针。

这里暂时不验证 `next_bp`，因为下一层可能是省略 FP 的 Native 函数，下一轮可以通过 DWARF 使用 SP 回溯，不一定需要 `next_bp`。

### 6. 第四步：构造调用者寄存器

```c
regs->ip = next_ip;
regs->sp = bp + 16;
regs->bp = next_bp;
```

含义如下。

#### 调用者 IP

```text
caller IP = 当前帧保存的返回地址
```

```c
regs->ip = frame[1];
```

#### 调用者 SP

当前 FP record 占 16 字节：

```text
8 字节 previous BP
8 字节 return address
```

所以：

```c
regs->sp = bp + 16;
```

#### 调用者 BP

```c
regs->bp = frame[0];
```

得到上一层 FP。

### 7. 具体数值示例

回溯前：

```text
regs.ip = 0x7f001100
regs.sp = 0x7fff1000
regs.bp = 0x7fff1080
```

目标进程栈内存：

```text
地址 0x7fff1080 = 0x7fff10c0  ← previous BP
地址 0x7fff1088 = 0x7f002200  ← return address
```

执行：

```c
frame[0] = 0x7fff10c0;
frame[1] = 0x7f002200;
```

更新后：

```text
regs.ip = 0x7f002200
regs.sp = 0x7fff1090
regs.bp = 0x7fff10c0
```

其中：

```text
0x7fff1090 = 0x7fff1080 + 16
```

下一次循环开始时：

```c
add_frame(&state->stack, regs->ip);
```

把 `0x7f002200` 记录为下一层 PC，然后重新判断：

```text
0x7f002200 有 CFI？
    ├─ 有：DWARF 回溯
    └─ 没有：再次 FP fallback
```

### 8. 完整的逐帧过程

```text
当前 JIT PC = 0x7f001100
没有 CFI
    ↓
读取 [BP] 和 [BP+8]
    ↓
得到 Native PC = 0x7f002200
    ↓
下一轮发现 Native PC 有 CFI
    ↓
用 DWARF 恢复调用者
    ↓
得到 JIT PC = 0x7f003300
    ↓
下一轮没有 CFI
    ↓
再次读取 FP record
```

这样就在一条栈中交替执行：

```text
JIT  → FP
Native → DWARF
JIT  → FP
Native → DWARF
```

### 9. AArch64 的区别

AArch64 标准帧通常保存：

```text
[FP + 0] = 上一层 X29/FP
[FP + 8] = 保存的 X30/LR
```

所以同样可以读取两个 64 位字段。

区别是：

- FP 要求 16 字节对齐；
- FP step 后清空 `regs->lr`：

```c
regs->lr = 0;
```

防止下一层错误复用当前帧的 LR，造成重复返回地址。

### 10. 必要条件

Java JIT 没有 CFI 时，FP fallback 要求 JVM 使用真正的 FP 链：

```text
-XX:+PreserveFramePointer
```

如果没有开启该参数，`BP` 可能是：

- 普通通用寄存器值；
- 更早调用者遗留的 BP；
- 看起来合法但会跳帧的地址。

现有的对齐、范围和可读性检查只能降低错误概率，不能证明当前 JIT 方法一定保存了 FP。因此 Java 混合回溯仍然依赖 `-XX:+PreserveFramePointer`。


## 4. `perf_profiler.bpf.c` 详细修改

核心代码位于
[`perf_profiler.bpf.c`](https://gitlab.yunshan.net/yunshan/deepflow-core/-/blob/aa86833a46ef2e15f48250e745ed7ed6dd0c430f/agent/src/ebpf/kernel/perf_profiler.bpf.c#L882)。

### 4.1 增加 FP 最大距离限制

```c
#define FP_UNWIND_MAX_DISTANCE (1ULL << 20)
```

即：

```text
BP - SP <= 1 MiB
```

该限制防止损坏或伪造的 BP 指向距离当前栈顶非常远的位置，用于降低错误读取用户内存的风险。

### 4.2 `dwarf_uses_fp()`：由 CFI 证明标准 FP 帧

```c
bool dwarf_uses_fp(const unwind_entry_t *entry)
{
    if (entry->cfa_type != CFA_TYPE_RBP_OFFSET ||
        entry->cfa_offset != 2 ||
        entry->rbp_type != REG_TYPE_OFFSET ||
        entry->rbp_offset != -2)
        return false;
```

偏移量单位是 8 字节，因此它要求：

```text
CFA = BP + 2 × 8 = BP + 16
保存的上层 BP 位于 CFA - 2 × 8 = BP
```

对应的标准帧布局：

```text
BP + 0   上一层 BP
BP + 8   返回地址
BP + 16  CFA / 调用者 SP
```

AArch64 还要求：

```c
entry->ra_type == RA_TYPE_CFA_OFFSET
entry->ra_offset == -1
```

即返回地址位于 `CFA - 8`。

#### 为什么不能只检查 BP 是否像合法指针

省略 FP 的 Native 函数可能没有修改 BP。此时 BP 中仍保留更早调用者的值，
看起来像一条合法 FP 链，但直接跟随它会跳过当前 Native 帧。

因此：

- 有 CFI 时，必须由 CFI 证明当前帧使用标准 FP；
- CFI 表明当前函数使用 SP 回溯时，必须继续使用 DWARF，不能盲目跟随 BP。

### 4.3 `fp_unwind_step()`：执行一步 FP 回溯

标准 FP record 布局：

```text
regs->bp
    ├── [0] previous_bp
    └── [1] return_address
```

代码首先验证：

```c
if (bp == 0 || (bp & (alignment - 1)) || bp < regs->sp ||
    bp - regs->sp > FP_UNWIND_MAX_DISTANCE)
    return -1;
```

对齐要求：

- x86_64：8 字节；
- AArch64：16 字节。

然后通过一次 `bpf_probe_read_user()` 读取两个 64 位字段：

```c
__u64 frame[2];

bpf_probe_read_user(frame, sizeof(frame), (void *)bp);
```

成功后更新寄存器：

```c
regs->ip = next_ip;
regs->sp = bp + 2 * sizeof(__u64);
regs->bp = next_bp;
```

其含义是：

```text
当前 IP → 当前帧返回地址
当前 SP → 当前 FP record 之后
当前 BP → 上一层 BP
```

#### 失败时不修改寄存器

函数先把数据读入局部变量，所有检查成功后才更新 `regs`。
如果 FP 读取失败，调用方仍可以使用原始寄存器执行 DWARF CFI 回溯：

```c
if (dwarf_uses_fp(ue) && fp_unwind_step(regs) == 0)
    continue;

/* FP 失败后继续使用 DWARF */
```

#### 为什么不立即验证 `next_bp`

下一帧可能是省略 FP 的 Native 函数：

```text
JIT FP 帧
    ↓ FP step
Native omit-FP 帧
    ↓ 应使用基于 SP 的 DWARF CFI
```

此时 `next_bp` 可能不是有效 FP，但下一帧并不需要使用它。
如果立即拒绝，反而会阻断合法的 DWARF 回溯。只有下一帧确实需要 FP 时，才重新验证 BP。

#### AArch64 清空 LR

```c
regs->lr = 0;
```

这可以避免下一帧错误复用当前帧的 Link Register 返回地址，从而避免重复帧或回溯循环。

### 4.4 调整每帧处理顺序：先记录 PC，再查找 CFI

旧逻辑：

```text
查找 DWARF shard
    ↓
找不到则结束
    ↓
找到后才记录当前 PC
```

这意味着 Java JIT PC 因为不在 DWARF shard 中，连当前 JIT PC 都可能不会进入结果栈。

新逻辑：

```c
if (state->stack.len >= PERF_MAX_STACK_DEPTH || regs->ip == 0)
    goto finish;

add_frame(&state->stack, regs->ip);
```

即：

```text
先把当前 PC 放入结果
    ↓
再决定怎样回到调用者
```

因此，即使当前 PC：

- 不属于任何 DWARF shard；
- shard map 缺失；
- 找不到 unwind entry；
- 位于 `CFA_TYPE_NO_ENTRY` 区间；

当前 PC 仍会保留在最终调用栈中。

### 4.5 区分“搜索错误”和“没有 CFI”

旧代码将多种情况都当成回溯结束：

```c
if (shard_index >= UNWIND_SHARDS_PER_PROCESS)
    goto finish;
```

新代码进行更精细的区分。

#### 真正的搜索异常

```c
if (shard_index == LOOP_EXHAUSTED) {
    __sync_fetch_and_add(error_count_ptr, 1);
    goto finish;
}
```

有界二分查找在规定循环次数内没有完成时，才计入错误。

#### 正常没有 CFI 覆盖

以下情况不计入错误：

- 找不到 shard；
- PC 位于 shard 范围外；
- shard map 数据不存在；
- 找不到 unwind entry；
- entry 为 `CFA_TYPE_NO_ENTRY`。

它们统一表示为：

```c
unwind_entry_t *ue = NULL;
```

然后尝试 FP 回溯：

```c
if (ue == NULL || ue->cfa_type == CFA_TYPE_NO_ENTRY) {
    if (!allow_fp_fallback || fp_unwind_step(regs) != 0)
        goto finish;
    continue;
}
```

这是 Java JIT CodeCache PC 进入 FP 回溯的主要路径。

### 4.6 `CFA_TYPE_NO_ENTRY` 语义变化

旧代码：

```c
case CFA_TYPE_NO_ENTRY:
    goto finish;
```

原含义是：

> 没有 CFI，立即结束整条栈。

新含义是：

> 当前 PC 区间没有 DWARF 规则，可以尝试 FP 回溯。

这是整个 MR 最关键的行为变化之一。

### 4.7 有 CFI 时按规则选择 FP 或 DWARF

新逻辑：

```c
if (dwarf_uses_fp(ue) && fp_unwind_step(regs) == 0)
    continue;
```

| 当前帧 | 回溯方式 |
| --- | --- |
| 没有 CFI | 尝试 FP fallback |
| 有 CFI，且 CFI 证明是标准 FP 帧 | 优先 FP；失败后回退 DWARF |
| 有 CFI，但不是标准 FP 帧 | 使用原 DWARF 解析 |

示例：

```text
0x1100 Native，SP-based CFI
    ↓ DWARF
0x2100 Java JIT，无 CFI
    ↓ FP
0x1200 Native，SP-based CFI
    ↓ DWARF
0x2200 Java JIT，无 CFI
    ↓ FP
0x1300 Native
```

最终得到：

```text
0x1100 → 0x2100 → 0x1200 → 0x2200 → 0x1300
```

### 4.8 V8 特殊保护

```c
bool allow_fp_fallback =
    v8_unwind_info_map__lookup(&state->key.tgid) == NULL;
```

如果进程已登记 V8 unwind 信息，则禁止“缺少 CFI 时的通用 FP fallback”。

原因是 V8 JIT 不是普通 FP 栈。后续专用 V8 unwinder 需要使用到达 V8 JIT 帧时的原始：

```text
IP
SP
BP
```

如果通用 FP fallback 先修改这些寄存器，后续 V8 unwinder 将无法正确读取：

- `JSFunction`；
- `SharedFunctionInfo`；
- Bytecode offset；
- V8 EntryFrame。

V8 路径因此保持为：

```text
DWARF 回溯到第一个 V8 JIT PC
    ↓
当前 PC 没有 CFI
    ↓
不执行通用 FP fallback
    ↓
保留当前寄存器
    ↓
交给 v8_unwind()
```

注意：这只禁止缺少 CFI 时的 FP fallback。如果 Native 帧的 CFI 明确证明它是标准 FP 帧，
仍然可以使用 FP 快路径。

### 4.9 深度和 Tail Call 限制

每次 eBPF 程序最多处理 16 帧：

```c
#define STACK_FRAMES_PER_RUN 16
```

最多执行 8 轮：

```c
#define UNWIND_PROG_MAX_RUN 8
```

理论上可处理 128 帧，但实际受 `PERF_MAX_STACK_DEPTH = 127` 限制。
新代码在每次写入前显式检查：

```c
if (state->stack.len >= PERF_MAX_STACK_DEPTH || regs->ip == 0)
    goto finish;
```

如果一轮 16 帧完成后仍未结束，则通过 Tail Call 继续：

```c
if (++state->runs < UNWIND_PROG_MAX_RUN)
    bpf_tail_call(ctx, maps->progs_jmp, jmp_idx);
```

## 5. `unwind_tracer.c` 取消 Java 特判

原代码会直接拒绝为名称为 `java` 的进程加载 DWARF 表：

```c
if (strcmp(exe_name, "java") == 0) {
    free(path);
    return false;
}
```

原因是 Java JIT 代码没有 DWARF，而旧的内核回溯器在没有 CFI 时无法继续。

但 Java 进程不仅有 JIT CodeCache，还会加载：

- `libjvm.so`；
- `libc.so`；
- `libpthread.so`；
- 其他 Native SO。

这些 Native 模块可以提供 DWARF CFI。删除 Java 特判后，同一个 Java 进程可以同时使用：

```text
Native 模块 → DWARF
JIT CodeCache → FP fallback
```

## 6. 配置和生效条件

删除 Java 特判不代表默认开启 DWARF 回溯。当前 `dwarf_disabled` 默认为 `true`，
因此仅合并该 MR 不会自动对 Java 启用混合回溯。

可使用以下配置强制 Java 进程进入 DWARF/FP 混合回溯路径：

```yaml
inputs:
  ebpf:
    profile:
      unwinding:
        dwarf_disabled: false
        dwarf_regex: "^java$"
```

如果 `dwarf_regex` 为空，则由 Frame Pointer 启发式检查决定是否为进程加载 DWARF 表。

对 HotSpot JIT CodeCache，仍建议使用：

```text
-XX:+PreserveFramePointer
```

因为 JIT CodeCache 没有 CFI 时，能否继续回溯取决于 JIT 帧是否真正建立了可追踪的 FP 链。

## 7. 对 On-CPU、Off-CPU 和 Memory Profile 的影响

虽然 `dwarf_unwind()` 定义在 `perf_profiler.bpf.c` 中，但它是共用函数。

On-CPU：

```c
dwarf_unwind(ctx, state, &oncpu_maps, ...);
```

Off-CPU：

```c
dwarf_unwind(ctx, state, &offcpu_maps, ...);
```

Memory Profile：

```c
dwarf_unwind(ctx, state, &memory_maps, ...);
```

因此该修改同时影响：

- `ebpf.profile.on_cpu`；
- `ebpf.profile.off_cpu`；
- `ebpf.profile.memory`。

它可以改善 Off-CPU Java 栈中 Native 阻塞函数和 Java JIT 方法交替出现时的回溯完整性。

但它不负责决定 JIT PC 最终由 BCC 还是 HotSpot JIT Symbolizer 解析；
该决策属于后续用户态符号化路径。

## 8. 测试覆盖

新增的 `test_profiler_fp_unwind.py` 会：

1. 从生产 `perf_profiler.bpf.c` 中提取真实函数；
2. 模拟 BPF map 和用户内存；
3. 将提取出的函数编译成普通 C 测试程序；
4. 分别验证 x86_64 和模拟 AArch64 路径。

测试覆盖：

- shard、entry 或 CFI 缺失时使用 FP；
- Native DWARF 与 JIT FP 交替回溯；
- CFI 证明标准 FP 帧时优先 FP；
- FP 读取失败后回退 DWARF；
- V8 JIT 寄存器交接不被破坏；
- BP 为 0、未对齐、小于 SP、距离超过 1 MiB；
- 用户内存读取失败；
- 返回地址为 0；
- AArch64 LR 清理；
- 127 帧深度和 8 次 Tail Call 边界。

当前分支的验证结果：

```text
[OK] production interleaved DWARF/FP unwinding and bounds  # x86_64
[OK] production interleaved DWARF/FP unwinding and bounds  # AArch64
[OK] profiler 进程缓存生命周期契约
```

需要注意：这是宿主机 C 模拟测试，不是真实内核 verifier、真实 JVM 和真实 eBPF attach 集成测试。
上线前仍建议补充：

- Java 8/17；
- x86_64/AArch64；
- On-CPU/Off-CPU；
- 真实 Native/JIT 交替栈；
- 启用和关闭 `-XX:+PreserveFramePointer` 的对照测试。

## 9. 边界和注意事项

1. 本功能不会为 JIT CodeCache 生成 DWARF CFI，JIT 帧仍依赖 FP fallback。
2. 没有 CFI 时，回溯器只能根据 BP 形态和距离做安全性检查，无法证明当前函数一定保留 FP。
3. 如果 HotSpot JIT 没有启用 `-XX:+PreserveFramePointer`，FP fallback 可能失败或跳帧。
4. `FP_UNWIND_MAX_DISTANCE` 的 1 MiB 限制可能拒绝非常规的大栈帧或特殊用户态栈布局。
5. 只有启用 DWARF 回溯并为目标 Java 进程加载 unwind table 后，逐帧 DWARF/FP 切换才会生效。
6. 该功能会增加 unwind table 内存占用、BPF map 查找和用户内存读取开销，应在实际环境验证 CPU 和内存影响。

## 10. 总结

该 MR 将原来的：

```text
Java JIT 只能使用 FP
Native 代码只能使用 DWARF
遇到另一种代码就停止回溯
```

升级为：

```text
每一帧独立判断
Native 有 CFI          → DWARF
JIT 没有 CFI         → FP fallback
标准 FP CFI          → FP 快路径，失败后回退 DWARF
V8 JIT               → 保留寄存器给专用 unwinder
```

它使 Java JIT + JVM Native 交替调用栈可以在内核态被更完整地采集，
再由用户态 HotSpot JIT Symbolizer 和 BCC 分别解析 Java 与 Native 符号。
