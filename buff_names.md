# UAC `-p buff <名称>` 可尝试的行为名（源码提取）

## 结论 / 机制

- 聊天处理器 `I11I11I11` 在 [UACMain.galaxy](D:/code/tmp/uac/src/d8940fc6c462_Base.SC2Data_UACMain.galaxy) L25708 起。L25715 校验首个词为 `p`，L25720 的 `BUFF` 分支执行：
  `UnitBehaviorAdd(UnitGroupLoopCurrent(), StringWord(聊天原文, 3), UnitGroupLoopCurrent(), 1)`；循环对象是 `UnitGroupSelected(EventPlayer())`。
- 也就是说：`-p buff <第3个词>` 会把第3个词**原样当作 SC2 behavior ID**，给施法者当前选中的每个单位加 1 层。子命令 `BUFF` 会被转大写比较，但行为名不做大小写转换，请按原样大小写输入。
- 源码没有白名单/枚举校验；下列名单是从源码中所有 `UnitBehaviorAdd`（`PsOpenThread` 包装，共 594 处调用）和 `UnitBehaviorRemove`（`Il1lIll1l` 包装，共 249 处）的字符串字面量里提取的**确实被地图使用过的行为 ID**。
- 源码里没有字面量的 behavior（包括地图数据里定义但 Galaxy 没直接引用的、标准对战 behavior）理论上同样可作为参数，但无法从当前源码证实，需实测。
- 名称相同的行为在不同单位上效果可能不同；部分看起来像增益的 ID 实际是内部/武器/职业状态，乱加可能卡动画、卡武器、掉buff或崩逻辑，建议只在单人沙盒里玩。

## 推荐优先尝试

### 通用增益 / 生存 / 防御

`MOSBuff`, `BloodLustBuff`, `Sprint`, `Plus1MS`, `CatchingUp`, `ENHASpeed`, `Evasion10`, `Regenerator`, `PhotonShield`, `DefensiveMatrixInjection2`, `Immunity`, `Immunity2`, `Invulnerable`, `LNInvulnerability`, `TempInvu`, `TempInvun3Sec`, `DamageTakenNone`, `DamageTakenReducution80`, `CannotBeSlowed`, `Unstoppable`, `UnstoppableT1`, `Cleansing`, `AntiGravity`, `TimeStopped`, `PermanentlyCloaked`, `Energetic`, `EnergyCellBoost`, `CarryFuel`, `LifeInstance`

### 角色强化 / 被动 / 药物

`CognitiveEnhancement`, `AnabolicPerformanceEnhancement`, `PainKiller`, `ImprovedCognitiveEnhancement`, `ImprovedAnabolicPerformanceEnhancement`, `ImprovedPainKiller`, `KevlarBodyArmor`, `ToughAsNails`, `QuickThinking`, `BornToLead`, `PureBlood`, `Hawkeye`, `Intellectual`, `TwinkleToes`, `Marksmanship4C`, `WhizKid`, `WhizKidApplyToAbility`

### 武器 / 射击 / 冷却 / 装填

`HGLDCooling`, `SystemRestore`, `ReloadBonus`, `AutoSwitchRounds`, `BurstFire`, `BurstFire2`, `BurstFireFullyAutomatic`, `BurstFireRA`, `BurstFireStacks`, `Synthesizer`, `Synthesizer2`, `Synthesizer3`, `A10Acc`, `Ah25SpeedBoost`, `EquipRifleBasic`, `EquipAS50`, `M41SAW`, `HK42`, `StynerBR2`, `RifleButtRA`, `RAMTAV`, `LSLR`, `HGLD`, `WT_Damage`, `WT_Cooldown`

### 探测 / 照明 / 辅助

`AllyReveal`, `Flashlight`, `FlashlightReveal`, `BinocularAIHero`, `LaserDesignator`, `JTACAC130Range`, `MedicNanoAI`, `MedicBTAI`, `MobileSensorMSNewHeartBeatRadar`, `MobileSensorMSNewMotionRadar`, `MobileSensorMSNewPMCRadar`

### 特殊状态 / 增益机制

