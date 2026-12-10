# Cold Waters 物理声呐探测建模 · 技术白皮书

发布版精简说明：[README.release.md](README.release.md) · [English](TECHNICAL.en.md)

本文是发布版 README 的技术附录，面向希望了解机制、公式与验证过程的读者。内容涵盖 L0–L13 各层的物理依据、实现细节、诊断字段与实战验证日志。

> **状态词说明**：「已验证」= 实战日志逐窗口核对通过；「已定稿」= 结论已闭环、关键数据已核对，通常因环境窗口有限而不再重复实测；「未测」= 默认关闭或超出可测范围；「模型推演」= 由公式计算、非实测。

---

## 检测模型分层

![各分块相互作用图](docs/model-layers-overview.svg)

插件通过 `DetectionModel` 在两套模型间切换：

- **`Empirical`（L0，默认）**：经验概率门。中心区稳定发现、边沿区概率发现、超距目标按跨档概率弱探测。行为可预测、参数直观。
- **`Snr`（L1 及后续各层）**：物理声呐方程。复用游戏自己的被动声呐方程和真实参数算出信噪比，再用 sigmoid 转成发现概率；在其之上依次叠加传播增益（L2）、地形遮蔽与时间积累（L3）、软距离门与自噪声（L4）、主动方程（L5）。探测行为随目标噪声、距离、海况、温跃层真实变化。

L2–L5 只是对 L1 算出的 SNR 做物理修正，**不引入新的检测模型**。L6–L8 是叠加在判据之上的对抗与年代分级；L9 作用于潜艇侧，与鱼雷侧互不调用。L10（监听方改动）与 L9 同属监听方的原生声呐链、与鱼雷侧 L0–L8 互不调用，含空化源级、概率判决与传播连续化三项，均已实战日志定稿。L11（主动鱼雷辐射方向性）作用于鱼雷作为声源的一侧，让主动 ping 的噪声按波束定向。

---

## 各层详解

### L0：经验概率门（Empirical probability gates）

**现实参照。** 真实换能器/阵列的波束不是完美矩形，而是有主瓣、旁瓣与滚降边沿的方向图：目标偏离波束中心越远，回波越弱、越难发现；距离越远，回波随传播损失衰减。L0 用两处概率门近似这一方向图。

**实现方式。** 归一化角与距离分级共同决定单次发现概率。归一化角越小越接近波束中心，发现概率越高；距离每跨出量程一档，发现概率按档位下降。

```
ratio = max(|yaw|/angleX, |pitch|/angleY)      // 归一化角：偏角相对波束半角
P_ang = ratio < EdgeStartRatio ? 1 : Lerp(EdgeBaseChance, 1, roll²)   // 中心区满发现，边沿平方滚降
layers = max(1, ceil((等效距离 − 量程)/量程))   // 距离分级档数
P_rng = layers == 1 ? Layer1Chance : Layer2Chance                      // 跨 1 档 / 跨 2 档及以上
P = P_ang × P_rng
```

`roll = 1 − min(ratio, 1)` 为边沿归一化因子（中心区 1、边界 0）；`yaw/pitch` 是目标相对鱼雷航向的偏角，`angleX/angleY` 是波束半角。等效距离含游戏的层深惩罚，跨温层自然体现在档数里。

![波束方向图对比：现实物理波束、本 mod 概率门、游戏原生角度窗](docs/beam-shape-compare.svg)

图示三种角度响应：真实换能器的波束是连续主瓣加旁瓣（以均匀线阵示意，第一旁瓣约 −13 dB，在波束边界外仍有弱响应）；游戏原生采用矩形角度窗，边界内恒定发现、边界外直接归零；本 mod 在原生基础上把边沿改为平方滚降，增加一小段软过渡，但同样在波束边界截断、没有旁瓣。三者的核心差异即边界外的旁瓣被简化掉——概率门是对物理方向图的有意近似，而非复现。上排为极坐标波瓣，下排为归一化响应曲线；真实波束纵轴是归一化幅度，游戏曲线纵轴是单次发现概率，均属形状示意而非实测值。

### L1：声呐方程 SNR 检测（Sonar-equation SNR detection）

**现实参照。** 被动声呐方程是水声探测的基础：`SNR = SL − TL − NL + Sens`，即目标自身噪声级（SL）减去传播损失（TL）、减去环境噪声（NL）、加上接收灵敏度（Sens），再与检测阈（DT）比较。发现概率不是开关，而是 SNR 越过阈值的 sigmoid 过渡。

![被动单程与主动双程声呐方程](docs/sonar-equation-flow.svg)

**实现方式。** 游戏玩家声呐 `SensorManager.CheckSingleSonar` 本就有完整被动声呐方程，鱼雷导引头却退化成了距离硬截断。L1 把这套方程搬到鱼雷上，各项全部复用游戏原生实现：SL 取 `GetVesselNoiseLevel`（含航速、空化、损伤、静音航行）、TL 用原生扩散与吸收系数、NL 取环境噪声、`sens` 与阈值由配置给定。最后 `P(detect) = sigmoid((SNR − SnrThreshold)/SnrSoftness)`。反射读取失败时自动回退到 L0 行为，不会比原生更差。

**偏角的处理方式随检测模型而变。** 本 mod 提供两套互斥的检测模型：经验概率门模型在波束中心区直接发现、边沿按平方滚降的概率判定，属于「掷骰子决定发现与否」；声呐方程模型则不做这次掷骰，而是把偏角作为一项随角度平方增长的信号损失并入 SNR（边沿损失最大），再由发现概率曲线自然给出结果。因此角度损失参数仅在声呐方程模型下生效，切换回经验门模型时不起作用——两者不会叠加。这一设计让「波束边沿难发现」在两种模型下都能体现，但实现途径不同：一个直接压低发现概率，一个先压低信号强度。

### L2：传播增益（Propagation gains）

**现实参照。** 海水声速随深度变化，温跃层会让声线向下弯折：同在混合层内时形成「表面波导」，声音可低损耗传播很远；跨层时信号被削弱；而在特定距离上弯折的声线重新汇聚，形成「会聚区」（Convergence Zone，下简称 CZ），探测距离显著增大。会聚区是相距数十公里的环状高声强带，带与带之间为声影区；本作中会聚区中心约 35–44 km，由地形与随机种子生成，每局不同。

![温跃层折射、表面波导、声影区与会聚区](docs/propagation-zones.svg)

**实现方式。** 复用游戏原生方法叠加两类增益：`UseLayerBonus` 调用原生 `GetLayerBonus`——双方同在层上方给波导增益，一方跨层按俯角给惩罚；`UseConvergenceZone` 调用原生 `GetConvergenceZoneBonus`——距离接近 CZ 距离时分档给增益，含海底反射分支。每个增益独立隔离，任一失败只降级该项。会聚区由地形与随机种子生成，并非每局都有，无 CZ 时增益自动跳过。

### L3-A：地形遮蔽（Land masking）

**现实参照。** 海岬、岛屿与海山会挡住声线，在目标后方形成「声影区」，信号被显著削弱。这是近岸与岛礁作战中决定能否发现目标的关键因素。

**实现方式。** 复用原生 `GetLandMaskingPenalty(Transform, Transform)`：从监听者向目标打一条射线，穿过陆地遮罩时返回 3~~4 的吸收倍数，否则为 1。插件在 L1/L2 算出 SNR 之后、sigmoid 之前应用 `snr /= landPenalty`。**量纲说明**：原生 `GetLandMaskingPenalty` 返回的是 3~~4 的**倍数**，这里沿用原生口径以除法近似吸收，并非严格 dB 域减法；属工程近似而非量纲错误。它是低触发率机制，只在鱼雷与目标之间确有陆地时生效；开阔水域不会触发属正常。

### L3-B：时间探测积累（Temporal detection integration）

**现实参照。** 真实声呐操作员不会凭一次回波就下结论，而是对一个微弱接触持续观测一段时间，让多次独立观测积累起来。对非相干检测，处理增益随观测时间按 `5·log₁₀(T/dwell)` 增长——积分时间翻倍只多约 1.5 dB。实现中为 `5·log₁₀(1+T/dwell)`，`+1` 是让 `T=0` 时增益恰为 0 的平滑项，不改变长时斜率。这是被动声呐能发现远距弱信号的核心机制。

![非相干积分增益曲线](docs/ref-temporal-integration.png)

**实现方式。** 对每个（鱼雷 × 目标）对维护接触状态、累加连续暴露时间 `T`，叠加增益 `min(5·log₁₀(1+T/dwell), MaxIntegrationGainDb)`。关键在 `dwell` 判决节流：原生约 44Hz 的调用频率若每帧都按 P 做随机判定，一个 P=0.1 的弱接触会在一秒内被放大为约 99% 的发现概率，物理上完全错误；插件只在每 `SampleInterval`（默认 2s）的边界做一次独立判决，间隔内沿用上次结果。发现后强制通过 `DetectionHoldTime` 防闪烁，目标离开超过 `ResetTimeout` 则清零重来。

### L3-C：按距离分级的累计确认次数（Range-graded cumulative confirmation）

**现实参照。** 声呐建立一条可靠航迹需要多次独立接触确认（类似 M-of-N 准则）：近距离信号强，一两次接触就够；远距离信号弱，需要更多次确认才敢下结论。同时，搜索声呐的波束会周期性扫过目标，扫出的间隙里已积累的证据应当保留，而不是每次扫回都从零开始。

**实现方式。** 把「发现」改成累计事件：每个（鱼雷 × 目标）对维护 `ConfirmCount`，dwell 判决通过一次 +1，失败只减慢、不清零；累计到目标次数 `N` 才算真正发现。目标次数随距离在软门内的 `ConfirmNearCount`（默认 2，快捕获）与硬门处的 `ConfirmFarCount`（默认 8，慢捕获）之间线性插值，用的是该鱼雷自己的自适应门，因此不同量程的鱼雷自动缩放。此外加入「扫掠记忆」：鱼雷以约 10°/s 转圈搜索时，目标每圈只有约 9 秒落在 ±45° 波束内；扫出的约 27 秒里保留已积累的确认数、冻结暴露计时，扫回时接着累积。只作用于舰艇；诱饵保持 L6 的两阶段逻辑。

### L4：软距离门（Soft range gate）

**现实参照。** 声呐探测概率是 SNR 的渐变函数，随距离平滑下降——现实中不存在「超过某一距离即突然完全无法探测」的物理开关。远距目标的初始发现概率较低，但在持续观测下仍存在逐渐被发现的可能。

![硬距离截断与软距离门的对比](docs/ref-soft-range-gate.png)

**实现方式。** 原生量程短于自适应软起点时，超量程目标不再在距离门被直接拒绝，而是放行到 SNR 判定点，并施加随距离线性增长的软惩罚（原生量程处 0dB、自适应硬门处 `OverRangeMaxPenaltyDb`，默认 6dB）。该惩罚可由 L3-B 的时间积累增益逐步补偿，表现为发现概率随持续照射时间单调上升。超过该鱼雷自适应硬门的目标仍绝对拒绝，以避免无限跟踪。关键约束是 `OverRangeMaxPenaltyDb ≤ MaxIntegrationGainDb`，否则远距目标将无法补偿该差值，退化为硬拒绝。

