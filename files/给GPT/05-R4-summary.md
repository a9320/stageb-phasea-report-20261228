# R-4 ACL / 任务配置 / 执行路径 / 生命周期（只读） · 摘要

- run-id: stageb-phasea-20261228-2135
- 证据：`r4_acl_raw.json`、`r4_task_residue.json`、`r4_task_history.json`、`r4_old_fail_state.json`、`system_task_report.json`

## 一、文件/目录 ACL 与有效权限（静态分析）
- 1a 脚本目录 `ic27-tmp/g1a-20261227/scripts`：owner=LAPTOP-7UVF08QB\Lenovo；AreAccessRulesProtected=False；继承 ACL 含 `NT AUTHORITY\Authenticated Users Modify`、`BUILTIN\Users ReadAndExecute`、`BUILTIN\Administrators FullControl`、`NT AUTHORITY\SYSTEM FullControl` → 普通已认证用户可修改脚本（1a 从项目目录读脚本=不安全，与设计判断一致）。
- 本轮 phasea 脚本目录 `ic27-tmp/g1a-20261228/phasea/scripts`：同继承 ACL（Authenticated Users Modify）→ 仅用于用户上下文只读采集脚本，未用于 SYSTEM 任务。
- `C:/ProgramData/BenchPilot-PhaseA`（临时父目录，run-id 子目录已删除）：owner=None；protected=None；继承 ACL 含 `BUILTIN\Users Write`、`LAPTOP-7UVF08QB\Lenovo FullControl`、`SYSTEM/Administrators FullControl` → 父目录 ACL 未加固（默认继承）；本轮 run-id 子目录在创建时已显式设置 protected ACL（SYSTEM/Administrators FullControl）并在任务结束后删除。
- `C:/ProgramData/bench-pilot-guard`（设计目标受保护目录）：存在=False（未创建）。
- 有效权限边界：仅做静态 ACL/继承/成员检查；嵌套组 SID 展开、Deny ACE 综合效果、运行时行为验证未执行 → 相关部分 NOT VERIFIED；未通过写测试/改 ACL/注册测试任务证明权限。

## 二、任务配置权限与任务对象安全描述符（只读获取）
- 本轮临时 SYSTEM 任务 `BenchPilot-PhaseA-Probe-stageb-phasea-20261228-2135`：注册为 SYSTEM / Highest / ExecutionTimeLimit=PT10M / 无触发器（inert，State=Ready）；Stage-2 核验通过（Action/参数/身份/脚本 SHA256/执行路径一致）。
- 任务对象安全描述符（COM `IRegisteredTask.GetSecurityDescriptor(0xF)` 只读获取，SDDL）：`O:S-1-5-21-1412413870-2326339522-2936311791-1001G:S-1-5-21-1412413870-2326339522-2936311791-513D:(A;ID;0x1f019f;;;BA)(A;ID;0x1f019f;;;SY)(A;ID;FA;;;S-1-5-21-1412413870-2326339522-2936311791-1001)(A;;FR;;;SY)`
  - 观察：SDDL 中用户 SID（S-1-5-21-...-1001，即 Lenovo）具有 `FA`（FullControl）→ 任务对象允许该用户修改（D1 设计需锁定任务 SD/任务参数）；本轮任务在显式启动后自注销，未修改任务 SD。
- 任务对象 SD、任务文件 ACL、注册表权限、Action 引用路径 ACL 分开记录；未取得/不可用项保留 NOT VERIFIED。

## 三、实际执行路径
- 脚本路径：`C:\ProgramData\BenchPilot-PhaseA\stageb-phasea-20261228-2135\phasea_system_probe.ps1`（受保护目录内，ACL SYSTEM/Administrators FullControl protected；SHA256 `ba1cf17be41f5c6649ba10044e42dfb5e1d7042758266b6d4c1bb5fd95e3723f`；字节数 7804）；启动前复核 SHA256 一致。
- 任务 Action：`powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File "<protected script>" -RunId stageb-phasea-20261228-2135 -OutDir "<evidence R2/raw_system>" -TaskName "<task>"`；执行身份 SYSTEM（NT AUTHORITY\SYSTEM）。
- 任务结束后删除 run-id 受保护目录（仅本轮目录），复核 dir_exists=false。

## 四、任务生命周期与残留（五项分别记录）
1. 当前任务是否存在：`benchpilot_task_count=0`；`phasea_task_exists=False`（不存在）。
2. 历史注册记录：本轮 `system_task_report.json` 的 register_task_inert 步骤；1a 历史注册证据 `g1a-20261227/evidence-stageb/1a/guard_task.xml` + `guard_fault_setup.json`（任务名 BenchPilot-1a-Guard-FaultTest-20261227）。
3. 历史执行记录：本轮 `R2/raw_system/probe_log.txt` + `probe_result.json`（started 22:44:48 / finished 22:45:19，status=COMPLETED）；1a `restore_guard.log`（SYSTEM 运行记录）。
4. 自注销直接证据：本轮 `probe_result.json` self_unregister=SUCCESS + `verify_no_task_residue` task_exists=false；1a `restore_guard.log` 末行 `task_unregistered=BenchPilot-1a-Guard-FaultTest-20261227`（21:50:55）。
5. 人工删除或其他清理证据：无（未发现）；本轮清理仅删除自己创建的 run-id 受保护目录。
- Task Scheduler Operational 日志：enabled=False、oldest=None、events=0 → **OS 事件日志历史 NOT VERIFIED（日志未启用）**；1a 自注销证据来自 1a 脚本日志（自述），非 OS 事件日志。

## 五、旧 FAIL 状态
- `ic27-tmp/g1a-20261227/evidence-stageb/1a/restore_guard_result.json`：exists=True；sha256=`da1e33a752c1234598f907c215499e7ae369acb22a996c09e45de46ff5293066`；bytes=922；mtime=2026-12-27T21:50:52.887+08:00 → 原样保留，未修改。

## 六、R-4 结论
- 四部分只读检查完成；任务对象 SD 只读获取成功（含用户 FullControl 观察）；当前无 BenchPilot 任务残留；旧 FAIL 原样；TaskScheduler 事件日志历史 NOT VERIFIED（日志禁用）；父目录 ACL/工作区脚本 ACL 为默认继承（未加固）；未做任何写测试/改 ACL。
