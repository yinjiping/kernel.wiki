<html>
<body>
<!--StartFragment--><html><head></head><body><p><span>MR </span><a href="https://gitlab.yunshan.net/yunshan/deepflow-core/-/merge_requests/7610/diffs"><span><span><span>!7610</span></span></span></a><span> 的核心目标是：</span></p><blockquote><p><span>让同一条用户态调用栈可以逐帧在 DWARF CFI 回溯和 Frame Pointer 回溯之间切换，从而正确采集 Java JIT + JVM Native 混合栈。</span></p></blockquote><p><span>源提交为 </span><code dir="ltr">aa86833</code><span>，合并提交为 </span><code dir="ltr">75a3359</code><span>。</span></p><h2><span>一、MR 整体修改</span></h2><p><span>共修改 5 个文件：</span></p><div><div><div>
文件 | 作用
-- | --
perf_profiler.bpf.c | 实现 DWARF/FP 逐帧混合回溯
unwind_tracer.c | 取消“Java 禁止加载 DWARF 表”的限制
test_profiler_fp_unwind.py | 新增 x86_64、AArch64 混合回溯测试
test_profiler_proc_cache_contracts.py | 保证以后不能重新加入 Java 特判
test/Makefile | 将新测试加入测试目标

</div></div></div><p><span>例如：</span></p><pre dir="ltr"><code>0x1100 Native，SP-based CFI
    ↓ DWARF
0x2100 Java JIT，无 CFI
    ↓ FP
0x1200 Native，SP-based CFI
    ↓ DWARF
0x2200 Java JIT，无 CFI
    ↓ FP
0x1300 Native</code></pre><p><span>最终得到完整的交替栈：</span></p><pre dir="ltr"><code>0x1100 → 0x2100 → 0x1200 → 0x2200 → 0x1300</code></pre><hr><h2><span>3.8 V8 特殊保护</span></h2><pre dir="ltr"><code>bool allow_fp_fallback =
    v8_unwind_info_map__lookup(&amp;state-&gt;key.tgid) == NULL;</code></pre><p><span>如果进程已经登记了 V8 unwind 信息，就禁止“没有 CFI时的通用 FP fallback”。</span></p><p><span>原因是 V8 JIT 不是普通 FP 栈。后续专用 V8 unwinder 需要使用到达 V8 JIT 帧时的原始：</span></p><pre dir="ltr"><code>IP
SP
BP</code></pre><p><span>如果通用 FP fallback 先修改这些寄存器，后面的 V8 unwinder 就无法找到：</span></p><ul><li><span>JSFunction；</span></li><li><span>SharedFunctionInfo；</span></li><li><span>Bytecode offset；</span></li><li><span>V8 EntryFrame。</span></li></ul><p><span>所以 V8 路径是：</span></p><pre dir="ltr"><code>DWARF 走到第一个 V8 JIT PC
    ↓
没有 CFI
    ↓
不执行通用 FP fallback
    ↓
保留当前寄存器
    ↓