**软段的两项衰减彼此独立。** 自适应软起点与硬门按该枚鱼雷原生量程的倍数计算（默认 2 倍与 4 倍），米数仅在读取量程失败时兜底，因此不同射程的鱼雷自动缩放。软门惩罚从原生量程起算、到硬门处达到上限，是超量程目标被削弱、再靠时间积累逐渐补偿的主力；另有一项「软段附加衰减」只作用于软起点到硬门之间，默认关闭，此时该段信号衰减完全来自传播损失。把附加衰减设为 0 不会让软门惩罚失效——两者作用区间不同、彼此叠加，附加项只在软段再收紧一层。硬门处的绝对截断不受这两项影响。

**水面舰艇同样走软门（默认开启）。** 原生与既有 L1/L5 门只对 `shipType = SUBMARINE` 放宽距离截断，非潜艇目标一律退回原生几何门：距离超出鱼雷原生 `SensorRange` 即直接判定「未发现」。近水面目标在原生 `CheckWithinSensorAngles` 里还要乘 1.5–2.2 的海况倍率，等效距离被进一步放大，于是全速水面舰艇往往要接近到约 1 km 才被识别。水面舰艇没有消声外形、引擎噪声更大、主动回波更强，物理上本应比潜艇更早暴露。`SurfaceUseSnrGate`（默认 `true`）让 `CAPITAL/ESCORT/MERCHANT` 三类水面舰艇与潜艇走同一条 L1/L5 SNR 软距离门与概率判定——被动源级取游戏的水面舰噪声计算、主动 TS 取该艇型的 `ActiveSonarReflection`，识别距离由噪声与回波驱动而非几何硬门。`BIOLOGIC`（生物）与 `OILRIG`（油井）保留原生几何门；设为 `false` 恢复水面舰艇的原生硬截断。诱饵仍由独立的 `DecoyUseSnrGate` 控制，不受此项影响。

### L4-A：监听者自噪声（Listener self-noise）

**现实参照。** 平台自身高速航行时，水流噪声与螺旋桨噪声会抬高本底、掩蔽自身声呐，使探测能力下降。鱼雷高速追击时尤为明显——航速越高，探测能力越弱。

**实现方式。** 原生被动方程里自噪声只对舰艇监听者生效，鱼雷作为监听者仅获得环境噪声。L4-A 给鱼雷导引头补上随航速线性增长的自噪声：`speedKnots = actualCurrentSpeed / globalTranslationSpeed × 10`，`ownNoise = OwnNoiseDbAtFullSpeed × clamp01(speedKnots / OwnNoiseReferenceKnots)`，叠加进 NL。默认满速 4dB、基准 40 节为刻意选取的保守值；大幅提高需同步重标 `SnrReceiverSensitivity`。

### L5：主动声呐方程（Active sonar equation）

**现实参照。** 主动声呐自己发射 ping 再接收回波，走**双程**传播：去程与回程各损失一次 TL，所以是 `−2TL`。它换来的是「目标强度 TS」——回波强度与目标艇型、材质、几何强相关，安静的核潜艇回波很弱，大型水面舰回波很强。这是主动声呐能区分目标类型的物理基础。

![被动单程与主动双程声呐方程](docs/sonar-equation-flow.svg)

**实现方式。** 只对已触发主动自导的鱼雷（`sensorsActive && !passiveHoming`）生效，用原生主动方程 `SNR = SL − 2×(TL+atten) + TS − NL + layer + CZ + sens` 另算一路 SNR。SL 为鱼雷主动源级；TS 直接读目标艇型的 `ActiveSonarReflection`，因此同一枚鱼雷打不同艇型会相差十几 dB；默认只用主动回波作判据（`UseEchoOnly=true`），因为主动 ping 时自身发射噪声会掩盖被动接收。施加与被动完全相同的后处理：方向图、地形遮蔽、软距离门。被动、未触发、早期无自导与线导鱼雷完全不受影响。

### L5/L1：诱饵目标的探测门

**现实参照。** 声学诱饵是声源级刻意设高的假目标，应当像舰艇一样先被「听见」和「锁定」，再由鱼雷判断真假——而不是一进入扇角就无条件被发现。

**实现方式。** `DecoyUseSnrGate=true` 时，三类声呐干扰源走同一套 SNR 探测方程：被动源级取 `DecoyGateSourceLevelDb`（诱饵很响，接近潜艇源级上限）、主动 TS 取 `DecoyGateTSdB`（模拟大型艇体回波），与潜艇共用层增益、会聚区、地形遮蔽与时间积累。判定不通过则本次不发现该诱饵。L6 的识破逻辑仍在其后独立生效，形成「先被发现锁定、后再识破」的两阶段战术流程。

### L6：主动鱼雷对抗声学诱饵（Active torpedoes versus acoustic decoys）

**现实参照。** 拖曳噪音器、拖曳诱饵是真实存在的鱼雷对抗手段：鱼雷先被假目标欺骗，只有在持续跟踪中发现回波特征与真艇不符（例如缺少艇体回波、噪声节奏不对），才会识破并转向。这就是电子反对抗（ECCM）的博弈。

**实现方式。** 只对已触发主动自导的鱼雷生效，被动/线导/无自导鱼雷保持原生被干扰行为。默认采用两阶段自适应判据，按（鱼雷 × 诱饵）对维护独立状态：

- **阶段一 · 首次锁定免疫**：接触后的 `FirstLockImmunePeriods` 个周期内 `P=0`、完全不做随机判定，鱼雷把诱饵当成真舰艇追——近距被噪声干扰、远距被大回波伪装，都无法识破。
- **阶段二 · 二次锁定**：累计周期越过免疫阈值或跟丢重锁后，每 `DecisionIntervalSeconds` 判决一次。识破概率 `P = dF × tF`，其中距离因子 `dF` 随距离每 1000m 增加 0.1、10km 饱和，时间因子 `tF` 按累计周期平方增长（第 8 周期到 100%）。随机判定成功则该诱饵对这枚鱼雷永久免疫，两通道都忽略它，鱼雷继续索敌并锁定真潜艇。

另提供一套「回波相对强度」旧判据供切换。说明：这些百分比与阈值是本 mod 的设计/仿真值，用于游戏平衡，并非任何实测的鱼雷反诱饵成功率——真实对抗概率高度保密且随型号、频段、环境变化，不存在可引用的通用定值。

**识破速度的理论推算。** 由于识破机制完全由公式决定，可在不依赖实战记录的情况下直接计算。按默认参数，鱼雷接触诱饵后先有 16 秒完全不识破，加上 1 个判决周期的宽限，首次判决发生在第 18 秒；此后每 2 秒判定一次。诱饵被识破的累积概率随时间上升，其中位时刻随距离缩短：10 公里处首次判决即被识破，6 公里约 20 秒、4 公里约 24 秒、近距或 1 公里内约 30 秒。换言之，诱饵越近越能拖延鱼雷，但拖到足够久之后仍会被看穿。下图分别给出累积识破概率与单次识破概率在距离、跟踪时长上的分布。

![累积识破概率：诱饵平均能骗多久](docs/release-decoy-cumulative.png)

![距离与周期：单次识破概率分布](docs/release-decoy-heatmap.png)

### L7：被动模式特性（Passive-mode traits）

**现实参照。** 被动声呐只听不发，固有特性是「安静、隐蔽，但探测距离短，且容易受环境噪声干扰」。被动自导鱼雷同样如此：难以被敌方声呐发现，但自身探测距离近，也更容易被诱饵和水声噪声干扰。

**实现方式。** 作用于所有被动鱼雷（非已触发主动自导者）：① 在压缩后的等效辐射噪声上减 `StealthReductionDb`（默认 30dB），让对方声呐更难发现自己，诱饵类型除外（诱饵不应被削弱）；② 在自身被动 SNR 上减 `PassiveDetectionPenaltyDb`（默认 10dB），因为发现概率经 sigmoid 转换，这是平滑缩短探测距离的软惩罚；③ 「易受干扰」保持原生——被动鱼雷不被 L6 保护，三条原生干扰通道全部生效。

### <a id="l8"></a>L8：EccmProfile —— 按武器年代分级反对抗能力（ECCM graded by weapon era）

**现实参照。** 反诱饵能力是军备竞赛的产物：越新的鱼雷，信号处理与反对抗逻辑越先进——更早对诱饵起疑、更快识破、更早发现假目标。把这一能力按服役年代连续分级，比所有鱼雷共用一套参数更贴近现实。

**实现方式。** 内置一张从 epicmod `weapons.txt` 注释转录的服役年代表（168 把武器，1955–2018），武器块可写 `EccmYear=<年份>` 覆盖。强度 `s = clamp01((year−1955)/(2030−1955))`，`k = 2s−1`。以配置为基线，越新的鱼雷首次免疫期更短、公式满值周期更短、距离因子步长更小、诱饵探测门源级与 TS 更高——即更快起疑、更快识破、更早发现诱饵。三个主动声呐参数（源级/灵敏度/TS 回退值）用单端衰减 `武器值 − (1−s)·Span`，使 `s=1` 的新武器完全保持武器侧原值。未标注且不在表内的武器 `k` 视为 0，行为与全局基线一致。

**新 mod 加入新武器。** 年份表有两条来源：源码内置的 `EccmYearGroups`（硬编码，需重编译才能改），以及 override 武器文件中的 `EccmYear=<年份>` 键（推荐，不改代码）。新武器接入走 override 路径：在 `StreamingAssets/override/weapons/weapon_*.txt` 里为武器写一个块，`WeaponObjectReference=<prefab 名>` 在前、`EccmYear=<服役年份>` 在同块内（解析器遇到新的 `WeaponObjectReference` 才提交上一块）。必须满足：① 文件名匹配 `weapon_*.txt`（L8 只扫这个 glob，epicmod 的 `weapons.txt` 不在内）；② 目录在 `searchFolders` 内（当前为 `override, epicmod`，`override` 靠前）；③ `WeaponObjectReference` 的值逐字等于该武器 `DatabaseWeaponData.weaponPrefabName`（大小写敏感）；④ 同一 prefab 先到先得、靠前目录优先；⑤ 年份表一次性加载并缓存（`_eccmYearsLoaded`），改完文件须**重启游戏**，场景切换只清鱼雷实例缓存、不重读年份表。年份超出 1955–2030 会 clamp 到两端。未标注且不在内置表的武器 `s=−1`，完全使用配置基线、不分级也不报错——这是安全降级。

**epicmod 依赖边界。** 内置表、核心算法与载体（L1 鱼雷链的 `Torpedo.CheckWithinSensorAngles`、`DatabaseWeaponData.weaponPrefabName`）在原生 dll 里都存在；唯一卡点是 override 年份表用的 `GameDataManager.searchFolders`（epicmod 独有），现已按名反射读取。因此纯原生 dll 下 L8 年代分级**照常生效**（内置表覆盖老武器），但读不到 `EccmYear=` 覆盖——自定义新武器会退回基线。要让新武器在脱离 epicmod 时也参与分级，只能改内置 `EccmYearGroups` 并重编译。


### L9：潜艇侧增强（Submarine-side enhancements）

