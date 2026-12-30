# Aura · Unreal Engine 5 GAS 学习记录

这是我跟随 Stephen Ulibarri 的 Unreal Engine 5 Gameplay Ability System 课程学习时使用的示例工程。项目设计、玩法实现和原始代码来自 [DruidMech/GameplayAbilitySystem_Aura](https://github.com/DruidMech/GameplayAbilitySystem_Aura)。本仓库是原项目的 Fork，我在这里整理学习体会，工程源码沿用课程版本。

## 我是怎样读这个项目的

我从一个具体问题入手：玩家点击地面施放技能后，服务器怎样知道目标在哪，伤害又是怎样反映到血条上的？

1. **确定目标。** 在 [TargetDataUnderMouse](Source/Aura/Private/AbilitySystem/AbilityTasks/TargetDataUnderMouse.cpp) 中，本地玩家的鼠标命中结果被封装成目标数据。服务器按技能和预测键接收这份数据。这里让我印象最深的是，数据可能先于回调注册到达，所以注册后还要检查是否已有数据。
2. **结算伤害。** 对照 [ExecCalc_Damage](Source/Aura/Private/AbilitySystem/ExecCalc/ExecCalc_Damage.cpp) 和 [AuraAttributeSet](Source/Aura/Private/AbilitySystem/AuraAttributeSet.cpp)，可以把伤害数值的计算与扣除生命、处理死亡等后续行为分开理解。
3. **更新界面。** [OverlayWidgetController](Source/Aura/Private/UI/WidgetController/OverlayWidgetController.cpp) 既要把当前属性交给刚创建的界面，也要监听后续变化。只监听变化的话，玩家在第一次受伤前可能看不到正确的初始血量。

## 从课程练习到个人实践

我在自己的第一人称联机射击原型 [Hunter](https://github.com/whzzz-zzz/Hunter) 中尝试应用这些思路。与鼠标选点施法相比，射击需要处理连续开火、弹匣状态和命中判定。我把射线检测与扣弹放在服务器端，并在客户端区分本地预测和服务器回传，避免同一发子弹重复触发反馈。

- [Hunter 的服务器射击判定](https://github.com/whzzz-zzz/Hunter/blob/main/Source/Hunter/Combat/HunterWeaponFire.cpp)
- [Hunter 的 HUD 数据绑定](https://github.com/whzzz-zzz/Hunter/blob/main/Source/Hunter/UI/HUD/HunterHUDPresenter.cpp)
