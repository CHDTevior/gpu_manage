# Slurm 混合 GPU 集群调度管理规则（试行稿 V1.1）

## 混合 GPU 集群怎么分区

16 台 × 8 卡，共 128 卡，约 20 人共享。以下节点名和数量用于演示，可按实际库存调整。

> 测试统一用 A100。训练按卡型分到 RTX 4090、A100、H100 三个分区。测试与训练的节点互不重叠，优先级在分区内由服务等级（QoS）控制。

### 01 四个分区，三种卡型

| 分区 | 节点与台数 | 卡型与总卡数 | 适合的任务 |
|---|---|---|---|
| debug | a[01-02] · 2 台 | A100 · 16 卡 | 环境检查和短测试。每人最多 2 卡。 |
| rtx4090 | r[01-06] · 6 台 | RTX 4090 · 48 卡 | 默认训练分区。显存够用且环境兼容时，优先在这里做日常实验。 |
| a100 | a[03-06] · 4 台 | A100 · 32 卡 | 需要 A100 的训练、评测和多机验证。与测试机分开排队。 |
| h100 | h[01-04] · 4 台 | H100 · 32 卡 | 需要 H100 特性，或已验证能显著加速的任务。普通用户可提交。 |

6 台 A100 中，前 2 台专供测试，后 4 台用于训练。测试池 16 卡，训练池 48 + 32 + 32 = 112 卡。

### 02 用户怎么选

先在 A100 测试机上申请 1 卡，退出终端即释放。正式训练前，到目标卡型再跑一次短测。

```bash
srun -p debug --qos=debug --gres=gpu:a100:1 --pty bash
```

从下面三条命令中选一条。假设脚本申请单机 8 卡，未在脚本内另设时间或节点限制。

```bash
sbatch -p rtx4090 --gres=gpu:rtx_4090:8 train.sh
sbatch -p a100    --gres=gpu:a100:8     train.sh
sbatch -p h100    --gres=gpu:h100:8     train.sh
```

### 03 资源紧张怎么办

- **同池竞争**　普通训练每人最多同时占 16 卡。先看作业等级，再看近期用量和等待时间。排队中的急单不会自动中断运行中的任务。
- **跨池选择**　H100 排满时，系统不会把作业自动改投 A100。确认兼容后，用户可撤销尚未开始的原作业，再改分区和 GPU 类型。空闲测试机仍留给调试。
- **时长约定**　试行期不设统一硬上限。运行约 60 小时且同池有人排队时，主动同步预计释放时间。只有管理员另行公告并启用时，60 小时才作为分区硬上限。