`PhaseShift`, `PhaseShiftPre`, `Mutation`, `Property2Add`, `Modifier22`, `PlayerModifier`, `NewPlayerModifier`, `RankModifier`, `DifficultyModifier`, `DifficultyModifierBoss`, `MultiControlModify`, `MultiControlModify2`, `PassivationCarapaceBase`, `RongYanChongRegenCarapace`, `RongYanChongSlow`, `RongYanChongSlowAura`, `TerrainDamageResponse1Hit`, `TerrainDamageResponse2Hit6Second`, `TerrainDamageResponse2HitImmediate`, `Thunderstorm`, `MutatorBarrier`, `MutatorBloodFrenzy`, `MutatorMultiNegation`, `MutatorMultiNegationBroken`, `MutatorNightStalker`, `MutatorShadowStormPhase`, `MutatorStormCloudBlizzardDisable`, `MaterialDestructionField`, `EMPIndicator`

### 负面 / 减益 / 伤害（慎用）

`Jammed`, `Disoriented`, `ReducedVision`, `Overheated`, `Encumbered`, `Encumbered2`, `EncumberedStacks`, `EscortingSlow`, `PatrollingSlow`, `SuitMalfunction`, `JumpInjury`, `TraumaticBrainInjury`, `FrostBite`, `NecroticVenom`, `NeurotoxicVenom`, `ScorpioPoison`, `ParasiticInfection`, `KillXPHalf`, `SystemRestoreCooldown`, `CrystalOverdriveFullCooldown`, `CrystalHeatMem`, `PrismLaserOverheat`, `Jumped`, `PsiDecimatorDamage`

### 内部 / 召唤 / 皮肤光标类（不建议乱试）

`CBossM`, `CRankM`, `CZombieM`, `DarkSealAI`, `DrainAI`, `UndeadChargeAI`, `CritterWander`, `PetFollower`, `SingleRecalled`, `KillsToCaster`, `KillszToCaster`, `FragAIGrouporHero`, `FuelDischargeAIGroupHero`, `FlareGunAIHero`, `GroundFlareAIHero`, `JTACAC130FireLocation`, `JTACAH92BlackfootTimedLifeVisual`, `UACHeroSkinActive`, `UACHeroSkinHideEquipment`, `UACHeroSkinNoAttackAnim`, `UACHeroSkinNoWhiteRing`, `UACJGCursorDCM6200I`, `UACJGCursorSimple`, `UACJTACCursorSimple`, `UAC_IndicatorFadeDelay`, `NoDraw`, `LightFilter`, `ADD`, `SIEK`, `FSSAS`, `YFWEYZ`

## 全部从 UnitBehaviorAdd 字面量提取的名称（235 个）