**现实参照。** 此前各层都作用在鱼雷导引头（攻击方）；潜艇自身作为监听方的声呐是另一套系统。被动声呐发现微弱目标靠的同样是长时间积累（TMA，目标运动分析）；鱼雷这类高速瞬态目标则不该像舰艇那样慢慢浮现；潜艇螺旋桨噪声会在艇尾形成听觉盲区（baffles）；潜艇船体受损导致声学特征改变。

![艇尾盲区的现实参照与软化](docs/baffles-softening.svg)

**实现方式。** L9 patch `SensorManager` 的被动方程，包含四项：

- **L9-B 被动时间积累（TMA）**：把鱼雷侧 L3-B 的非相干积分同构移植到潜艇被动声呐。按 `(listener, contact)` 复合键累计暴露时间 `T`，叠加 `min(5·log₁₀(1+T/dwell), MaxGainDb)`。只对舰艇监听者的被动方程生效，主动声呐与飞机/声呐浮标不变。
- **L9-C 目标类型过滤**：鱼雷接触用更短的 dwell（×0.5）与更低的增益上限（×0.4），避免瞬态目标被慢慢「积」出来；舰艇接触保持标准参数。
- **L9-D 软 baffles 渐变**：原生艇尾盲区是硬 `−300dB` 截断（水平舷角 >150° 或俯仰 >45°）。开启后改为线性渐变：`bearing ≤ 150°` 几乎不扣，`150°→180°` 升到 300dB，正艇尾仍满惩罚。仅软化玩家艇自己的水平盲区；敌舰监听玩家或垂直盲区保持原生硬惩罚，避免玩家更易被发现。默认开启（设 `SoftBaffles=false` 回到原生硬截断）。
- **L9-E 主动损伤惩罚修复**：原生主动分支里 BOWSONAR 损坏惩罚误除被动 SNR，导致主动声呐受损后不受罚；插件把该除法改用主动值。此修复只影响飞机/声呐浮标的主动 ping。


### L10：监听方改动（空化源级 / 概率判决 / 传播连续化）（Listener-side changes）

L10 收纳三项直接作用于**监听方**原生声呐链的修正——与鱼雷侧 L0–L8 并行、与潜艇侧 L9 同属 `SensorManager` 体系但用途不同。三项配置分散在本节之后的配置区（L10-A / L10-B / L10-C），此处统一记录机制与定稿证据：

- **L10-A 空化源级修正**：三版空化**判定门**相同（`isCavitating` = 浅水且 `position.y > 1000 − (cavitationParameters.x×节 + y)×feetToUnits`），差别只在「一旦空化附加多少 dB」：原生固定 `+20 dB`（`NoiseFromCavitation=20`，与航速无关）；epicmod 为 `100/节`、随航速增大反而减小（5 kn 20 dB → 26 kn 3.8 dB），与现实相反；本 mod 改为低于临界航速不附加、超过后线性爬升到满增量（+12 dB），并按任务年代把临界航速从早期锚点提升到晚期锚点。三版幅度曲线见 `docs/l10-cavitation-three-versions.svg`。作用于被动源级，玩家 / 敌舰主探测与本 mod L1 鱼雷链共用同一方法、一并生效。**已定稿**：1982 年任务实战日志读出 `Vc=8.6kn`（与线性插值 8.62 一致），16–26 kn 满 +12 dB、10 kn 爬升段 +5.8 dB、8 kn 以下无附加；5 kn 被动 P=0.2002 不变，三项灵敏度不重标。

![L10-A 三版本空化幅度曲线](docs/l10-cavitation-three-versions.svg)

*模型推演（非实测）：同一 `isCavitating` 门（浅水 + 临界深度）下的空化附加 dB——原生固定 `+20 dB`（与航速无关）、epicmod 为 `100/节` 随速递减、本 mod 在 `Vc=8.6kn` 以下为 0、以上线性爬升至 `+12 dB`（ramp 3 kn）。取值依据：`NoiseFromCavitation=20`（config.txt）、1982 局 `Vc` 线性插值。*

- **L10-B 舰艇声呐概率判决**：把玩家发现敌舰的固定阈值改为 sigmoid 概率门（发现 `P_up`、丢失 `P_down`），保留双阈值迟滞，消除接触闪烁。只改玩家探敌舰（`SonarCheck` local 12），不碰敌舰探玩家与 `CheckSingleSonar`；开启时抑制原生会聚区幅度抖动。**已定稿**：18:53 复测无 Error、`SDet up` 实际增长；默认开启（设 `SonarProbabilisticDetection=false` 回到原生硬阈值）。
- **L10-C 层与会聚区增益连续化**：把跨层惩罚的硬跳改为按俯角线性 ramp、会聚区分档改为高斯主瓣，同层满值与海底反射保持原生。玩家 / 敌舰主探测与鱼雷链共用同一增益方法，一并继承。**已定稿**：166 个统计窗口全程 `Prop[on=1]`、`layer/cz` 逐窗非零、无 Error，本局 CZ 环境有效（CZstr=0.57 / 38.9 km）；对照曲线见 `docs/continuous-propagation.png`。

![L10 监听方三项修正原理图](docs/l10-listener-principles.svg)

图中 A 面板把空化幅度从 epicmod 的「越开越快越安静」（100/节递减）改为临界航速以下不附加、以上线性爬升至 `+12 dB`（1982 年任务 `Vc=8.6kn`）；原生为固定 `+20 dB`。三版曲线对比另见 `docs/l10-cavitation-three-versions.svg`。B 面板把固定阈值换成带 `P_up/P_down` 迟滞的 sigmoid 概率门，消除接触闪烁；C 面板把跨层硬跳改成线性 ramp、会聚区分档改成高斯主瓣，同层满值与海底反射仍走原生。

![L10 实战模拟：目标加速通过](docs/l10-combat-sim.svg)

*模型推演（非实测）：目标艇 5→26 kn 加速通过。下半用被动声呐方程反解探测距离——原生对照把空化项置零、仅保留航速项，随航速缓慢上升（原生实际为固定 `+20 dB`、epicmod 才是随速递减的 100/节，见 `docs/l10-cavitation-three-versions.svg`）；L10-A 在 `Vc=8.6kn` 以下与原生重合，以上线性爬升至 `+12 dB`，距离陡增（26 kn 约 9.4 km vs 原生 3.9 km）。*

三项均为启动期读取配置、切换需重启；各自的总开关都能完全回退原生。推导与逐项验证分别见 `L0声呐方程物理基础.md` §12（L10-A）、`原生舰艇声呐实现与现实对比.md` §6.1/6.3/6.4 与 `calc/` 下对应脚本。

### L11：主动鱼雷辐射方向性（Active torpedo radiation directivity）

原生 `SensorManager.CheckSingleSonar` 把主动自导鱼雷（状态4：`sensorsActive && !passiveHoming`）的辐射噪声取 `noiseValues.y` 压缩后当作**全向标量**——敌舰从鱼雷正前方还是正后方听到的强度完全相同。这不现实：主动 ping 的能量集中在鱼雷自身波束内，波束外应该弱得多。L11 给这个噪声加上方向性，且角度基准与 L0 接收波束同源（复用武器的 `actualSensorAngles`，回退 `sensorAngles`）：

```
ratio = max(|yaw| / angleX, |pitch| / angleY)      // 监听者相对鱼雷航向
t     = clamp01((ratio − Core) / Tail)              // Core=0.7（对齐 L0 EdgeStartRatio），Tail=0.5
factor= 1 − t²(3−2t)                                // smoothstep：波束内 1，波束外 0
SL_eff= 被动基线(x/C+B) + factor × (主动满值(y/C+B) − 被动基线)
```

![L11 主动鱼雷辐射方向性原理图](docs/l11-radiation-directivity.svg)

左图是俯视示意：鱼雷自身波束内的监听者听到满主动噪声，波束外沿 `ratio` 连续衰减回被动基线（不是静音）；右图给出 `factor` 随归一化方位比的 smoothstep 曲线，`Core=0.7`、`Tail=0.5`，在 `ratio=1.2` 归零。下方色条表示有效源级是在被动基线与主动满值之间按 `factor` 插值。

![L11 实战模拟：主动鱼雷接近的方位性](docs/l11-combat-sim.svg)

*模型推演（非实测）：主动鱼雷波束内 / 侧前 / 正后三个监听方位；下半为有效辐射源级随归一化方位比 `ratio` 的变化——原生全向恒为主动满值，L11 在 `Core=0.7 → 1.2` 经 smoothstep 连续回落到被动基线。*

**波束内听到满主动噪声，波束外连续衰减回被动基线——不是静音**（侧后方仍听到鱼雷的机械噪声）。只作用于状态4鱼雷；被动鱼雷（由 L7 处理）与诱饵保持原生。与 L7 共用同一处 transpiler 注入，两者各自按开关短路、互不干扰，任一关闭即零回归。

配置见配置章节 `[L11 Active Radiation]`；诊断行 `RadB[on/hits/fac/ratio/last]` 随交战期统计窗口输出，`hits` 为方向性生效次数、`fac` 为最近一次波束系数（1=满主动、0=被动基线）、`ratio` 为最近归一化方位比。启动摘要含 `L11 ActiveRadBeam=`。**已验证**：43 个统计窗口全程 `RadB[on=1]`，`hits` 非零（累计 4→35），`fac` 覆盖 0–1、`ratio` 覆盖 0–3.25 并随监听方位连续变化，无 Error / InvalidProgramException；波束内满主动噪声、波束外衰减回被动基线的方向性按设计生效。

### L12：监听方声呐频段修正（Listener sonar frequency bands）

原生声呐方程完全不区分频段：`DatabaseSonarData.sonarFrequencies`（值 `VL`/`L`/`M`/`H`，游戏里只用于特征面板显示）和 `isTowed` 从不参与探测计算，`GetVesselNoiseLevel` 也是无频率维度的标量。L12 把这些频段标签接进监听方 `SensorManager.CheckSingleSonar`，按三段修正：

| 子项                     | 触发条件                        | 修正                                              | 物理依据                          |
| ---------------------- | --------------------------- | ----------------------------------------------- | ----------------------------- |
| **L12-A1 拖曳 VL 增强**    | 监听者装备并**部署**拖曳阵，且该阵频段含 `VL` | 被动 SNR `+TowedVlPassiveDb`（默认 +6）               | 低频拖曳阵对安静潜艇衰减小、探得更远            |
| **L12-A2 主动 M/H 距离缩短** | 玩家主动声呐频段含 `M` 或 `H`         | `SonarCheck` 玩家主动 SNR `−ActiveMhRangeDb`（默认 −6） | 高频吸收更快，主动探测距离更短               |
| **L12-A3 主动 M/H 精度补偿** | 监听者开着 M/H 主动声呐              | 被动侧增益 `+ActiveMhPrecisionDb`（默认 +4）             | 「更短但更精」：标量模型下用更快的 TMA 浮现表达高分辨 |
| **L12-B 拖曳 VL 读数提升**   | 玩家艇装备并部署拖曳 VL 阵             | 声呐读数面板 T 行 ≥ 被动读数 `+TowedVlPassiveDb`           | 让界面读数与 A1 探测增益一致（详见下文）        |

![L12 频段修正链路原理图](docs/l12-band-correction-chain.svg)