Slurm 官方参考　[分区参数](https://slurm.schedmd.com/slurm.conf.html) · [GPU 类型与分配](https://slurm.schedmd.com/gres.html) · [提交参数](https://slurm.schedmd.com/sbatch.html)

## 多人提交与配额

分区决定在哪批机器上运行，QoS 决定优先级和限额。默认等级为 normal。申请测试资源时同时指定 -p debug 和 --qos=debug。

### 04 每人可以同时用多少

| 分区与等级 | 单作业上限 | 每人卡数上限 | 运行 / 总数 | 全体共用上限 |
|---|---|---|---|---|
| 测试 debug | 2 卡 | 2 卡 | 1 / 2 | 16 卡测试池 |
| 普通 normal · P1 | 16 卡 | 16 卡 | 2 / 20 | 训练池容量 |
| 加急 urgent · P0 | 32 卡 | 32 卡 | 1 / 1 | 全体合计 32 卡 |
| 借用 burst · P2 | 32 卡 | 32 卡 | 1 / 1 | 全体合计 32 卡 |

“运行 / 总数”指每人在该等级的运行上限和运行加排队总上限，数组子任务逐项计数。三种训练卡使用同一套 QoS，切换分区不会重置个人额度。每人跨所有分区和等级合计最多 32 卡。

单作业超限、无权限或作业总数达到上限时拒绝提交。单作业合规、只是与在跑任务叠加后超限时排队。加急和借用均不提前留卡。全局上限不保证每种卡型都有余量，整池 H100 可能被一个 32 卡作业占用。

### 05 谁先跑

- **先看能否启动**　作业依赖、预约、节点、GPU 类型、CPU、内存与个人额度都要满足。训练池先评估 P0，再评估 P1、P2。不同卡池可同时运行。
- **同级看分数**　初始份额相同，近期使用较少、具备资格后等待较久的作业通常更靠前。同分先看提交时间，再看作业号。短作业可在不延迟更高优先级作业的前提下回填。

| 多人同时提交的例子 | 实际处理 |
|---|---|
| 甲先投 10 个八卡 A100 普通作业，乙、丙各投 1 个。4 台训练机全空 | 假设同分且都未占卡，甲最多先跑 2 个，乙、丙各跑 1 个。甲其余 8 个排队。测试用的两台 A100 不参加分配。 |
| 甲已有 8 卡 RTX 4090 和 8 卡 A100 普通作业，又投 8 卡 H100 | 普通作业已达 16 卡和 2 个并发上限。即使 H100 空闲，也要等其中一个普通作业结束。 |
| H100 已满，乙有获批的 P0 | 等所需的 H100 释放。若有截止时间，按第 07 条协调，其他分区的运行任务不受影响。 |
| 两台 A100 各剩 4 卡，甲申请单机 8 卡 | 等待一台能放下 8 卡的机器。若程序支持多机，可改成两台各 4 卡。系统不会替用户拆分。 |

> 首月按分配卡时等权记账。分配 8 卡运行 3 小时计 24 GPU·小时，等待不计费。分卡型公布用量，积累数据后再决定是否给不同卡型设置不同权重。

Slurm 官方参考　[多因素优先级](https://slurm.schedmd.com/priority_multifactor.html) · [公平份额](https://slurm.schedmd.com/fair_tree.html) · [回填调度](https://slurm.schedmd.com/sched_config.html)

## 不限时运行与人工协调

先按实际需求用卡，任务结束就释放。60 小时是建议沟通节点，不会自动终止、降级或重排。

### 06 运行时间分两种方案

| 方案 | 团队约定 | 对作业的影响 |
|---|---|---|
| 试行方案<br>不设硬上限 | 测试和三种训练分区均不限时。长任务有人等卡时，在约 60 小时同步一次进度、预计结束时间及可否让卡。 | 不填时限可持续运行。用户若显式设置 --time，Slurm 将按该作业的时限执行，超时会终止。 |
| 备选方案<br>单次最多 60 小时 | 某一分区长期排队时，可在该分区试行 2 天半上限，提前公告适用范围和生效时间。 | 新作业到时结束。训练超过 60 小时应提前保存检查点并续投。续投重新排队，不承诺原地续跑。 |

准确的短时限有助于回填。不限时作业多时，预计启动时间可能缺失或不稳定。只想告知同事预计何时结束，可写备注或在团队看板登记，不要把估时直接当作 --time。

### 07 谁来协调

- **普通作业 P1**　按需申请。调试完成马上退出。若多人同时等待同一型号，先协商减少并发或分阶段运行，避免反复占位。
- **借用 P2**　可自行提交，适合能等待、可从检查点恢复的任务。有人需要回收时，由双方商量保存进度和释放时间。没有自动抢占，借用方应保持可联系。
- **加急 P0**　项目负责人确认交付影响，值班管理员按批准的用户、卡型和卡数放行一次。批准后 30 分钟内提交，逾期重新确认。加急只提高排队优先级。
- **定时或超额作业**　建议提前 2 个工作日向集群负责人申请。管理员先协调在跑任务，再确认预约窗口与例外限额。获批的预约有独立起止时间，不能直接越过卡数限制。

### 08 群内协调或申请时，发这几项

| 申请信息 | 示例 |
|---|---|
| 任务与需求 | 项目名称、联系人、已有 JobID。申请 2 台 H100，每台 8 卡，预计 18 小时。 |
| 截止与替代 | 明天 10 点前启动。可以缩到 8 卡。改投 A100 前需先验证。 |
| 交接记录 | 最近检查点、预计释放时间、影响的作业、批准人、执行人、实际释放时间。 |

Slurm 官方参考　[运行时限](https://slurm.schedmd.com/sbatch.html) · [预约机制](https://slurm.schedmd.com/reservations.html) · [回填条件](https://slurm.schedmd.com/sched_config.html)

## 提交、查询与释放

以下示例假设每台主机只装一种卡。脚本、CPU、内存及每节点进程数按程序实际需要调整。

### 09 实验从测试到训练

交互测试。在 A100 的 debug 分区申请 1 卡、4 个 CPU 和 32 GB 主机内存。完成后执行 exit。

```bash
srun -p debug --qos=debug --gres=gpu:a100:1 -c4 --mem=32G --pty bash
```

日常实验。在 RTX 4090 上跑 10 组参数，每个子任务 1 卡，最多 2 组同时运行。

```bash
sbatch -p rtx4090 --array=0-9%2 --gres=gpu:rtx_4090:1 sweep.sh
```

正式训练。两台 A100，每台 8 卡，合计 16 卡。脚本需支持跨节点启动与通信。

```bash
sbatch -p a100 -N2 --ntasks-per-node=1 --gres=gpu:a100:8 train_multi.sh
```

目标卡验证。在 H100 上测试 1 卡。只有确认 20 分钟足够时才设置下面的作业时限。

```bash
sbatch -p h100 --gres=gpu:h100:1 --time=00:20:00 smoke.sh
```

同型号也可能有显存容量或互联差异。若管理员发布了额外的节点特征，例如 vram80g，可用 --constraint=vram80g 筛选。先查集群实际特征名。

### 10 怎么看还有没有卡

```bash
sinfo -N -O NodeList:20,Partition:15,StateLong:14,Gres:32,GresUsed:36
squeue -u "$USER" -o "%.10i %.12P %.10q %.3t %.12M %.12l %R"
```

| 命令或状态 | 解读与处理 |
|---|---|
| Gres 与 GresUsed | 对照总卡数与已分配卡数。MIXED 可能只剩 CPU，停用节点不计入空闲卡。 |
| Resources / Priority | 前者通常缺资源，后者在等更靠前的任务。用 scontrol show job JOBID 核对卡型、配额和时限。 |
| sprio -l 和 sshare -l | 分别查看排队分数和公平份额。squeue --start 给出的时间只作参考。 |
| scancel JOBID | 换成自己的作业号。改投前先确认原单仍在排队。取消运行中的任务前先保存进度。 |

### 11 遇到空占或故障

- **使用人**　实名提交，不借账号、不跨池重复占位。长任务定期保存检查点并验证能恢复。出现异常时提供作业号、节点、时间和日志位置。
- **值班人**　持续低利用率先排查加载、评测和通信状态，确认空占后通知释放。故障节点先隔离，核实原进程退出再恢复任务。争议交集群负责人按记录复核。

Slurm 官方参考　[作业数组](https://slurm.schedmd.com/job_array.html) · [队列查询](https://slurm.schedmd.com/squeue.html) · [节点信息](https://slurm.schedmd.com/sinfo.html) · [排队原因](https://slurm.schedmd.com/job_reason_codes.html)

## Slurm 分区配置示例

配置片段用于对照分区设计。部署前先在测试控制器验证，勿直接覆盖现有 slurm.conf。

### 12 先登记节点，再划分区

在各节点用 slurmd -C 核对 CPU、内存及 GPU 名称。下列节点行仅展示 GPU 字段，需合并真实硬件参数。r、a、h 分别是三组主机的示例前缀。

```ini
GresTypes=gpu
NodeName=r[01-06] Gres=gpu:rtx_4090:8
NodeName=a[01-06] Gres=gpu:a100:8
NodeName=h[01-04] Gres=gpu:h100:8
```

在支持 NVML 的节点上可在 gres.conf 中配置 AutoDetect=nvml，并用 slurmd -G 检查。型号标签须匹配实际检测到的名称或其子串。分区名 rtx4090 和设备标签 rtx_4090 用途不同。

四个分区的完整对应关系如下。先创建第 15 条所列的作业 QoS。长行使用反斜杠续行。

```ini
PartitionName=DEFAULT State=UP MaxTime=UNLIMITED DefaultTime=UNLIMITED \
  PriorityTier=1 TRESBillingWeights="CPU=0,GRES/gpu=1"
PartitionName=debug   Nodes=a[01-02] AllowQos=debug
PartitionName=rtx4090 Nodes=r[01-06] AllowQos=normal,urgent,burst Default=YES
PartitionName=a100    Nodes=a[03-06] AllowQos=normal,urgent,burst
PartitionName=h100    Nodes=h[01-04] AllowQos=normal,urgent,burst
```

DEFAULT 的共同字段会影响后续分区。已有其他分区时，可将共同字段分别写到这四行上，避免影响其他队列。用户不选分区时进入 rtx4090。debug 须显式选择分区和 QoS。

### 13 如何从不限时切换至 60 小时

| 方案 | 分区字段 | 操作要点 |
|---|---|---|
| 首期不限时 | DefaultTime=UNLIMITED<br>MaxTime=UNLIMITED | 清除旧版 QoS 或账户关联上的 MaxWall 等更短限制。提交时不要求填时长。 |
| 可选 60 小时 | DefaultTime=2-12:00:00<br>MaxTime=2-12:00:00 | 只调整需要限时的分区。未填时长的新作业默认 60 小时，超过上限的请求按分区限制拒绝。 |

例如只给 H100 设置上限时，用下面的定义替换原来的 h100 行。暂不启用。

```ini
PartitionName=h100 Nodes=h[01-04] AllowQos=normal,urgent,burst \
  DefaultTime=2-12:00:00 MaxTime=2-12:00:00
```

> 变更前公告并检查已有作业，分别核对运行和等待作业的 TimeLimit。不要假设修改分区就会重写存量作业。回退时恢复两个时间字段及配套限制，再用新作业复测。

Slurm 官方参考　[分区与时限](https://slurm.schedmd.com/slurm.conf.html) · [通用资源](https://slurm.schedmd.com/gres.html) · [设备检测](https://slurm.schedmd.com/gres.conf.html)

## 公平调度与权限配置

以下参数配合上一页使用。示例采用一人一个跨分区的用户关联，四个分区统一计量。

### 14 调度器与记账

```ini
AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageEnforce=associations,limits,qos
AccountingStorageTRES=gres/gpu,gres/gpu:rtx_4090,gres/gpu:a100,gres/gpu:h100
SelectType=select/cons_tres
SelectTypeParameters=CR_Core_Memory
SchedulerType=sched/backfill
PriorityType=priority/multifactor
PriorityWeightQOS=100000
PriorityWeightFairshare=5000
PriorityWeightAge=3000
PriorityMaxAge=2-00:00:00
PriorityDecayHalfLife=7-00:00:00
PreemptMode=OFF
EnforcePartLimits=ALL
```

先接通 SlurmDBD，启用 GPU 设备与 CPU、内存隔离。份额起点相同，历史用量每 7 天衰减一半，等待加分在 48 小时封顶。两个参数都不限制运行时长。各型号等权计费，通用 GPU 总数和分型号数据不能相加。

### 15 作业 QoS 与配额

| QoS | 优先值 | 单作业 / 每人 | 运行 / 总数 | MaxWall | 全池卡数 |
|---|---|---|---|---|---|
| debug | 50 | 2 / 2 | 1 / 2 | 不设 | 受测试池限制 |
| normal | 50 | 16 / 16 | 2 / 20 | 不设 | 受训练池限制 |
| urgent | 100 | 32 / 32 | 1 / 1 | 不设 | 32 卡 |
| burst | 10 | 32 / 32 | 1 / 1 | 不设 | 32 卡 |

列对应 Priority、MaxTRESPJ / MaxTRESPU、MaxJobsPU / MaxSubmitJobsPU、MaxWall、GrpTRES。按 GPU 总数限额，例如 MaxTRESPU=gres/gpu=16。四类均设 Flags=DenyOnLimit。个人跨类总上限在唯一用户关联设置 GrpTRES=gres/gpu=32。

- **普通用户**　默认 QoS 为 normal，允许 debug、normal、burst。分区以 AllowQos 再限制可用等级。多项目、多关联时，要单独验证跨项目总上限。
- **加急权限**　只按批准范围开放 urgent。一次性审批、期限及防重复使用需额外的服务端校验，覆盖提交和修改。未就绪前关闭自助加急。

> 同层级且最高 QoS 优先值为 100 时，P0、P1、P2 的 QoS 加分依次为 100000、50000、10000。公平份额与等待最多共加 8000 分。新增等级后复测归一化结果。

Slurm 官方参考　[优先级](https://slurm.schedmd.com/priority_multifactor.html) · [配额字段](https://slurm.schedmd.com/sacctmgr.html) · [资源限制](https://slurm.schedmd.com/resource_limits.html) · [设备隔离](https://slurm.schedmd.com/cgroup.conf.html)

## 上线验收与调整

先核实每种卡的数量、显存、每机卡数及互联情况，再用测试账号演练。记录配置版本和作业号。

### 16 库存变化时怎么分

- **先留 A100 测试资源**　A100 有 6 台时，可按示例留 2 台。若只有 2–3 台，先留 1 台并评估对多机训练的影响。只有 1 台时，可让测试和训练共享该机，用 QoS 限制调试总卡数，明确不保证随到随用。
- **再按卡型划训练池**　按每台实装卡数求和。若同为 A100 但显存或互联不同，使用节点特征和 --constraint 区分。若一台主机内混装多种卡，按实际设备重新登记 GRES，不能直接套用本例的整机分组。
- **最后调整额度**　先看各池能否容纳常用作业。若需防止加急占完 H100，可在 urgent 的总卡上限之外增加分型号上限，例如 GrpTRES=gres/gpu=32,gres/gpu:h100=8。分型号上限无法可靠约束通用 GPU 请求。启用时须在服务端强制指定卡型，提交和修改都要校验，测试确认无法绕过。

### 17 上线前逐项验证

| 测试 | 预期结果 |
|---|---|
| 核对节点清单与申请卡型 | debug 只落 a01–02，a100 只落 a03–06。r、h 各自独立。合计 16 台、128 卡。错误的分区和卡型组合不能运行。 |
| 各池不传 --time，再显式请求 20 分钟 | 首期前者显示 TimeLimit=UNLIMITED，后者显示 00:20:00。检查 QoS、用户关联和提交插件均无旧时限残留。 |
| 测试环境只给 h100 开启 60 小时上限 | 不填时限默认 60 小时。请求 60 小时可受理，61 小时被拒绝。A100 和 RTX 4090 时限不变。测试后回退。 |
| 甲跨池占用 16 卡普通任务，再投 8 卡普通任务 | 后续作业等待。另一名有额度的用户可以使用空闲卡。另测 32 卡个人总上限和无授权 P0 拒绝。 |
| H100 满载时另投 P0，检查隔离与计量 | 现有作业不被中断。2 卡运行 30 分钟约计 1 GPU·小时。作业仅能访问已分配的 GPU。 |

### 18 试运行 30 天后复盘

每周按卡型看等待时间中位数、最慢 10% 作业的等待门槛、已分配卡时、停机时长和超过 60 小时的作业。若某池连续两周等待明显偏长，先排除故障和空占，再决定调配节点、降低并发或试行 60 小时上限。调整前留存原配置和回退办法。

Slurm 官方参考　[用量查询](https://slurm.schedmd.com/sacct.html) · [公平份额](https://slurm.schedmd.com/sshare.html) · [服务等级](https://slurm.schedmd.com/qos.html) · [提交校验](https://slurm.schedmd.com/job_submit_plugins.html)