`A10Acc`, `ADD`, `Ah25SpeedBoost`, `AllyReveal`, `AnabolicPerformanceEnhancement`, `AntiGravity`, `ArmamentEnergyLinking`, `ArmamentFSSelected`, `ArmamentMainHero`, `AutoSwitchRounds`, `BinocularAIHero`, `BloodLustBuff`, `BornToLead`, `BurstFire`, `BurstFire2`, `BurstFireFullyAutomatic`, `BurstFireRA`, `BurstFireStacks`, `CBossM`, `CRankM`, `CSSurgeConverter`, `CSSurgeConverterDrain`, `CYStoneWallSpellReducer`, `CYStoneWallSpellReducerFused`, `CZombieM`, `CannotBeSlowed`, `CarryFuel`, `CatchingUp`, `Cleansing`, `CognitiveEnhancement`, `CollectingSample`, `CritterWander`, `CrystalHeatMem`, `CrystalOverdriveFullCooldown`, `DamageTakenNone`, `DamageTakenReducution80`, `DarkSealAI`, `DefensiveMatrixInjection2`, `DehakaHealBig`, `DetonationHeavyNuclearMissile`, `DifficultyModifier`, `DifficultyModifierBoss`, `Disoriented`, `DrainAI`, `EMModifier3085`, `EMModifierGT85`, `EMModifierLT30`, `EMPIndicator`, `ENHASpeed`, `ESystemReboot`, `Encumbered`, `Encumbered2`, `EncumberedStacks`, `Energetic`, `EnergyCellBoost`, `EquipAS50`, `EquipRifleBasic`, `EscortingSlow`, `Evasion10`, `FSSAS`, `FlareGunAIHero`, `Flashlight`, `FlashlightReveal`, `FragAIGrouporHero`, `FrostBite`, `FuelDischargeAIGroupHero`, `GeneratorLeech`, `GlazeGhost`, `GlazeHellFire`, `GlazeProdigy`, `GroundFlareAIHero`, `HGEXDamageAmplifier`, `HGLD`, `HGLDCooling`, `HK42`, `Hawkeye`, `Immunity`, `Immunity2`, `ImprovedAnabolicPerformanceEnhancement`, `ImprovedCognitiveEnhancement`, `ImprovedPainKiller`, `Intellectual`, `Invulnerable`, `JTACAC130FireLocation`, `JTACAC130Range`, `JTACAH92BlackfootTimedLifeVisual`, `Jammed`, `JumpInjury`, `Jumped`, `KevlarBodyArmor`, `KillXPHalf`, `KillsToCaster`, `KillszToCaster`, `LNInvulnerability`, `LSLR`, `LaserDesignator`, `LifeInstance`, `LiftBootsIn`, `LightFilter`, `M41SAW`, `MERCPrimaryReloading`, `MERCSteadyAimAdjustment`, `MERCWeaponryReloading`, `MOPEnergyCellOnHero`, `MOPFieldTuning`, `MOPHydrogenCellOnHero`, `MOPMechReloading`, `MOPMechSuitEnergyConjoined`, `MOPPilotReloading`, `MOSBuff`, `Marksmanship4C`, `MaterialDestructionField`, `MedicBTAI`, `MedicNanoAI`, `MobileSensorMSNewHeartBeatRadar`, `MobileSensorMSNewMotionRadar`, `MobileSensorMSNewPMCRadar`, `Modifier22`, `MotionSensorTimedLifeLegacy`, `MultiControlModify`, `MultiControlModify2`, `Mutation`, `MutatorBarrier`, `MutatorBloodFrenzy`, `MutatorMultiNegation`, `MutatorMultiNegationBroken`, `MutatorNightStalker`, `MutatorShadowStormPhase`, `MutatorStormCloudBlizzardDisable`, `NapalmBurn5`, `NecroticVenom`, `NegativePolarity`, `NeurotoxicVenom`, `NewPlayerModifier`, `NoDraw`, `Overheated`, `PDWExpertiseMoveCost`, `PMCExplosionReduction`, `PainKiller`, `ParasiticInfection`, `PassivationCarapaceBase`, `PatrollingSlow`, `PermanentlyCloaked`, `PetFollower`, `PhaseShift`, `PhaseShiftPre`, `PhotonShield`, `PlayerHandicap`, `PlayerModifier`, `Plus1MS`, `PolarityShiftEnergyRegen`, `PositivePolarity`, `PrismLaserOverheat`, `Property2Add`, `PsiDecimatorDamage`, `PureBlood`, `QuickThinking`, `RACommandoCamouflageAI`, `RAMTAV`, `RankModifier`, `ReducedVision`, `Regenerator`, `Region14GO`, `ReloadBonus`, `RepairingTower`, `RifleButtRA`, `RongYanChongRegenCarapace`, `RongYanChongSlow`, `RongYanChongSlowAura`, `SDMCSDamageAmplifier`, `SDMCSFakePeDamageBehavior`, `SDMCSNerfA1`, `SHFeedSpent`, `SIEK`, `ScorpioPoison`, `SingleRecalled`, `SkyMatrixHealLock`, `Sprint`, `StickyFuelWeaponRange`, `StynerBR2`, `SuitMalfunction`, `SupremeSentinel4`, `SupremeSentinel6`, `Synthesizer`, `Synthesizer2`, `Synthesizer3`, `SystemRestore`, `SystemRestoreCooldown`, `TempInvu`, `TempInvun3Sec`, `TerrainDamageResponse1Hit`, `TerrainDamageResponse2Hit6Second`, `TerrainDamageResponse2HitImmediate`, `TerranMinimapLargeDetonation`, `Thunderstorm`, `TimeStopped`, `ToughAsNails`, `TraumaticBrainInjury`, `TwinkleToes`, `UACHeroSkinActive`, `UACHeroSkinHideEquipment`, `UACHeroSkinNoAttackAnim`, `UACHeroSkinNoWhiteRing`, `UACJGCursorDCM6200I`, `UACJGCursorSimple`, `UACJTACCursorSimple`, `UACTeamReviveAvailable`, `UAC_IndicatorFadeDelay`, `UndeadChargeAI`, `Unpowered`, `Unpowered2`, `Unstoppable`, `UnstoppableT1`, `VeteranCostOnly`, `WT_Cooldown`, `WT_Damage`, `WeaponsHold`, `WhizKid`, `WhizKidApplyToAbility`, `YFWEYZ`, `YiZhiZhanDouAndMove`, `dbHero094rAI`, `dbHero094rAI2`, `dbHero09_1_4_00`, `dbbe_viewj_0j675`, `dbbe_viewj_2j1`, `dbbe_viewj_2j25`, `dbbe_viewj_2j252`, `dbdo09_1_0t_012`, `dbdo09_1_0t_16`, `dbdo14_1_4r`, `dbdo14_1_4r_01`, `dbdo14_1_4r_02`, `dbdo14_2_4r`, `yizhizhuanshen`