图中把频段标签到三条落地链路画在一起：A1/A3 进 `CheckSingleSonar` 被动 SNR 锚点（L9-B 后），A2 单独进 `SonarCheck` 玩家主动 SNR，B 进声呐读数面板的 T 行。A1 的拖曳阵 ID 取自监听者自身的 `towedSonarID + GetDeployed()`，不是 `passiveSonarID`；L13 开启时 A1/A2 的固定 ±6 dB 自动中和，A3 与 B 保持独立语义。

![L12 实战模拟：频段配置与探测距离交换](docs/l12-combat-sim.svg)

*模型推演（非实测）：拖曳 VL 被动 `+6 dB` → 距离 ×2.00；主动 M/H `−6 dB` 双程 → 距离 ×0.71（基线 L = 1.00）。A3 的精度增益不体现在距离轴上；L13 开启时 A1/A2 固定项自动中和。*

细节：

- **epicmod 前置依赖**：L12 中唯一依赖 epicmod 的成员是 `VesselMovement.towedArray`（原生 dll 无此字段），共 8 处访问（4 处判空 + 4 处 `GetDeployed()` 调用）——A1 拖曳阵部署判定、L12-B 读数层玩家拖曳阵部署判定、以及另两处 L12 链路里的部署判定。纯原生 dll 下取不到部署状态，**A1 拖曳 VL 增强与 L12-B 拖曳读数提升不生效**（`vl` 恒 0、读数不抬升）；A2 主动 M/H 距离缩短、A3 精度补偿只依赖原生 `sonarFrequencies` 与 `CheckSingleSonar`/`SonarCheck`，**在原生 dll 下仍生效**。L13 距离相关 TL 修正若沿用 A1 的拖曳 VL 判定（`towedSonarID + GetDeployed()`），其拖曳分支同样受限，非拖曳的频段 TL/噪声谱修正不受影响。这是整个 ConformalSonar.dll 目前唯一还需 epicmod 的地方（原生全量编译剩 8 处 `towedArray` 成员错误）；完全脱离 epicmod 需把该字段改为按名反射并以原生部署信号兜底。
- 频段从 `DatabaseSonarData.sonarFrequencies` 反射读取，大小写不敏感；`sonarID < 0` 或数组为空时不生效。
- **A1 的拖曳阵 ID 取自监听者自身的 `Vessel.databaseshipdata.towedSonarID`，而非 `CheckSingleSonar` 的 `passiveSonarID` 参数**。原生该参数永远是艇壳被动声呐 ID（频段 M/L、`isTowed=false`），拖曳阵增益由原生 `GetArrayBonus` 的 `passiveArrayBonus` 单独加、从不替换 ID；若用 `passiveSonarID` 判断 `isTowed && VL` 会恒为 false。A1 还要求 `towedArray.GetDeployed()` 为真。
- A1/A3 注入在被动 SNR 锚点（L9-B 之后），只对 Vessel 监听者（潜艇/水面舰）生效，与 L7/L9-B/L9-E/L11 **共用同一 transpiler**、各自按开关短路、互不干扰。
- **A2 单独注入 `SensorManager.SonarCheck` 的玩家主动 SNR（`num8`）**，而不是 `CheckSingleSonar` 的主动分支：玩家对敌舰的 ping 走 `SonarCheck`，`CheckSingleSonar` 的玩家艇调用点 `mode` 恒为 0（纯被动），其 `mode>0` 主动分支只服务飞机/声呐浮标。早期 A2 挂在 `CheckSingleSonar` 导致玩家开主动声呐时 `mhR` 恒 0，已修正。A2 用独立 transpiler 匹配 `GetActiveSonarNoise → stloc → ldloc → ldloc → add → stloc` 序列，靠第二段 `ldloc`（敌舰处是 `ldsfld`）天然排除敌舰主动那处。
- **L12-B 作用于另一条链路**：游戏内声呐读数面板的 A/P/T 三行来自 `SensorManager.SonarCheck` 写入的 `SensorData.playerSignatureData[0/1/2]`，不是 `CheckSingleSonar`。原生 T（拖曳）读数有两条分支：`passiveArrayBonus>0` 时为 `(被动读数 + arrayBonus.y) × (arrayBonus.y / passiveArrayBonus)`（拖曳阵虽部署但速度/深度/舷角门未过则 `arrayBonus.y=0`，读数被乘成 0）；`passiveArrayBonus<=0` 时**直接写死 0**。后者是数据库静态值（拖曳阵被动灵敏度 − 艇壳被动灵敏度，≤0 被 clamp），与部署无关——这解释了「拖曳阵已部署、界面 VL 读数仍为 0」的现象。L12-B 在**两条分支**的读数写入处都注入：若玩家艇装备并部署拖曳 VL 阵，则 T 读数至少提升到 `被动读数 + TowedVlPassiveDb`，使显示与探测一致。开关 `ReadingBoostEnabled` 默认开启、独立可关。
- **默认开启**（`BandEnabled=true`）。关闭需重启。切换不需碰 DLL。
- 诊断行 `L12[on/vl/mhR/mhP/pDb/aDb/tId/dep/rd/rb/ra/rc/rw]` 随统计窗口输出：`vl`=拖曳 VL 增益次数、`mhR`=主动 M/H 距离惩罚次数、`mhP`=精度补偿次数、`pDb/aDb`=最近一次被动/主动侧修正 dB、`tId`=监听者拖曳阵声呐 ID（-1=未装备）、`dep`=是否部署、`rd/rb/ra`=读数层提升次数与最近提升前/后读数、`rc`=读数层调用总次数、`rw`=最近一次决定码（1=关/2=无艇或ID/3=未部署/4=非VL/5=原生够高/6=已提升）。启动摘要含 `L12 Band=`。
- **当前状态：L12 全部实战验证通过。** A1（部署拖曳 VL 阵 → `vl` 非零、`pDb=6.0`）、A2（开主动 M/H → `mhR` 非零、`aDb=-6.0`，注入点为 `SonarCheck` 玩家主动 SNR）、A3（`mhP` 非零，读装配的 M/H 频段、与是否开机无关）、B 读数层（95 窗全部 `rw=6`=已提升、`rb=0`=原生写死 0、`ra≈被动+6`，面板 VLF 拖曳读数不再为 0）均已实战确认。B 覆盖 if/else 两分支，修复了「部署拖曳阵但面板仍显示 0」。频段↔Hz 区间的映射表暂不落地，因此 L12 不含「目标线谱匹配」子项；signature png 仍是纯显示层。



### L13：频段↔Hz 映射与距离相关声传播（Band-to-Hz calibration）

L12 是**固定 dB**修正，与距离无关；真实吸收的物理效应是**距离相关**的：高频在近距离差别很小、远距离才拉开。L13 把频段标签映射为手工标定的代表频率与参考 Thorp 曲线设计的吸收系数，并把修正下沉到原生声呐方程的 TL 计算点。表中的 α 值是**参考 Thorp 公式标定的设计值**，不是标准 Thorp 公式的直接代入：游戏距离尺度经过压缩，取值按平衡需要缩放（例如 H 标注 3.5 dB/km 而非标准 25 kHz 的约 5.5 dB/km，VL 标注 0 而非常数项），基准仍是原生 0.8 dB/km 的折中值。

**前提**：原生游戏没有 Hz 数据。`DatabaseSonarData` 只有 `sonarFrequencies` 字符串数组（`VL/L/M/H`），`config.txt` 的吸收系数 `0.8 dB/km` 全局共用、与频段无关。因此映射表是本 mod 的**标定设计**。

| 子项              | 内容                                                   | 作用             |
| --------------- | ---------------------------------------------------- | -------------- |
| **L13-A 数据表**   | `[L13 Band Hz]` 下四频段代表频率、Thorp α、缩放 `Scale`          | 纯配置，零 IL       |
| **L13-B 被动 TL** | `CheckSingleSonar` 与 `SonarCheck` 的被动 TL 使用点按监听频段取 α | 低频远距衰减小、探得更远   |
| **L13-C 主动 TL** | 同一 TL 使用点按主动声呐频段取 α；主动方程原生 `2·TL`，惩罚自动翻倍             | 高频远距衰减大、主动距离更短 |
| **L13-D 噪声谱**   | Wenz 式 `ΔNL(f)`，在 L12 既有 SNR 锚点叠加                    | 低频航运/风浪噪声高、高频低 |

![L13 频段↔Hz 标定与距离相关传播原理图](docs/l13-band-hz-chain.svg)

图中把频段标签到传播链的落地路径画在一起：L13-A 标定表算出 `α_eff`，下沉到四个独立 TL 使用点（玩家/敌舰 × 被动/主动），L13-D 的 `ΔNL(f)` 进入 L12 既有 SNR 锚点。与 L12 的 ±6 dB 固定偏移不同，这里的修正随距离累积；L13 开启时自动中和 A1/A2 固定项，A3 精度与 B 读数保留。

![L13 实战模拟：距离相关传播](docs/l13-combat-sim.svg)

*模型推演（非实测）：四频段同心弧传播包络（VL 最远、H 最近）；下半为 TL 随距离累积——近距贴合原生基线、远距拉开，40 km 处 H 与 VL 的 TL 差约 28 dB。*

核心公式（单位 dB/km，相对原生 `0.8` 折中值）：  
`α_eff = 0.8 + Scale × (α_thorp(f) − 0.8)`，clamp ≥ 0；`TL = 20·log10(R米) + α_eff/1000 × R米`。  
默认 `Scale=0.2`：VL `0.64`、L `0.654`、M `0.716`、H `1.34` dB/km。即 M 相对原生略减、H 明显增大；**绝不直接用 Thorp 绝对值**，因为游戏距离尺度经过压缩。

![L13 频段有效吸收系数与原生基线对比](docs/l13-band-alpha.svg)

图中红色虚线是原生固定的 `0.8 dB/km`。VL/L/M 折算后低于基线（吸收更小、传得更远），H 明显高于基线（衰减更快）——这就是「低频探得远、高频距离短」在数学上的直接来源。注意纵轴是**吸收系数**（越小传得越远），与探测距离成反比。

![L13-D Wenz 频段环境噪声谱偏移](docs/l13-wenz-noise.svg)

该偏移以 L 频段为 0 基准，低频（VL `+1.2 dB`）航运/风浪噪声更高、高频（H `−1.6 dB`）更低，按 `NoiseScale=0.2` 缩放后叠加进被动声呐噪声项。因此被动侧 VL 的 SNR 被略压低、H 被略抬高，与 TL 的距离效应方向相反、共同塑造各频段的实际探测包络。

细节：