交给 v8_unwind()</code></pre><p><span>注意：它只禁止“缺少 CFI时的 FP fallback”。如果 Native 帧的 CFI 明确证明它是标准 FP 帧，仍然可以使用 FP 快路径。</span></p><hr><h2><span>3.9 深度和 Tail Call 限制</span></h2><p><span>每次执行最多处理：</span></p><pre dir="ltr"><code>#define STACK_FRAMES_PER_RUN 16</code></pre><p><span>最多进行：</span></p><pre dir="ltr"><code>#define UNWIND_PROG_MAX_RUN 8</code></pre><p><span>理论处理能力为 128 帧，但实际受：</span></p><pre dir="ltr"><code>PERF_MAX_STACK_DEPTH = 127</code></pre><p><span>限制。</span></p><p><span>新代码在每次写入之前显式检查：</span></p><pre dir="ltr"><code>if (state-&gt;stack.len &gt;= PERF_MAX_STACK_DEPTH || regs-&gt;ip == 0)
    goto finish;</code></pre><p><span>避免 FP fallback 增加后越过栈数组边界。</span></p><p><span>如果一轮 16 帧还没有完成，则继续 Tail Call：</span></p><pre dir="ltr"><code>if (++state-&gt;runs &lt; UNWIND_PROG_MAX_RUN)
    bpf_tail_call(...);</code></pre><hr><h1><span>四、</span><code dir="ltr">unwind_tracer.c</code><span> 为什么删除 Java 特判</span></h1><p><span>原代码：</span></p><pre dir="ltr"><code>if (strcmp(exe_name, "java") == 0) {
    free(path);
    return false;
}</code></pre><p><span>原来的理由是：</span></p><blockquote><p><span>Java JIT 没有 DWARF，所以 Java 不支持 DWARF unwind。</span></p></blockquote><p><span>这个判断过于粗糙，因为 Java 进程不仅有 JIT CodeCache，也有：</span></p><ul><li><code dir="ltr">libjvm.so</code></li><li><code dir="ltr">libc.so</code></li><li><code dir="ltr">libpthread.so</code></li><li><span>其他 Native SO</span></li></ul><p><span>这些 Native 模块有 DWARF CFI。</span></p><p><span>现在删除该判断以后，Java 也可以加载 Native 模块的 unwind table：</span></p><pre dir="ltr"><code>Native 模块 → DWARF
JIT CodeCache → FP fallback</code></pre><p><span>但它仍受正常配置控制：</span></p><pre dir="ltr"><code>inputs:
  ebpf:
    profile:
      unwinding:
        dwarf_disabled: false
        dwarf_regex: "^java$"</code></pre><p><span>当前 </span><code dir="ltr">dwarf_disabled</code><span> 默认仍然是 </span><code dir="ltr">true</code><span>，所以仅合并 MR 并不会自动启用 Java 混合回溯。</span></p><p><span>如果 </span><code dir="ltr">dwarf_regex</code><span> 为空，则由启发式检查决定是否加载 DWARF。设置 </span><code dir="ltr">^java$</code><span> 可以强制 Java 进入该路径。</span></p><hr><h1><span>五、对 On-CPU、Off-CPU、Memory 的影响</span></h1><p><span>虽然函数定义在 </span><code dir="ltr">perf_profiler.bpf.c</code><span>，但它是共用函数。</span></p><p><span>On-CPU：</span></p><pre dir="ltr"><code>dwarf_unwind(ctx, state, &amp;oncpu_maps, ...);</code></pre><p><span>Off-CPU：</span></p><pre dir="ltr"><code>dwarf_unwind(ctx, state, &amp;offcpu_maps, ...);</code></pre><p><span>Memory：</span></p><pre dir="ltr"><code>dwarf_unwind(ctx, state, &amp;memory_maps, ...);</code></pre><p><span>因此这个修改同时影响：</span></p><ul><li><code dir="ltr">ebpf.profile.on_cpu</code></li><li><code dir="ltr">ebpf.profile.off_cpu</code></li><li><code dir="ltr">ebpf.profile.memory</code></li></ul><p><span>这也是它对前面 Off-CPU Java 栈问题有价值的地方：Off-CPU 在 Native 阻塞函数和 Java JIT 方法之间切换时，不再只能依赖纯 FP 或纯 DWARF。</span></p><p><span>但它不会决定 JIT PC 最后由 BCC 还是 HotSpot symbolizer 解析，那属于后续用户态符号化路径。</span></p><hr><h1><span>六、新增测试覆盖了什么</span></h1><p><span>新增的 </span><code dir="ltr">test_profiler_fp_unwind.py</code><span> 不是简单检查源代码字符串，而是：</span></p><ol start="1"><li><span>从生产 </span><code dir="ltr">perf_profiler.bpf.c</code><span> 提取真实函数；</span></li><li><span>模拟 BPF map 和用户内存；</span></li><li><span>编译成普通 C 测试程序；</span></li><li><span>分别测试 x86_64 和模拟 AArch64 逻辑。</span></li></ol><p><span>主要测试场景：</span></p><ul><li><span>shard/entry/CFI 缺失时使用 FP；</span></li><li><span>Native DWARF 与 JIT FP 交替回溯；</span></li><li><span>CFI 证明标准 FP 时优先 FP；</span></li><li><span>FP 读取失败后回退 DWARF；</span></li><li><span>V8 JIT 寄存器交接不被破坏；</span></li><li><span>BP 为 0、未对齐、小于 SP、距离超过 1 MiB；</span></li><li><span>用户内存读取失败；</span></li><li><span>返回地址为 0；</span></li><li><span>AArch64 LR 清理；</span></li><li><span>127 帧深度和 8 次 Tail Call 边界。</span></li></ul><p><span>需要注意：这是宿主机 C 模拟测试，不是真实内核 verifier、真实 JVM 和真实 eBPF attach 集成测试。上线前仍应补 Java 8/17、x86_64/AArch64 的实际混合栈验证。</span></p><h2><span>最终总结</span></h2><p><span>这个 MR 把原来的：</span></p><pre dir="ltr"><code>Java 只能使用 FP