## 仅出现在 UnitBehaviorRemove、未直接 UnitBehaviorAdd 的补集（47 个）

`ArmamentReconfiguring`, `ArmamentReconfiguringFieldRig`, `ArmamentWorkStabilizer`, `ArmamentWorkStabilizerFieldRig`, `AutomaticMode`, `CausticGoo`, `Choked`, `Choking`, `ClassIIIHemmorrhaging`, `DebilitatingInfection`, `DefensiveMatrixInjection`, `EnergyLeak`, `FracturedArm`, `FracturedLeg`, `GeneratorPowering`, `HGEXAcc`, `HurricaneAI`, `MERCMk53OCSW`, `MERCReloadingGrenadeLauncher`, `MERCReloadingRailgun`, `MERCRifleVisualOverride`, `MERCSteadyAim`, `MERCXM35MAR`, `MalignantInfection`, `MechPowerGlaze2`, `MinorLacerations`, `MotionSensorTimedLife`, `OrbitalStrikeEMPAbility`, `OrbitalStrikeEMPMovement`, `Overheat`, `PhaseShift3Sig`, `Pulled`, `ReconnaissanceFieldCameraHeartBeatRadar`, `ReconnaissanceFieldCameraMotionRadar`, `ReconnaissanceFieldCameraPMCRadar`, `ShotgunDamageTurner01`, `ShotgunDamageTurner03`, `ShotgunDamageTurner07`, `ShotgunDamageTurner10`, `ShotgunDamageTurner15`, `ShotgunDamageTurner20`, `TimedLife5Sec`, `TimedLifeDetonationHeavyNuclearMissileCloud`, `UnidentifiedInfection`, `dbdo09_1_4r_02`, `dbdo14_1_2w_08`, `dbdo14_2_4r_02`

## 附：源码证据位置

- `-p buff` 分支：[UACMain.galaxy L25720](D:/code/tmp/uac/src/d8940fc6c462_Base.SC2Data_UACMain.galaxy#L25720)
- `PsOpenThread` 包装定义 L4031 → 经 `lIll1ll1[397]` → `llIII1lIl()` 调 `UnitBehaviorAdd`
- `Il1lIll1l` 包装定义 L4066 → `lIll1ll1[408]` → `l11lIIl1I()` 调 `UnitBehaviorRemove`
- 全量提取结果：[buff_names.json](D:/code/tmp/uac/buff_names.json)；逐行名称：[buff_names.txt](D:/code/tmp/uac/buff_names.txt)