- **不改 `attenuationFactor` 全局字段**（会污染 L1 鱼雷、L4 诱饵等所有消费者），而是在 4 个使用点把 `ldfld attenuationFactor; ldloc 距离; mul` 整段换成 `L13TlDb*()` 调用：`CheckSingleSonar` 2 处（主方程 + 地形遮挡）、`SonarCheck` 2 处（玩家主方程 + 敌舰遮挡）。主方程 `mode>0` 用 `activeSonarID`，否则用 `passiveSonarID`（部署拖曳 VL 时沿用 L12-A1 的 `towedSonarID + GetDeployed()` 判定）。
- **全局含敌舰**：`CheckSingleSonar` 敌我共享一处 patch，`SonarCheck` 敌舰遮挡点的监听者索引从随后 `enemyvesselsonlevel[j]` 反推；玩家主方程按玩家艇是否正在用主动声呐选频段。
- **与 L12 去重**：L13 开启时，L12-A1 固定 `+6dB` 与 A2 固定 `−6dB` 自动中和，避免双重计分；A3 精度补偿与 B 读数保持独立语义。L13-D 的噪声谱开关独立于 TL 修正，即使 L12 关闭也能单独开启。
- 默认 `BandHzEnabled=true`、`NoiseSpectrumEnabled=true`；关闭需重启。
- **双向 TL 拆分**：`SonarCheck` 原生把玩家/敌舰四条探测链（玩家被动、玩家主动、敌舰被动、敌舰主动）的 TL 共用一个变量。现已拆成四条独立计算，各自按**真实监听者与模式**选频段：玩家被动用玩家艇壳/拖曳 VL、玩家主动用玩家主动声呐、敌舰被动用敌舰艇壳声呐、敌舰主动用敌舰主动声呐。敌舰主动 ping 不再被误记为玩家被动，`ea` 反映真实的敌舰主动 TL 命中。
- 诊断行 `L13[on/tl/p/a/nz/b/al/dt/dn/pt/et/pn/en/pa/ea]`：`on`=TL 修正开关、`tl`=TL 调用次数、`p/a`=被动/主动命中、`nz`=ΔNL 注入次数、`b`=最近频段、`al`=最近 `α_eff`、`dt`=最近相对原生 TL 改变量、`dn`=最近 ΔNL；`pt/et`=监听者为玩家/敌舰的 TL 命中，`pn/en`=监听者为玩家/敌舰的 ΔNL 命中，`pa/ea`=玩家/敌舰监听方的主动 TL 命中（被动方向可由 `pt−pa` / `et−ea` 得出）。启动摘要含 `L13 BandHz=` 与 `L13-split` 四链注入结果。

**当前状态：A/B/C/D 全部实现并通过实战验证；双向 TL 已拆成四条独立链，玩家/敌舰 × 被动/主动四向命中（`pt/pa/et/ea`）与噪声双向（`pn/en`）均已实战确认，默认开启。**

![L13 实战双向探测命中汇总（40 窗口）](docs/l13-bidirectional-hits.svg)

最后一局 40 个统计窗口的四向命中：被动 TL 玩家 `3561` / 敌舰 `4045`，主动 TL 玩家 `600` / 敌舰 `500`，噪声 ΔNL 玩家 `600` / 敌舰 `289`。关键在于**敌舰主动 `ea=500`（39/40 窗口非零）**——这是拆分共享 TL 之前从未取到过的：原生的四条探测链共用一个 TL 变量，敌舰主动 ping 被记为玩家被动，`ea` 结构上恒为 0。拆分后敌舰主动按敌舰自身主动声呐频段独立计算，距离惩罚才真正生效并可验证。

数据自洽性：`pt+et` 对 `tl`、`pn+en` 对 `nz`、`pa+ea` 对 `a` 的差值全部为非负（每窗 2–6），没有重复记账；差额是飞机/浮标等无法归类到具体艇的调用，属预期。L12 去重保持（`vl=0`、`mhr=0`，A3 精度 `mhp=5203` 保留）。本局频段 L×37 / M×3，α `0.65` / `0.72`，`dn=+0.8`，与 `Scale=0.2` 预设一致；启动注入 `L13-split` 四链成功，全日志无 Error / `InvalidProgramException`。

---

## 实测与验证

下列图表来自场景仿真与实战日志，用于核对声呐方程、时间积累与传播增益的行为是否符合物理预期。图中用「主动链」表示鱼雷自行发射声波再接收回波（双程传播），「被动链」表示只接收目标自身辐射噪声（单程传播）。

### 发现概率随距离收敛

![发现概率与信噪比随距离变化](docs/release-detection-vs-distance.png)

两条链的信噪比都随距离按传播损失规律下降，发现概率经 sigmoid 平滑过渡而非硬截断。近距时主动回波因目标强度大而信噪比很高；远距时主动链双程传播的额外损失使其衰减更快，被动链逐渐占优。这与「近距离主动精准、远距离被动更远」的规律一致。

### 时间积累让弱接触提前浮现

![时间积累使弱接触提前跨过探测门限](docs/release-temporal-integration.png)

实线为逐帧独立判定的瞬时发现概率，虚线为按 dwell 周期积累后的结果。持续照射同一弱接触时，积累增益按 `5·log₁₀(1+T/T₀)` 增长（上限 10 dB），使虚线显著早于实线跨过发现门限——这正是真实声呐发现概率随持续观测单调上升的核心机制。

### 航速分工：目标越安静主动越占优

![航速分工：安静时主动占优、噪声升高时被动占优](docs/release-speed-advantage.png)

目标辐射噪声随航速升高。目标安静时自身辐射弱、被动链难以接收，主动回波占优；目标噪声升高时被动链源级升高并反超。在 2 km 标定距离上，约 13 节处两条链信噪比交叉；距离更远时主动链因双程损失需要噪声更高的目标才能追平。这解释了为何「安静目标用主动、高速目标用被动」。

### 表面波导增益随波导强度线性增长

![表面波导增益随波导强度线性增长](docs/release-layer-gain.png)

当鱼雷与目标同处温跃层上方的混合层时，形成低损耗的「表面波导」，接收增益随波导强度线性增长。两次独立实战环境（波导强度 0.21 / 0.55）实测 +2.5 / +6.5 dB，反推出约 12 dB 的统一增益上限，与原生声呐方法一致。跨层时则相反：信号被削弱，且要求连线俯角小于层角门限才会施加惩罚；双方同在层下方则无增益也无惩罚。

### 扫掠记忆在扫出间隙保留确认

![L3-C 扫掠记忆实测](docs/l3c-sweep-memory.png)

本局主动自导实测中，目标从 4352 m 接近到 1655 m，全程处于软距离门内（软门 4206 m、硬门 8412 m），确认次数目标值为 2，属于快捕获。搜索波束扫过目标后留下的间隙里，已积累的确认数并未清零：9 个窗口的间隙计数依次为 0/4/4/4/1/3/3/2/1，第 3/4/7 窗出现确认达标，累计进度达到 2/2。机制上，扫出间隙保留确认数但不计入积分暴露，离开超过 45 秒才按丢失重置；诱饵仍由两阶段反对抗逻辑处理。

### 被动惩罚逐样本覆盖

![L7 被动探测惩罚实测](docs/l7-passive-detect.png)

本局同一枚测试武器形成两段会话，21 个交战窗口的被动惩罚命中数与被动采样数逐一相等，证明每条被动检测样本都被施加惩罚。目标航速字段已确认正确识别：第一段 5→18 节、第二段重锁后 24→27 节；两处 0 节读数与干扰检查高位重合。10 dB 单程惩罚对应的探测距离约缩至 0.32 倍。

### 受损艇体的回波增强

声呐方程的目标强度项会按目标艇体的损坏比例线性增强回波：受损后消声结构破坏、反射增强，满毁时约 +10 dB，且只作用于真实潜艇、不影响诱饵。实战日志按单发鱼雷分段核对，轻度、中度、全毁三档回波增量均落在理论线上，各窗口命中计数与样本数完全一致；目标受损时被动辐射噪声同步上升，与主动侧增强方向一致。增强只是方程中的一项：全毁目标在低源级、远距离条件下仍可能不被发现。

### 诱饵对抗的两阶段行为

主动鱼雷对声学诱饵的完整行为在实战中走通：首次锁定先被欺骗、完全不识破；持续跟踪累计到一定周期后进入二次锁定，按诱饵距离与跟踪时间逐步提高识破概率；一旦识破，该诱饵对这枚鱼雷永久失效，鱼雷继续搜索并锁定真艇。距离很近的诱饵也保留了最低识破概率，不会出现近距死锁；同一场中不同诱饵各自独立判定。识破能力随武器服役年代连续分级——越新的鱼雷越早起疑、越快识破。相关距离、时长与概率均为游戏平衡设计值，不构成任何实测的反对抗成功率。

### 验证状态小结

| 验证项             | 结论                                         | 状态  |
| --------------- | ------------------------------------------ | --- |
| 发现概率随距离收敛       | 两链信噪比按传播损失下降、概率经 sigmoid 平滑过渡              | 已验证 |
| 时间积累            | 弱接触随持续观测提前跨过门限，增益按 `5·log₁₀` 增长            | 已验证 |
| 航速分工            | 约特定航速处主动/被动信噪比交叉，安静目标主动占优                  | 已验证 |
| 表面波导增益          | 两次实战环境实测 +2.5 / +6.5 dB，反推约 12 dB 统一上限     | 已验证 |
| 扫掠记忆            | 波束扫出间隙保留已积累的确认数，达标发现可跨间隙完成                 | 已验证 |
| 被动惩罚            | 逐样本覆盖，惩罚命中数与采样数相等，10 dB 使探测距离缩至约 0.32 倍    | 已验证 |
| 受损艇体回波          | 回波增量随损坏比例线性增长（满毁约 +10 dB），与探测判决解耦          | 已验证 |
| 诱饵对抗            | 两阶段识破并完成永久免疫，能力随年代分级                       | 已验证 |
| 地形遮蔽 / 会聚区      | 遮蔽实测压低信噪比；会聚区中心超出鱼雷交战距离，不影响判定              | 已定稿 |
| 软 baffles（默认开启） | 真渐变已实现，未纳入常规验证                             | 未测  |
| L10-A 空化源级      | 越阈后噪声阶跃并按年代提高阈值；1982 局 Vc 与插值一致、满增量 +12 dB | 已定稿 |
| L10-B 概率判决      | 接触发现 / 丢失改为 sigmoid 概率、消除闪烁；复测无错误          | 已定稿 |
| L10-C 传播连续化     | 跨层与会聚区增益连续；166 窗口全程生效、无错误                  | 已定稿 |
| L11 辐射方向性       | 主动鱼雷噪声按波束定向、波束外衰减回基线；实战日志已验证               | 已验证 |
| L12 频段修正        | 拖曳 VL 被动增强、主动 M/H 更短更精、读数面板同步；默认开启         | 已验证 |
| L13 频段频率标定      | 距离相关吸收修正与频段噪声谱，敌我双向；默认开启                   | 已验证 |

---

---

## 开发记录与诊断字段

以下为 integration 与排错过程中形成的技术记录，发布版不展开。

### L12 链路实现要点

