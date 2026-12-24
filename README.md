### Link YU (`ulinkcode`)

Cyberspace Security undergraduate at **Sichuan University**. Focusing on C/C++ system internals, structure-aware fuzzing, vulnerability research, and the underlying security of AI runtimes.

#### Featured Project
- **[MutForge](https://github.com/ulinkcode/mutforge)** (`C++20`, zero external dependencies) — Native-speed structure-aware fuzzing (`LLVMFuzzerCustomMutator` / AFL++), Clang AST IR extraction, `llvm-cov` frontier slicing, deterministic ASan crash proving (`verify-patch`), and a stdio MCP server as verifiable execution infra for AI coding agents.

#### Published Security Advisories
- **ZLMediaKit/ZLMediaKit** — [GHSA-5q5x-fc64-895f](https://github.com/ZLMediaKit/ZLMediaKit/security/advisories/GHSA-5q5x-fc64-895f) (`High`): SRT passphrase authentication and encryption bypass via `NO_SEK` KeyMaterial (`KK=0`) and unvalidated KeyMaterial lengths.

#### Selected Upstream Contributions
- **AFLplusplus/AFLplusplus** — [#2973](https://github.com/AFLplusplus/AFLplusplus/pull/2973): Match `ck_strdup` / `ck_free` allocator usage and guard `unlink(NULL)` in `afl-showmap`, `afl-cmin`, and `afl-tmin`.
- **FreeRDP/FreeRDP** — [#14694](https://github.com/FreeRDP/FreeRDP/pull/14694): Enforce exact simple NDR length when `min == 0` in smartcard utils.
- **radareorg/radare2** — [#27940](https://github.com/radareorg/radare2/pull/27940): Fix x86 `IRET` / `IRETD` / `IRETQ` and `SYSRET` stack effects, ESIL, and memory access metadata across Capstone and Zydis plugins.
- **e-m-b-a/emba** — [#2264](https://github.com/e-m-b-a/emba/pull/2264) & [#2276](https://github.com/e-m-b-a/emba/pull/2276): Verify and replace untrusted emulator binaries inside firmware rootfs in `S115` (CWE-426), plus input sanitization and regression tests in `L10/helpers`.
- **bethington/ghidra-mcp** — [#725](https://github.com/bethington/ghidra-mcp/pull/725): Include struct field comments in `get_struct_layout`.

#### Areas of Interest
- Automated fuzzing, coverage-guided harnesses, and deterministic crash verification
- Memory safety and binary/protocol parsing in C/C++ libraries and toolchains
- Security of AI inference runtimes, execution sandboxes, and edge/IoV systems

Contact: `yulinke2025@outlook.com`
