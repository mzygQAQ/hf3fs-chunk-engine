# hf3fs-chunk-engine

从 DeepSeek 开源项目 [3FS](https://github.com/deepseek-ai/3FS) 中独立抽离出来的 Rust **Chunk Engine**，可直接在其他 Rust 项目中作为库使用。

它是一套面向本地存储的「块分配器 + 元数据持久化引擎」：负责在磁盘上分配/回收固定大小的 chunk，用 RocksDB 原子持久化分配事件与元数据，并通过内存引用计数保证读写并发安全与崩溃恢复。

## 来龙去脉

- **来源**：`deepseek-ai/3FS` 仓库的 `src/storage/chunk_engine`（抽离时上游 HEAD 为 `721c286`），许可证 MIT。
- **为什么能独立**：3FS 整体编译要求 Clang 18 + Rust 1.95+，构建链路很重；但 `chunk_engine` 本身是一个纯 Rust crate，24 个直接依赖全部来自 crates.io，不依赖 3FS 内任何其他 Rust crate，也不依赖 3FS 的 C++ 源码。其 `build.rs` 仅调用 `cxx_build::bridge("src/cxx.rs")`，`cxx::bridge` 里只有 `extern "Rust"`（导出接口给 3FS 的 C++ 层调用），没有反向的 `extern "C++"` 依赖。
- **抽离时的最小改动**（尽量保持与上游一致）：
  1. 仅修改 `Cargo.toml` 三处元数据：增加 `[workspace]` 使其自成项目根，把 `authors.workspace` / `license.workspace` 替换为字面值；`[package] name` 仍为 `chunk_engine`，**源码零改动**。
  2. 附带从 3FS 根目录复制并裁剪的 `Cargo.lock`，并把其中已被 crates.io yank 的 `spin 0.10.0` 升级为未 yank 的 `spin 0.10.1`（`crc-fast 1.10.0` 要求 `spin = "^0.10.0"`，兼容 0.10.1）。因此无论在线、离线还是作为 Git 依赖从零解析，都不会再遇到 `version 0.10.0 is yanked` 错误。
  3. 原英文 README 移至 `docs/UPSTREAM_README.md`，本文件改为中文说明；另附上游 `LICENSE`。
- **验证结果**：`cargo check --offline --lib` 通过；`cargo test --offline` 全量通过（392 passed / 0 failed / 1 ignored，23 个测试套件）。`src/`、`examples/`、`tests/`、`benches/` 与上游逐文件一致（`diff -rq` 无差异）。

## 架构与特性

- **Allocator**：以 64KiB / 128KiB / … / 64MiB 等 size class 组织 chunk，每 256 个 chunk 为一个 Group，用 256-bit bitset 管理占用；后台线程负责预留 active group 与碎片整理（compact）。
- **MetaStore**：基于 RocksDB，维护 `chunk_id -> chunk_meta`、`group_id -> group_state`（利用 MergeOp 原子更新）、`chunk_pos -> chunk_id` 三套映射，使用 WriteBatch 保证元数据与分配事件原子提交。
- **Engine**：元数据 LRU 缓存 + `Arc<Chunk>` 引用计数；读操作持有 `Arc<Chunk>` 期间，对应物理位置不会被复用，支持写时复制（CoW）、追加、截断、内联小数据、崩溃恢复与后台回填。
- **两种产物**：`crate-type = ["lib", "staticlib"]`，既能作为 Rust crate 使用，也能产出静态库配合 `cxx` 桥接供 C++ 调用。

更多中文设计文档见 `docs/`：
- `docs/sync-pagination.md`：连续数据同步 / 元数据分页
- `docs/query-chunks.md`：透明 chunk ID 与范围查询
- `docs/continuous-stress.md`：持续读写与 GC 压测

## 环境要求

- Rust **1.95+**（本仓库使用 1.100.1，`Cargo.lock` 为 v4 格式）
- Linux（使用了 `io_uring` / Direct I/O 相关系统调用）
- C++ 编译器与 `libclang`（`sfzhou-librocksdb-sys` 需要编译 RocksDB 并用 bindgen 生成绑定；Ubuntu 24.04 上 `clang-18` + `libclang-18` + `g++` 即可）

## 用法

### 1. 作为项目依赖

在目标项目的 `Cargo.toml` 中加入：

```toml
[dependencies]
chunk_engine = { path = "../hf3fs-chunk-engine" }
```

也可直接通过 Git 依赖引入，从零解析会自动选用未 yank 的 `spin 0.10.1`，无需额外配置 `patch` 或携带本仓库的 `Cargo.lock`。

```toml
[dependencies]
chunk_engine = { git = "https://github.com/mzygQAQ/hf3fs-chunk-engine" }
```

### 2. Rust 最小示例

```rust
use chunk_engine::{Engine, EngineConfig};

fn main() -> anyhow::Result<()> {
    let config = EngineConfig {
        path: "/tmp/my-chunk-engine".into(),
        create: true,
        prefix_len: 4,
        ..Default::default()
    };
    let engine = Engine::open(&config)?;

    let id = b"my-chunk-1";
    let data = b"hello, chunk engine";
    engine.write(id, data, 0, 0)?; // 第 4 个参数为 CRC32C 校验和，生产环境建议真实计算

    if let Some(chunk) = engine.get(id)? {
        let mut buf = vec![0u8; chunk.meta().length as usize];
        chunk.pread(&mut buf, 0, false)?;
        assert_eq!(&buf, data);
    }
    Ok(())
}
```

更多实际用法可直接参考 `examples/`：`chunk_inspect.rs`（元数据检查）、`chunk_viewer.rs`（写年龄分布）、`chunk_recovery_test.rs`、`chunk_verify.rs`、`engine_load.rs` 等。

### 3. 运行示例与测试

```bash
# 打开已有引擎并打印统计信息
cargo run --release --example engine_load -- /path/to/engine/data

# 扫描元数据目录，统计非内联 chunk 的写年龄分布
cargo run --release --example chunk_viewer -- /path/to/engine/meta --prefix-len 4

# 运行全部测试
cargo test --offline
```

国内环境建议配置 [RsProxy](https://rsproxy.cn/) 稀疏索引源（`~/.cargo/config.toml`）：

```toml
[source.crates-io]
replace-with = "rsproxy-sparse"

[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
```

## 许可

MIT，版权归 DeepSeek 所有，详见 [LICENSE](./LICENSE)。本仓库仅做抽离与文档补充，未修改上游源代码。