- 频段从 `DatabaseSonarData.sonarFrequencies` 反射读取，大小写不敏感；`sonarID < 0` 或数组为空时不生效。
- **A1 的拖曳阵 ID 取自监听者自身的 `Vessel.databaseshipdata.towedSonarID`，而非 `CheckSingleSonar` 的 `passiveSonarID` 参数**。原生该参数永远是艇壳被动声呐 ID（频段 M/L、`isTowed=false`），拖曳阵增益由原生 `GetArrayBonus` 的 `passiveArrayBonus` 单独加、从不替换 ID；若用 `passiveSonarID` 判断 `isTowed && VL` 会恒为 false。A1 还要求 `towedArray.GetDeployed()` 为真。
- A1/A3 注入在被动 SNR 锚点（L9-B 之后），只对 Vessel 监听者（潜艇/水面舰）生效，与 L7/L9-B/L9-E/L11 **共用同一 transpiler**、各自按开关短路、互不干扰。
- **A2 单独注入 `SensorManager.SonarCheck` 的玩家主动 SNR（`num8`）**，而不是 `CheckSingleSonar` 的主动分支：玩家对敌舰的 ping 走 `SonarCheck`，`CheckSingleSonar` 的玩家艇调用点 `mode` 恒为 0（纯被动），其 `mode>0` 主动分支只服务飞机/声呐浮标。早期 A2 挂在 `CheckSingleSonar` 导致玩家开主动声呐时 `mhR` 恒 0，已修正。A2 用独立 transpiler 匹配 `GetActiveSonarNoise → stloc → ldloc → ldloc → add → stloc` 序列，靠第二段 `ldloc`（敌舰处是 `ldsfld`）天然排除敌舰主动那处。
- **L12-B 作用于另一条链路**：游戏内声呐读数面板的 A/P/T 三行来自 `SensorManager.SonarCheck` 写入的 `SensorData.playerSignatureData[0/1/2]`，不是 `CheckSingleSonar`。原生 T（拖曳）读数有两条分支：`passiveArrayBonus>0` 时为 `(被动读数 + arrayBonus.y) × (arrayBonus.y / passiveArrayBonus)`（拖曳阵虽部署但速度/深度/舷角门未过则 `arrayBonus.y=0`，读数被乘成 0）；`passiveArrayBonus<=0` 时**直接写死 0**。后者是数据库静态值（拖曳阵被动灵敏度 − 艇壳被动灵敏度，≤0 被 clamp），与部署无关——这解释了「拖曳阵已部署、界面 VL 读数仍为 0」的现象。L12-B 在**两条分支**的读数写入处都注入：若玩家艇装备并部署拖曳 VL 阵，则 T 读数至少提升到 `被动读数 + TowedVlPassiveDb`，使显示与探测一致。开关 `ReadingBoostEnabled` 默认开启、独立可关。
- 诊断行 `L12[on/vl/mhR/mhP/pDb/aDb/tId/dep/rd/rb/ra/rc/rw]` 随统计窗口输出：`vl`=拖曳 VL 增益次数、`mhR`=主动 M/H 距离惩罚次数、`mhP`=精度补偿次数、`pDb/aDb`=最近一次被动/主动侧修正 dB、`tId`=监听者拖曳阵声呐 ID（-1=未装备）、`dep`=是否部署、`rd/rb/ra`=读数层提升次数与最近提升前/后读数、`rc`=读数层调用总次数、`rw`=最近一次决定码（1=关/2=无艇或ID/3=未部署/4=非VL/5=原生够高/6=已提升）。启动摘要含 `L12 Band=`。

### L13 链路实现要点

- **不改 `attenuationFactor` 全局字段**（会污染 L1 鱼雷、L4 诱饵等所有消费者），而是在 4 个使用点把 `ldfld attenuationFactor; ldloc 距离; mul` 整段换成 `L13TlDb*()` 调用：`CheckSingleSonar` 2 处（主方程 + 地形遮挡）、`SonarCheck` 2 处（玩家主方程 + 敌舰遮挡）。主方程 `mode>0` 用 `activeSonarID`，否则用 `passiveSonarID`（部署拖曳 VL 时沿用 L12-A1 的 `towedSonarID + GetDeployed()` 判定）。
- **全局含敌舰**：`CheckSingleSonar` 敌我共享一处 patch，`SonarCheck` 敌舰遮挡点的监听者索引从随后 `enemyvesselsonlevel[j]` 反推；玩家主方程按玩家艇是否正在用主动声呐选频段。
- **双向 TL 拆分**：`SonarCheck` 原生把玩家/敌舰四条探测链（玩家被动、玩家主动、敌舰被动、敌舰主动）的 TL 共用一个变量。现已拆成四条独立计算，各自按**真实监听者与模式**选频段：玩家被动用玩家艇壳/拖曳 VL、玩家主动用玩家主动声呐、敌舰被动用敌舰艇壳声呐、敌舰主动用敌舰主动声呐。敌舰主动 ping 不再被误记为玩家被动，`ea` 反映真实的敌舰主动 TL 命中。
- 诊断行 `L13[on/tl/p/a/nz/b/al/dt/dn/pt/et/pn/en/pa/ea]`：`on`=TL 修正开关、`tl`=TL 调用次数、`p/a`=被动/主动命中、`nz`=ΔNL 注入次数、`b`=最近频段、`al`=最近 `α_eff`、`dt`=最近相对原生 TL 改变量、`dn`=最近 ΔNL；`pt/et`=监听者为玩家/敌舰的 TL 命中，`pn/en`=监听者为玩家/敌舰的 ΔNL 命中，`pa/ea`=玩家/敌舰监听方的主动 TL 命中（被动方向可由 `pt−pa` / `et−ea` 得出）。启动摘要含 `L13 BandHz=` 与 `L13-split` 四链注入结果。

### 其它诊断字段

- 交战期统计行：会话按 `T#N` 分段、脱离后 `END` 汇总；L2 层事件 `LAYER±` 补打；`Layer=` 为瞬时层增益、`d=` 为连线俯角。
- L11 诊断 `RadB[on/hits/fac/ratio/last]`：`hits` 为方向性生效次数、`fac` 为最近波束系数（1=满主动、0=被动基线）、`ratio` 为最近归一化方位比。复测中 `hits` 累计 4→35、`fac` 覆盖 0–1、`ratio` 覆盖 0–3.25，无 Error / InvalidProgramException。
- L10-B 复测（18:53）：无 Error、`patched SonarCheck` 成功、`SDet up` 实际增长（本局持续发现态故 `down=0`）。只改玩家探敌舰（`SonarCheck` local 12），不改敌舰探玩家与 `CheckSingleSonar`。

---



## 配置

> **默认开关策略**：所有**玩法功能开关默认全开**，包括 L6 `UseEchoQualityGate`、L9 `SoftBaffles`、L10-B `SonarProbabilisticDetection`、L12 `BandEnabled`、L13 `BandHzEnabled` / `NoiseSpectrumEnabled`。仅两个**诊断日志**开关 `VerboseLog`、`ShowYearDiag` 默认关闭以避免刷屏。

### General

| 配置项               | 默认值    | 范围  | 说明                          |
| ----------------- | ------ | --- | --------------------------- |
| `Enabled`         | `true` | —   | 总开关。关闭时两处门都保持原生行为。          |
| `EdgeStartRatio`  | `0.7`  | 0–1 | L0：归一化角比阈值，低于它的中心区 100% 发现。 |
| `EdgeBaseChance`  | `0.35` | 0–1 | L0：扇角最边沿处的单次发现概率，向中心升到 1。   |
| `DistanceGrading` | `true` | —   | L0：是否启用距离分级。关闭时超距保持原生硬截断。   |
| `Layer1Chance`    | `0.5`  | 0–1 | L0：跨 1 档量程的单次发现概率。          |
| `Layer2Chance`    | `0.2`  | 0–1 | L0：跨 2 档及以上量程的单次发现概率。       |

### L1 SNR

| 配置项                       | 默认值         | 范围                | 说明                                                                      |
| ------------------------- | ----------- | ----------------- | ----------------------------------------------------------------------- |
| `DetectionModel`          | `Empirical` | `Empirical`/`Snr` | 检测模型：L0 经验门 / L1+L2 声呐方程。                                               |
| `SnrThreshold`            | `10`        | −100–200          | 检测阈值 DT（dB），SNR 等于它时 P=50%。                                             |
| `SnrSoftness`             | `4`         | 0.1–50            | sigmoid 软度（dB），越小过渡越陡。                                                  |
| `SnrReceiverSensitivity`  | `38.02`     | 0–200             | 鱼雷导引头等效接收灵敏度（dB），整体抬升 SNR。按双约束标定，1982 年代分级后有效值约 29.06。                  |
| `SnrSensitivityOffset`    | `0`         | −100–200          | 在灵敏度之上的精细微调偏移（dB）。                                                      |
| `SeekerHardRangeFactor`   | `4.0`       | 1–20              | 自适应硬门 = 本枚鱼雷原生 SensorRange × 该倍数；每枚鱼雷独立射程包络。                            |
| `SeekerSoftRangeFactor`   | `2.0`       | 1–20              | 自适应软起点 = 原生 SensorRange × 该倍数。                                          |
| `SeekerHardRangeMeters`   | `8000`      | 500–50000         | 回退硬截止（米），仅在 SensorRange 读取失败时生效。                                        |
| `SeekerSoftRangeMeters`   | `4000`      | 200–50000         | 回退软起点（米），仅在 SensorRange 读取失败时生效。                                        |
| `SeekerSoftAttenDb`       | `0`         | 0–60              | 软起点→硬门段附加 SNR 惩罚（dB），默认 0 表示该段仅靠传播损失衰减。与超量程软门惩罚独立叠加，设 0 不影响后者；详见 L4 正文。 |
| `UseNativeRangeWhenShort` | `true`      | —                 | L4 软距离门：超量程目标放行到 SNR 判定并施加软惩罚，由时间积累增益逐步补偿；`false` 则恢复原生硬截断行为。           |
| `OverRangeMaxPenaltyDb`   | `6`         | 0–40              | L4：自适应硬门处的最大软惩罚（dB），应 ≤ `MaxIntegrationGainDb`。                         |
| `SurfaceUseSnrGate`       | `true`      | —                 | L4：水面舰艇（CAPITAL/ESCORT/MERCHANT）也走 L1/L5 SNR 软距离门与概率判定；`false` 恢复原生几何硬门（约 1 km 才发现全速水面舰）。BIOLOGIC/OILRIG 不受影响。 |
| `UseOwnNoise`             | `true`      | —                 | L4-A：把鱼雷自身航速折算成底噪惩罚。                                                    |
| `OwnNoiseDbAtFullSpeed`   | `4`         | 0–40              | L4-A：满速自噪声惩罚（dB），随航速线性缩放。                                               |
| `OwnNoiseReferenceKnots`  | `40`        | 1–120             | L4-A：满速基准（节）。                                                           |
| `SnrUseAnglePattern`      | `true`      | —                 | 仅在声呐方程模型下生效：按偏角压低信号强度；对概率门模型无影响，两者互斥不叠加。详见 L1 正文。                       |
| `SnrAngleAttenuationDb`   | `12`        | 0–60              | 波束最边沿处的额外 SNR 损失（dB），按偏角平方增长、边沿最大。                                      |

### L2 Propagation

| 配置项                  | 默认值    | 范围 | 说明              |
| -------------------- | ------ | -- | --------------- |
| `UseLayerBonus`      | `true` | —  | 叠加原生层/波导增益。     |
| `UseConvergenceZone` | `true` | —  | 叠加原生会聚区/海底反射增益。 |

### L3 Propagation

