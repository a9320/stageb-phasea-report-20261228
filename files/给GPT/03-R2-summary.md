# R-2 用户 / SYSTEM 双上下文交叉验证 · 摘要

- run-id: stageb-phasea-20261228-2135
- schema_manifest_sha256: `2f1e061417ba03c6aa34d085b46980dc5b43685ac0a8a3b2bd6b8b6b10f6a64a`

| collection | identity | is_admin | stable(pre=full=post) | full_hash |
|---|---|---|---|---|
| user_1 | LAPTOP-7UVF08QB\Lenovo | True | True | `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89` |
| user_2 | LAPTOP-7UVF08QB\Lenovo | True | True | `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89` |
| system_1 | NT AUTHORITY\SYSTEM | True | True | `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89` |
| system_2 | NT AUTHORITY\SYSTEM | True | True | `daf3b4ac178c8cb11012aa96798ae9f82fcaa87a3fec63c7cb9f5e373ce6ab89` |

- 同身份一致性：user_1==user_2 ? True；system_1==system_2 ? True
- 跨身份一致性（user vs system）：only_a=0 only_b=0 field_mismatch=0 filter_mismatch=0；cross_identity_equal=True
- 采集元数据（每次）：起止时间/身份/权限上下文/PS 版本/NetSecurity 版本/OS/Culture/UI Culture/PolicyStore/schema 版本/错误数/snapshot_id/precheck_snapshot_id/postcheck_snapshot_id（见各 canonical_*.json 的 meta 与 start/end）。
- 检测边界：前后两次完整快照无法绝对排除期间瞬时变化又恢复；本结果仅证明采集前后快照一致。
- 状态规则：canonical_status 只表示 canonical 数据完整性状态，不代替阶段 A 任务验收状态；R-3 查询失败不得计为 P0 PASS。
- 重要边界：本次 user 上下文为当前登录用户 Lenovo 的提升会话（is_admin=True，管理员会话），非提升普通用户上下文 NOT TESTED；与 1a 时 user 会话（管理员会话）一致。
