# R-1 PersistentStore / ActiveStore 对照 · 摘要

- run-id: stageb-phasea-20261228-2135
- schema: firewall-canonical-v2.1; schema_manifest_sha256: `2f1e061417ba03c6aa34d085b46980dc5b43685ac0a8a3b2bd6b8b6b10f6a64a`
- PersistentStore: count=677；base/filter/full = `557d1dbc0de3d716c241041373defb3a40c89a19ed8253ada2cd1a5312b79ce9` / `e8943f6ebe204aa756f48a545cd26d1766abe4ce3b686a9ea455a823197edccc` / `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89`
- ActiveStore: count=677；base/filter/full = `b626bf4d717514391893756b50ce4436df97658b29d6fa41576f164a66434e8e` / `6bb0cdd802d489584bd1cf313e2e5f2091c6e1df60706220a914cca9fdf5b56f` / `54472d52db88a3c61fcd90a91062c7bbc24fff8bed5861f65ae5a7d8ee365f3d`
- 差异：only_persistent=0；only_active=0；field_mismatch=0；filter_mismatch=0
- pre/post 稳定性：PersistentStore=True；ActiveStore=True
- 说明：两 Store 的 canonical hash 因 header 中 store 字段不同而必然不同；本对照按规则/字段/filter 对象逐项比较，差异为 0（两 Store 规则集合、基础字段、关联 filter 状态与对象 ID 一致）。
- 命令/参数/错误记录：见 `R1/r1_commands.json`、`R1/r1_query_failures.json`。
- 边界：ActiveStore 仅只读对照，未修改/同步/合并；两 Store 未混合成单一 hash。