| 配置项                      | 默认值    | 范围      | 说明                                               |
| ------------------------ | ------ | ------- | ------------------------------------------------ |
| `UseLandMasking`         | `true` | —       | L3-A：叠加原生地形遮蔽惩罚。                                 |
| `UseTemporalIntegration` | `true` | —       | L3-B：总开关。关闭则回到无记忆的逐帧判定。                          |
| `SampleInterval`         | `2`    | 0.05–30 | L3-B：dwell 周期（秒），两次独立判决的间隔。真实被动声呐 dwell 为 1~10s。 |
| `MaxIntegrationGainDb`   | `10`   | 0–40    | L3-B：积分增益上限（dB）。                                 |
| `DetectionHoldTime`      | `1`    | 0–60    | L3-B：发现后强制通过的保持期（秒），防闪烁。                         |
| `ResetTimeout`           | `12`   | 0.5–120 | L3-B：接触丢失多少秒后清零积累。                               |
| `ConfirmCountEnabled`    | `true` | —       | L3-C：总开关。关闭则回到单次 dwell 即发现。仅作用于舰艇。               |
| `ConfirmNearCount`       | `2`    | 1–60    | L3-C：软门内发现所需累计成功次数。                              |
| `ConfirmFarCount`        | `8`    | 1–60    | L3-C：硬门处发现所需累计成功次数。                              |
| `SweepMemoryTimeout`     | `45`   | 0.5–300 | L3-C：扫掠记忆（秒），须大于单次扫出间隔（约 27s）。                   |

### L5 Active

| 配置项                       | 默认值    | 范围       | 说明                                             |
| ------------------------- | ------ | -------- | ---------------------------------------------- |
| `Enabled`                 | `true` | —        | L5 总开关。关闭则回到纯被动判定。                             |
| `DefaultSonarOutputDb`    | `205`  | 0–300    | 主动声呐源级默认 dB。                                   |
| `DefaultTargetStrengthDb` | `25`   | -50–100  | 目标反射强度默认 dB。                                   |
| `DefaultSensitivityDb`    | `20.5` | -100–100 | 主动灵敏度加项默认 dB。                                  |
| `UseTargetReflection`     | `true` | —        | TS 读目标艇型 `ActiveSonarReflection`，读不到时回退武器侧 TS。 |
| `UseWeaponOverrides`      | `true` | —        | 是否读 weapons.txt 的主动声呐自定义键。                     |
| `UseEchoOnly`             | `true` | —        | 主动鱼雷只用主动回波 SNR 作判据；关闭则回退到 `max(被动,主动)`。        |
| `DecoyUseSnrGate`         | `true` | —        | 三类诱饵也走 SNR 探测门。                                |
| `DecoyGateSourceLevelDb`  | `170`  | 0–250    | 诱饵被动方程的等效辐射源级 dB。                              |
| `DecoyGateTSdB`           | `30`   | -100–100 | 诱饵主动方程的等效回波 TS dB。                             |

### L6 Countermeasures

| 配置项                                                            | 默认值    | 范围       | 说明                                        |
| -------------------------------------------------------------- | ------ | -------- | ----------------------------------------- |
| `Enabled`                                                      | `true` | —        | L6 总开关。关闭则干扰源完全走原生必干扰逻辑。                  |
| `UseAdaptiveDecision`                                          | `true` | —        | 启用距离+锁定时长+周期判定；关闭则退回旧判据。                  |
| `DecisionIntervalSeconds`                                      | `2`    | 0.5–30   | 同一对两次识破判决的间隔秒数。                           |
| `DistanceFactorStepMeters`                                     | `1000` | 10–20000 | 距离每增加该米数，距离因子 +0.1，10km 饱和。               |
| `MinDistFactor`                                                | `0.1`  | 0–1      | 距离因子下限，防近距死锁。                             |
| `FirstLockImmunePeriods`                                       | `8`    | 0–60     | 首次锁定免疫周期数，期间完全不识破。                        |
| `QuadraticFullPeriod`                                          | `8`    | 1–60     | 时间因子在多少周期到 100%。                          |
| `RelockGapSeconds`                                             | `6`    | 0.5–120  | 检查空档超过该值算一次新锁定，保留累计周期。                    |
| `StateTimeoutSeconds`                                          | `60`   | 10–600   | 超过该秒数未检查的状态自动清理。                          |
| `DeficitMarginDb`                                              | `8`    | -50–100  | 旧判据：真艇比诱饵回波强多少 dB 才开始怀疑。                  |
| `DeficitSoftnessDb`                                            | `5`    | 0.5–50   | 旧判据 sigmoid 软度。                           |
| `FixedRejectChance`                                            | `-1`   | -1–1     | 旧判据专用：≥0 时固定识破概率。                         |
| `UseEchoQualityGate`                                           | `true` | —        | 旧判据：附加绝对回波 SNR 质量门，默认开启；标定 SL/NL 后若不识破可关。 |
| `RejectNoisemaker` / `RejectTowedDecoy` / `RejectTorpedoDecoy` | `true` | —        | 是否让主动鱼雷识破三类干扰源。                           |

### L7 Passive Mode

| 配置项                         | 默认值    | 范围    | 说明                                    |
| --------------------------- | ------ | ----- | ------------------------------------- |
| `Enabled`                   | `true` | —     | L7 总开关。                               |
| `StealthReductionDb`        | `30`   | 0–200 | 被动鱼雷辐射噪声折扣 dB。压缩尺度门限仅 10 dB，30 已是强隐身。 |
| `StealthExcludeDecoy`       | `true` | —     | 是否不隐身诱饵类型。                            |
| `PassiveDetectionPenaltyDb` | `10`   | 0–100 | 被动鱼雷自身探测 SNR 惩罚 dB。状态 4 主动鱼雷不受影响。     |

### L8 EccmProfile

| 配置项                         | 默认值             | 范围        | 说明                       |
| --------------------------- | --------------- | --------- | ------------------------ |
| `Enabled`                   | `true`          | —         | L8 总开关。关闭则所有武器用全局基线。     |
| `YearMin` / `YearMax`       | `1955` / `2030` | 1900–2100 | 映射到 ECCM 强度 0 / 1 的服役年份。 |
| `ImmuneSpan`                | `4`             | 0–20      | 首次免疫期调整幅度（周期）。           |
| `FullPeriodSpan`            | `4`             | 0–20      | 公式满值周期调整幅度（周期）。          |
| `DistanceStepScaleSpan`     | `0.5`           | 0–0.9     | 距离因子步长倍率调整幅度。            |
| `GateSourceLevelSpanDb`     | `8`             | 0–40      | 诱饵被动门源级调整 dB。            |
| `GateTargetStrengthSpanDb`  | `6`             | 0–40      | 诱饵主动门 TS 调整 dB。          |
| `SonarOutputSpanDb`         | `20`            | 0–60      | 主动源级年代衰减 dB。             |
| `SonarSensitivitySpanDb`    | `8`             | 0–40      | 主动灵敏度年代衰减 dB。            |
| `SonarTargetStrengthSpanDb` | `6`             | 0–40      | TS 回退值年代衰减 dB。           |

武器块写 `EccmYear=<年份>` 可覆盖内置年代表；同一武器块也可写 `ActiveSonarOutput` / `ActiveTargetStrength` / `ActiveSonarSensitivity` 做主动声呐标定。



### L9 Submarine Sonar

| 配置项                      | 默认值     | 范围      | 说明                          |
| ------------------------ | ------- | ------- | --------------------------- |
| `PassiveTmaEnabled`      | `true`  | —       | 潜艇被动声呐时间积累总开关。              |
| `TmaDwellSeconds`        | `2`     | 0.5–30  | 积分 dwell 周期秒。               |
| `TmaMaxGainDb`           | `10`    | 0–40    | 积分增益上限 dB。                  |
| `TmaResetTimeout`        | `12`    | 2–300   | 接触丢失多少秒后清零积累。               |
| `TmaTorpedoFilter`       | `true`  | —       | L9-C：鱼雷接触用更短 dwell 与更低增益上限。 |
| `TmaTorpedoDwellScale`   | `0.5`   | 0.1–1   | 鱼雷 dwell 倍率。                |
| `TmaTorpedoGainScale`    | `0.4`   | 0–1     | 鱼雷增益上限倍率。                   |
| `SoftBaffles`            | `true`  | —       | L9-D：软化艇尾盲区硬边界，默认开启。        |
| `BaffleStartDeg`         | `150`   | 100–179 | L9-D：渐变起点舷角。                |
| `BaffleMaxPenaltyDb`     | `300`   | 6–300   | L9-D：盲区最大惩罚 dB。             |
| `FixActiveDamagePenalty` | `true`  | —       | L9-E：修复主动分支损伤惩罚的原生 bug。     |

### L10-A Cavitation：空化噪声的临界航速修正

|  |  |  |
| --- | --- | --- |
epicmod 版的空化噪声幅度为 `100/节`（`noiseFromCavitation/(|z|×2)`，随航速升高反而减小），与真实潜艇越过无空泡航速后噪声突增的规律相反；纯原生的幅度项则是固定 `+20 dB`，与航速无关。本项修正把 epicmod 的空化附加改为「低于临界航速不附加、超过后在数节内线性爬升至固定增量」，保留游戏按深度判定空化的机制。玩家舰艇与鱼雷使用同一套辐射噪声计算，因此修正对双方一致生效。默认开启。

冷战早期核潜艇潜望镜深度安静航速仅 ≤4 节，667A 扬基级 7 节即出现梢涡空泡；CIA 1969 年评估中 627 型从 6–7 节提到 12–15 节时窄带 +12 dB、宽带 +14 dB。随设计与推进技术进步，无空泡阈值随之提高，因此临界航速按任务年代从早期锚点线性提升到晚期锚点。目标是在安静航速下保持隐蔽，空化后更容易被被动声呐锁定；15 节主被动交叉不作为标定目标。

**年代从实例读取**：两个日期字段（`LevelLoadData.date`、`EventManager.currentFullDate`）都是实例字段。早期版本对它们用 `GetValue(null)`（静态字段读法），抛 `TargetException` 被静默吞掉，导致所有任务年份都回退 1982、年代分级实际未生效。现改为沿原生静态单例 `UIFunctions.globaluifunctions` 逐级取实例：主路径 `.levelloadmanager.levelloaddata.date`（任务 `Date=` 行），兜底 `.campaignmanager.eventManager.currentFullDate`（战役日历）；`GetValue(null)` 只用于静态的 `globaluifunctions`。两版 dll 字段名一致，全程反射无编译期依赖，解析年份按日期文本缓存（换任务自动重算）。统计行的 `yr=` 现在显示真实任务年份。

