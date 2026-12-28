# R-3 Filter 发现与正式采集 · 摘要

- run-id: stageb-phasea-20261228-2135
- schema_id: firewall-filter-projection-v1; schema_manifest_sha256: `2f1e061417ba03c6aa34d085b46980dc5b43685ac0a8a3b2bd6b8b6b10f6a64a`
- 正式采集 snapshot_id: `r1r3-persistent`；rules=677；canonical_status=OK；baseline_eligible=True
- full_hash: `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89`；filter_hash: `e8943f6ebe204aa756f48a545cd26d1766abe4ce3b686a9ea455a823197edccc`；diagnostic_digest: `None`
- 逐规则×逐 filter 查询状态统计：{"SUCCESS_PRESENT": 4739}
- 关联记录数：4739；raw values 对象数：4739；canonical projection 对象数：4739
- 七类 filter 实际类型/字段与候选差异见 `r3_filter_inventory.json` / `r3_field_classification.json` / `r3_summary.md`（discovery）。
- SUCCESS_ABSENT 六项前提：本次采集无 SUCCESS_ABSENT（全部 4739 条为 SUCCESS_PRESENT）；无 QUERY_FAILED。
- 失败记录：`r3_failures.json`（discovery 阶段非管理员类级枚举 access denied 4 条；正式采集 0 条）。
