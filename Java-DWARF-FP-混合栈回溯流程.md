## Java DWARF/FP 混合栈回溯流程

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