**仅依赖原生 dll 即可生效**：L10-A 不引用任何 epicmod 独有成员。艇型判定选 Vc 锚点时按名反射 epicmod 注入的 `DatabaseShipData.isDiesel`，纯原生环境无此字段时退回原生 `DatabaseShipData.submergedspeed`（核艇 ≥22 kn、柴电 17–20 kn，阈值 22 kn）；transpiler 以 ldfld 后的第一个 `add` 为终点锚点，原生（固定 +20、无 div）与 epicmod（递减、有 div）两版 IL 均能 patch。L10-A 代码已单独抽出用原生 `Assembly-CSharp.bak` 编译通过（0 错误 0 警告）。L5/L8 的武器 override 表也把 epicmod 独有的 `GameDataManager.searchFolders` 按名反射读取，原生环境读不到时跳过 override、内置年份表/默认值照常生效。

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `CavitationModel` | `true` | — | 总开关。关闭即恢复原有效果。 |
| `CavJumpDb` | `12` | 0–60 | 满增量 dB，取早期核潜艇实测量级。 |
| `CavRampKnots` | `3` | 0.1–30 | 越过临界航速后爬升至满增量所需节数。 |
| `CavCriticalKnotsNuclear` | `7` | 0–40 | 核动力艇早期无空泡临界航速（节）。 |
| `CavCriticalKnotsDiesel` | `6` | 0–40 | 常规动力艇早期无空泡临界航速（节）。 |
| `CavEraScaling` | `true` | — | 按任务年代提升临界航速；关闭则固定早期值。 |
| `CavEraYearMin` / `CavEraYearMax` | `1955` / `2005` | 1900–2100 | 早期/晚期锚点年份。 |
| `CavEraYearFallback` | `1982` | 1900–2100 | 读不到任务日期时采用的年份。 |
| `CavCriticalKnotsNuclearLate` | `10` | 0–40 | 核动力艇晚期锚点（节），保守设计判断值。 |
| `CavCriticalKnotsDieselLate` | `8` | 0–40 | 常规动力艇晚期锚点（节），保守设计判断值。 |

开启后，安静航速以下的可探测性不变；越过临界航速的目标更容易被被动发现。1955/1982/2005 年的核艇临界航速约为 7.0/8.6/10.0 节，被动首次占优约在 9/10/12 节。原灵敏度标定值无需调整。

### L10-B 舰艇声呐概率判决（可选）

游戏原本用固定阈值判决玩家是否发现敌舰，接近阈值的接触会反复闪烁。本项把它改为统计判决：接触按 sigmoid 曲线给出的概率被发现或丢失，并保留原有的双阈值迟滞，使接触变化更平滑。**只影响玩家自己的声呐接触**，不改变敌舰发现玩家的难度，也不影响鱼雷。默认开启（设 `SonarProbabilisticDetection=false` 回到与原版游戏一致）。

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `SonarProbabilisticDetection` | `true` | — | 总开关。默认开启，玩家发现敌舰为概率判决；关闭恢复原样。 |
| `SonarDetectSoftness` | `4` | 0.1–50 | 概率过渡的软度（分贝）。越小越接近硬阈值，越大越平滑。 |
| `SonarDetectDisableJitter` | `true` | — | 概率判决开启时抑制游戏原有的会聚区幅度抖动，避免随机性叠加。 |


### L10-C 层与会聚区增益连续化

游戏把层增益与会聚区增益做成离散档位，接触解算在边界处会突然跳变。本项改为连续曲线：跨层按俯角平滑衰减，会聚区改成高斯主瓣。同层满值与海底反射保持游戏原样；玩家舰、敌舰与鱼雷共用同一套增益，一并生效。默认开启。

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `ContinuousPropagation` | `true` | — | 总开关。关闭即恢复游戏的离散档位。 |
| `CzGaussianWidth` | `0.1` | 0.02–0.5 | 高斯主瓣宽度占会聚区距离的比例。0.1 对应游戏原有窗口；值越小主瓣越窄。 |


### L11 Active Radiation

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `ActiveRadBeamEnabled` | `true` | — | L11 总开关。关闭则主动鱼雷辐射噪声完全走原生（全向）。 |
| `ActiveRadBeamCoreRatio` | `0.7` | 0–5 | 波束核心方位比，`ratio ≤ 此值` 听到满主动噪声。 |
| `ActiveRadBeamTailRatio` | `0.5` | 0.01–5 | 波束外滚降宽度（ratio 单位），越大过渡越宽。 |

### L12 Frequency Band

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `BandEnabled` | `true` | — | L12 总开关，默认开启；关闭即回退原生频段无关方程。 |
| `TowedVlPassiveDb` | `6` | 0–30 | 拖曳 VL 被动增益 dB，越大探安静潜艇越远；同时作为读数面板提升量。 |
| `ActiveMhRangeDb` | `6` | 0–30 | 主动 M/H 距离惩罚 dB，越大探测距离越短。 |
| `ActiveMhPrecisionDb` | `4` | 0–30 | 主动 M/H 精度补偿 dB，越大解算越快越精。 |
| `ReadingBoostEnabled` | `true` | — | 声呐读数面板的拖曳（T）行随部署的拖曳 VL 阵同步反映增益；关闭则读数回退原生。 |

### L13 Band Hz

| 配置项 | 默认值 | 范围 | 说明 |
| ------ | ------ | ---- | ---- |
| `BandHzEnabled` | `true` | — | L13 距离相关吸收修正总开关，默认开启；开启时中和 L12 两项固定 dB 距离修正。 |
| `Scale` | `0.2` | 0–1 | 相对原生吸收基准的缩放。0 为原生，1 为完整物理值（不推荐）。 |
| `HzVL` / `HzL` / `HzM` / `HzH` | `50` / `1000` / `5000` / `25000` | — | 四频段代表频率，仅用于标定说明；**改它不影响判定**，真正生效的是下面四项 `Alpha*DbKm`。 |
| `AlphaVLDbKm` / `AlphaLDbKm` / `AlphaMDbKm` / `AlphaHDbKm` | `0` / `0.07` / `0.38` / `3.5` | — | 对应频率的吸收系数（dB/km）。 |
| `NoiseSpectrumEnabled` | `true` | — | L13 频段噪声谱开关，默认开启，独立于吸收修正。 |
| `NoiseScale` | `0.2` | 0–1 | 频段噪声谱偏移的缩放。 |
| `NoiseVLDb` / `NoiseLDb` / `NoiseMDb` / `NoiseHDb` | `6` / `0` / `-4` / `-8` | — | 相对 L 频段的噪声偏移（缩放前）。 |

### weapons.txt 自定义键（写法与优先级）

`UseWeaponOverrides`（主动声呐）与 `EccmYear`（年代分级）共用一套 `weapons.txt` 解析约定。四个键写在目标武器的 `WeaponObjectReference` 块内，键名不区分大小写，原生解析器忽略未知键：

```
WeaponObjectReference=<prefab>
ActiveSonarOutput=<绝对 dB>
ActiveTargetStrength=<dB>
ActiveSonarSensitivity=<dB>
EccmYear=<服役年份>
```

| 键                        | 作用                      | 缺省回退                      |
| ------------------------ | ----------------------- | ------------------------- |
| `ActiveSonarOutput`      | 主动声呐源级（绝对 dB）           | `DefaultSonarOutputDb`    |
| `ActiveTargetStrength`   | 武器侧反射强度（真实目标 TS 不可读时生效） | `DefaultTargetStrengthDb` |
| `ActiveSonarSensitivity` | 主动灵敏度加项                 | `DefaultSensitivityDb`    |
| `EccmYear`               | 服役年份 → ECCM 强度          | 内置年代表，未收录用全局基线            |

优先级：① 靠前搜索目录（override）先到先得，同一武器后续重复键忽略；② 块内缺省回退对应的 `Default*` 配置值，`EccmYear` 缺省回退内置年代表；③ 年代衰减叠加在武器值之上而非覆盖：`有效值 = 武器值或默认值 − (1−s)·Span`，2030（`s=1`）保持原值、越老扣减越多；④ `UseWeaponOverrides=false` 只关闭三个 `ActiveSonar*` 键，`EccmEnabled=false` 关闭 `EccmYear` 与年代分级，两者互不干涉。即：`EccmYear` 决定扣减多少，武器块决定从多少开始扣；`EccmYear` 覆盖的是内置年代表，不是武器声呐值。

> BepInEx 的 `Config.Bind` 在 `.cfg` 文件已存在时以文件值为准：修改源码默认值不会覆盖旧配置，需手动同步 cfg 或删掉旧文件让插件重建。


## 从源码构建

修改 `ConformalSonar.csproj` 中的 4 处 `HintPath`，指向你自己的 Cold Waters 与 BepInEx 安装路径，然后：

```bat
dotnet build -c Release
```

输出为 `bin/ConformalSonar.dll`。需要支持 `net35` 目标的 .NET SDK，以及 `Microsoft.NETFramework.ReferenceAssemblies.net35` 包。

## 已知限制

所有配置项均在插件启动时读取，切换模型或关闭某一层后须重启游戏才生效；运行中修改配置文件不会立即改变判定：

- **检测模型切换（`DetectionModel`）**：`Empirical` 与 `Snr` 是互斥分支，切换后判定路径干净分离，不会两套同时生效。切换前的积累状态不会带入新模型：判定超时后自动重置，重新积累；场景切换亦会清空。诊断中的跟踪计数可能短暂保留旧值，但不参与判定，重启后清空。
- **关闭时间积累（`UseTemporalIntegration=false`）**：退化为无记忆的逐帧判定，依赖时间积累的累计确认随之失效。重新开启后从零开始积累，与关闭前状态无关。
- **关闭累计确认（`ConfirmCountEnabled=false`）**：确认次数降为 1、扫掠记忆停用，退化为单次判决即发现。诱饵判定不走这条路径，不受影响。
- **关闭主动声呐方程（L5 配置节 `Enabled=false`）**：只保留被动判定，被动/主动取较优的逻辑一并跳过。诱饵识破所用的主动回波判据是独立机制，不随 L5 关闭而关闭——这是设计上的独立，不是漏关。
- **关闭诱饵对抗（L6 配置节 `Enabled=false`）**：补丁在装载时不注入，识破判定也提前返回，行为完全回退到原生受干扰状态。
- **关闭年代分级（L8 配置节 `Enabled=false`）**：所有武器回到全局基线值，年代扣减与偏移均失效，不存在除零或越界。`weapons.txt` 中的武器声呐参数由独立路径读取，不受该开关影响，仍然生效。
- `Empirical` 模式的概率门没有时间节流，每帧独立判定；长时间停留在边沿/超距区最终仍会发现目标，只是期望时间更长。时间积累仅在 `Snr` 模式生效。



- 地形遮蔽只在鱼雷与目标之间有陆地时生效；开阔水域不触发属正常。
- 探测状态按（鱼雷实例 × 目标实例）维护并定期清理死接触；场景切换时自动重置积累。L3-C 依赖 `UseTemporalIntegration=true`。
- 鱼雷导引头的 L0–L4 检测增强只对水下目标（`shipType == "SUBMARINE"`）生效；诱饵另走 L5/L6 独立探测门与对抗逻辑。
- 源级依赖 `GetVesselNoiseLevel`，该函数为玩家声呐设计，对某些目标可能出现噪声级双峰；这是游戏特性。
- 会聚区是游戏随机 + 地形生成的，并非每局都有。
- L9-A（主动声呐 TS 修复，`ActiveTargetTsFix`）已弃用并从代码中移除：早期版本曾在 `CheckSingleSonar` 的 `targetStrength` 注入过「改用目标真实 TS」的修复，实测确认无作用。玩家主动 ping 敌舰的真实路径是 `SensorManager.SonarCheck()`，其原生已使用敌舰的真实 `activesonarreflection`（敌舰 ping 玩家则用玩家艇 TS，亦正确）；而 `CheckSingleSonar` 的 7 个调用点 contact 全是玩家自身舰艇、鱼雷或武器，没有敌舰，故该修复已取消。
- 已在 Unity 5.4 / Mono / x86 与 BepInEx 5.4.23.6 的 Cold Waters 上测试。

## 许可证

MIT