Native 只能使用 DWARF
遇到另一种代码就停止</code></pre><p><span>升级为：</span></p><pre dir="ltr"><code>每一帧单独判断
Native 有 CFI → DWARF
JIT 没有 CFI → FP
标准 FP CFI → FP 快路径，失败再回退 DWARF
V8 JIT → 保留寄存器交给专用 unwinder</code></pre><p><span>对于 HotSpot，仍建议使用：</span></p><pre dir="ltr"><code>-XX:+PreserveFramePointer</code></pre><p><span>因为 JIT CodeCache 没有 CFI时，能否继续回溯取决于 JIT 帧是否真正建立了标准 FP 链。</span></p></body></html><!--EndFragment-->
</body>
</html>MR [[!7610](https://gitlab.yunshan.net/yunshan/deepflow-core/-/merge_requests/7610/diffs)](https://gitlab.yunshan.net/yunshan/deepflow-core/-/merge_requests/7610/diffs) 的核心目标是：

> 让同一条用户态调用栈可以逐帧在 DWARF CFI 回溯和 Frame Pointer 回溯之间切换，从而正确采集 Java JIT + JVM Native 混合栈。

源提交为 `aa86833`，合并提交为 `75a3359`。

## 一、MR 整体修改

共修改 5 个文件：

| 文件 | 作用 |
| --- | --- |
| `perf_profiler.bpf.c` | 实现 DWARF/FP 逐帧混合回溯 |
| `unwind_tracer.c` | 取消“Java 禁止加载 DWARF 表”的限制 |
| `test_profiler_fp_unwind.py` | 新增 x86_64、AArch64 混合回溯测试 |
| `test_profiler_proc_cache_contracts.py` | 保证以后不能重新加入 Java 特判 |
| `test/Makefile` | 将新测试加入测试目标 |

它解决的不是 Java 符号解析，而是 Java 栈地址采集：

```text
内核混合回溯
    ↓
获得完整 PC 栈
    ↓
用户态符号化
    ├─ Java CodeCache PC → HotSpot JIT Symbolizer
    └─ ELF/SO Native PC  → BCC
```

因此它和我们实现的“进程外 HotSpot JIT 符号化”是上下游关系：

- 这个 MR 负责把 Java JIT 和 Native PC 尽可能完整地采集出来；
- HotSpot symbolizer 负责把其中的 JIT PC 解析成 Java 方法。

---

## 二、为什么 Java 需要 DWARF + FP 混合回溯

典型 Java 栈不是纯 JIT 栈，可能长这样：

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
- `libjvm.so`、`libc.so` 等 Native 库有 DWARF CFI；
- Native 库可能使用 `-fomit-frame-pointer`，不能可靠地只沿 FP 链回溯。

原来只能选择其中一种：

```text
纯 FP：
JIT 可以回溯
    ↓
遇到省略 FP 的 Native 函数
    ↓
栈中断或跳帧
```

```text
纯 DWARF：
Native 可以回溯
    ↓
进入没有 CFI 的 JIT CodeCache
    ↓
栈中断
```

修改后变为逐帧决策：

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

---

# 三、`[perf_profiler.bpf.c](https://gitlab.yunshan.net/yunshan/deepflow-core/-/blob/aa86833a46ef2e15f48250e745ed7ed6dd0c430f/agent/src/ebpf/kernel/perf_profiler.bpf.c#L882)` 详细修改

核心改动位于 [perf_profiler.bpf.c](https://gitlab.yunshan.net/yunshan/deepflow-core/-/blob/aa86833a46ef2e15f48250e745ed7ed6dd0c430f/agent/src/ebpf/kernel/perf_profiler.bpf.c#L882)。

## 3.1 增加 FP 最大距离限制

```c
#define FP_UNWIND_MAX_DISTANCE (1ULL << 20)
```

即当前：

```text
BP - SP <= 1 MiB
```

它防止损坏或伪造的 BP 指向距离当前栈顶非常远的位置。

该限制和其他检查共同用于降低错误读用户内存的风险。

---

## 3.2 `dwarf_uses_fp()`：由 CFI 判断是否真的是标准 FP 帧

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

也就是标准帧布局：

```text
BP + 0   上一层 BP
BP + 8   返回地址
BP + 16  CFA / 调用者 SP
```

AArch64 还增加：

```c
entry->ra_type == RA_TYPE_CFA_OFFSET
entry->ra_offset == -1
```

即返回地址必须位于：

```text
CFA - 8
```

### 为什么不能只看 BP 是否像一个合法指针

省略 FP 的 Native 函数可能没有修改 BP。此时 BP 中仍保留更早调用者的值，看起来像一条合法 FP 链，但直接跟随它会跳过当前 Native 帧。

因此：

- 有 CFI 时，必须由 CFI 证明当前帧使用标准 FP；
- CFI 表明当前函数使用 SP 回溯时，必须继续使用 DWARF，不能盲目跟 BP。

---

## 3.3 `fp_unwind_step()`：执行一步 FP 回溯

核心数据布局：

```text
regs->bp
    ├── [0] previous_bp
    └── [1] return_address
```

代码先进行检查：

```c
if (bp == 0 ||
    bp 未正确对齐 ||
    bp < regs->sp ||
    bp - regs->sp > 1MiB)
    return -1;
```

对齐要求：

- x86_64：8 字节；
- AArch64：16 字节。

然后一次读取两个 64 位字段：

```c
__u64 frame[2];

bpf_probe_read_user(frame, sizeof(frame), (void *)bp);
```

成功后更新寄存器：

```c
regs->ip = next_ip;
regs->sp = bp + 16;
regs->bp = next_bp;
```

也就是：

```text
当前 IP → 当前帧返回地址
当前 SP → 当前 FP record 之后
当前 BP → 上一层 BP
```

### 失败时不修改寄存器

函数先把数据读到局部变量，所有检查成功后才更新 `regs`。

所以如果 FP 读取失败，调用方仍可以用原始寄存器执行 DWARF CFI 回溯：

```c
if (dwarf_uses_fp(ue) && fp_unwind_step(regs) == 0)
    continue;

/* FP 失败后继续走 DWARF */
```

### 为什么不立即验证 `next_bp`

代码只验证当前 BP，不立即验证读出来的 `next_bp`。

原因是下一帧可能是省略 FP 的 Native 函数：

```text
JIT FP 帧
    ↓ FP step
Native omit-FP 帧
    ↓ 应使用基于 SP 的 DWARF CFI
```

此时 `next_bp` 可能不是一个有效 FP，但下一帧根本不需要使用它。如果立即拒绝，反而会阻断合法的 DWARF 回溯。

只有下一帧确实要再次使用 FP 时，才重新验证 BP。

### AArch64 清空 LR

```c
regs->lr = 0;
```

避免下一帧错误复用当前帧的 Link Register 返回地址，产生重复帧或错误循环。

---

## 3.4 调整每帧处理顺序：先记录 PC，再查 CFI

旧逻辑：

```text
查找 DWARF shard
    ↓
找不到则结束
    ↓
找到后才记录当前 PC
```

这意味着 Java JIT PC 因为不在 DWARF shard 中，连当前 JIT PC 都可能不进入结果栈。

新逻辑：

```c
if (state->stack.len >= PERF_MAX_STACK_DEPTH || regs->ip == 0)
    goto finish;

add_frame(&state->stack, regs->ip);
```

变成：

```text
先把当前 PC 放进结果
    ↓
再决定怎样回到调用者
```

所以即使当前 PC：

- 不属于任何 DWARF shard；
- shard map 缺失；
- 找不到 unwind entry；
- 位于 `CFA_TYPE_NO_ENTRY` 区间；

当前 PC 仍然会保留在最终调用栈中。

---

## 3.5 区分“搜索错误”和“没有 CFI”

旧代码把很多情况都当成结束：

```c
if (shard_index >= UNWIND_SHARDS_PER_PROCESS)
    goto finish;
```

新代码进行更细的区分。

### 真正的搜索异常

```c
if (shard_index == LOOP_EXHAUSTED) {
    error_count++;
    goto finish;
}
```

有界二分查找在规定循环次数内没有完成，才计入错误。

### 正常没有覆盖

以下情况不计入错误：

- 找不到 shard；
- PC 位于 shard 范围外；
- shard map 数据不存在；
- 找不到 unwind entry；
- entry 为 `CFA_TYPE_NO_ENTRY`。

它们统一表现为：

```c
unwind_entry_t *ue = NULL;
```

然后尝试 FP：

```c
if (ue == NULL || ue->cfa_type == CFA_TYPE_NO_ENTRY) {
    if (!allow_fp_fallback || fp_unwind_step(regs) != 0)
        goto finish;
    continue;
}
```

这正是 Java JIT CodeCache 的主要入口。

---

## 3.6 `CFA_TYPE_NO_ENTRY` 语义变化

旧代码：

```c
case CFA_TYPE_NO_ENTRY:
    goto finish;
```

原来的含义是：

> 没有 CFI，立即结束整条栈。

修改后它表示：

> 当前 PC 区间没有 DWARF 规则，可以尝试 FP 回溯。

这是整个 MR 最关键的行为变化之一。

---

## 3.7 有 CFI 时，按规则选择 FP 或 DWARF

新逻辑：

```c
if (dwarf_uses_fp(ue) && fp_unwind_step(regs) == 0)
    continue;
```

行为分三种：

| 当前帧 | 回溯方式 |
| --- | --- |
| 没有 CFI | 尝试 FP fallback |
| 有 CFI，且 CFI 证明是标准 FP 帧 | 优先 FP；失败后回退 DWARF |
| 有 CFI，但不是标准 FP 帧 | 使用原来的 DWARF 解析 |

例如：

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

最终得到完整的交替栈：

```text
0x1100 → 0x2100 → 0x1200 → 0x2200 → 0x1300
```

---

## 3.8 V8 特殊保护

```c
bool allow_fp_fallback =
    v8_unwind_info_map__lookup(&state->key.tgid) == NULL;
```

如果进程已经登记了 V8 unwind 信息，就禁止“没有 CFI时的通用 FP fallback”。

原因是 V8 JIT 不是普通 FP 栈。后续专用 V8 unwinder 需要使用到达 V8 JIT 帧时的原始：

```text
IP
SP
BP
```

如果通用 FP fallback 先修改这些寄存器，后面的 V8 unwinder 就无法找到：

- JSFunction；
- SharedFunctionInfo；
- Bytecode offset；
- V8 EntryFrame。

所以 V8 路径是：

```text
DWARF 走到第一个 V8 JIT PC
    ↓
没有 CFI
    ↓
不执行通用 FP fallback
    ↓
保留当前寄存器
    ↓
交给 v8_unwind()
```

注意：它只禁止“缺少 CFI时的 FP fallback”。如果 Native 帧的 CFI 明确证明它是标准 FP 帧，仍然可以使用 FP 快路径。

---

## 3.9 深度和 Tail Call 限制

每次执行最多处理：

```c
#define STACK_FRAMES_PER_RUN 16
```

最多进行：

```c
#define UNWIND_PROG_MAX_RUN 8
```

理论处理能力为 128 帧，但实际受：

```c
PERF_MAX_STACK_DEPTH = 127
```

限制。

新代码在每次写入之前显式检查：

```c
if (state->stack.len >= PERF_MAX_STACK_DEPTH || regs->ip == 0)
    goto finish;
```

避免 FP fallback 增加后越过栈数组边界。

如果一轮 16 帧还没有完成，则继续 Tail Call：

```c
if (++state->runs < UNWIND_PROG_MAX_RUN)
    bpf_tail_call(...);
```

---

# 四、`unwind_tracer.c` 为什么删除 Java 特判

原代码：

```c
if (strcmp(exe_name, "java") == 0) {
    free(path);
    return false;
}
```

原来的理由是：

> Java JIT 没有 DWARF，所以 Java 不支持 DWARF unwind。

这个判断过于粗糙，因为 Java 进程不仅有 JIT CodeCache，也有：

- `libjvm.so`
- `libc.so`
- `libpthread.so`
- 其他 Native SO

这些 Native 模块有 DWARF CFI。

现在删除该判断以后，Java 也可以加载 Native 模块的 unwind table：

```text
Native 模块 → DWARF
JIT CodeCache → FP fallback
```

但它仍受正常配置控制：

```yaml
inputs:
  ebpf:
    profile:
      unwinding:
        dwarf_disabled: false
        dwarf_regex: "^java$"
```

当前 `dwarf_disabled` 默认仍然是 `true`，所以仅合并 MR 并不会自动启用 Java 混合回溯。

如果 `dwarf_regex` 为空，则由启发式检查决定是否加载 DWARF。设置 `^java$` 可以强制 Java 进入该路径。

---

# 五、对 On-CPU、Off-CPU、Memory 的影响

虽然函数定义在 `perf_profiler.bpf.c`，但它是共用函数。

On-CPU：

```c
dwarf_unwind(ctx, state, &oncpu_maps, ...);
```

Off-CPU：

```c
dwarf_unwind(ctx, state, &offcpu_maps, ...);
```

Memory：

```c
dwarf_unwind(ctx, state, &memory_maps, ...);
```

因此这个修改同时影响：

- `ebpf.profile.on_cpu`
- `ebpf.profile.off_cpu`
- `ebpf.profile.memory`

这也是它对前面 Off-CPU Java 栈问题有价值的地方：Off-CPU 在 Native 阻塞函数和 Java JIT 方法之间切换时，不再只能依赖纯 FP 或纯 DWARF。

但它不会决定 JIT PC 最后由 BCC 还是 HotSpot symbolizer 解析，那属于后续用户态符号化路径。

---

# 六、新增测试覆盖了什么

新增的 `test_profiler_fp_unwind.py` 不是简单检查源代码字符串，而是：

1. 从生产 `perf_profiler.bpf.c` 提取真实函数；
2. 模拟 BPF map 和用户内存；
3. 编译成普通 C 测试程序；
4. 分别测试 x86_64 和模拟 AArch64 逻辑。

主要测试场景：

- shard/entry/CFI 缺失时使用 FP；
- Native DWARF 与 JIT FP 交替回溯；
- CFI 证明标准 FP 时优先 FP；
- FP 读取失败后回退 DWARF；
- V8 JIT 寄存器交接不被破坏；
- BP 为 0、未对齐、小于 SP、距离超过 1 MiB；
- 用户内存读取失败；
- 返回地址为 0；
- AArch64 LR 清理；
- 127 帧深度和 8 次 Tail Call 边界。

需要注意：这是宿主机 C 模拟测试，不是真实内核 verifier、真实 JVM 和真实 eBPF attach 集成测试。上线前仍应补 Java 8/17、x86_64/AArch64 的实际混合栈验证。

## 最终总结

这个 MR 把原来的：

```text
Java 只能使用 FP
Native 只能使用 DWARF
遇到另一种代码就停止
```

升级为：

```text
每一帧单独判断
Native 有 CFI → DWARF
JIT 没有 CFI → FP
标准 FP CFI → FP 快路径，失败再回退 DWARF
V8 JIT → 保留寄存器交给专用 unwinder
```

对于 HotSpot，仍建议使用：

```text
-XX:+PreserveFramePointer
```

因为 JIT CodeCache 没有 CFI时，能否继续回溯取决于 JIT 帧是否真正建立了标准 FP 链。

