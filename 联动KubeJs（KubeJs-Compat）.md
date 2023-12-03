# 事件
所有事件都以OTDEvents为前缀，例如OTDEvents.preSummonTower事件。

| 事件名 | 额外标识 | 触发端 | 描述 |
| --- | --- | --- | --- |
| preSummonTower | 无 | 服务端 | 放置防御塔前触发，可取消。 |
| postSummonTower | 无 | 服务端 | 放置防御塔成功后触发。 |
| bulletHit | 无 | 服务端 | 子弹撞击实体或方块时触发。 |
| shootBullet | 无 | 服务端 | 防御塔发射子弹时触发。 |
| targetFilter | 无 | 服务端 | 过滤器触发。 |
| entityEffect | 无 | 服务端 | 作用组件触发。 |

## preSummonTower
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| player | Player | get | 召唤者。 |
| hand | Hand | get | 召唤物品的手。 |
| itemStack | ItemStack | get | 召唤物。 |
| targetEntity | Entity | get | 在什么实体上召唤，可空。 |
| targetPos | BlockPos | get | 在什么位置上召唤，可空。 |

## postSummonTower
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| player | Player | get | 召唤者。 |
| hand | Hand | get | 召唤物品的手。 |
| itemStack | ItemStack | get | 召唤物。 |
| targetEntity | Entity | get | 在什么实体上召唤，可空。 |
| targetPos | BlockPos | get | 在什么位置上召唤，可空。 |
| towerEntity | Entity | get | 召唤出来的实体。 |

## bulletHit
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| bulletEntity | BulletEntity | get | 子弹实体。 |
| blockHitResult | BlockHitResult | get | 方块碰撞结果，可空。 |
| entityHitResult | EntityHitResult | get | 实体碰撞结果，可空。 |

## shootBullet
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| bulletEntity | BulletEntity | get | 子弹实体。 |
| entity | LivingEntity | get | 发射者。 |

## targetFilter
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| target | Entity | get | 过滤的目标 |
| entity | Entity | get | 触发者。 |
| id | ResourceLocation | get | 过滤器标识。 |
| match | bool | set/is | 是否匹配，不匹配则过滤 |

## entityEffect
| 变量 | 类型 | 权限 | 描述 |
| --- | --- | --- | --- |
| target | Entity | get | 目标实体，可空。 |
| entity | Entity | get | 触发者。 |
| id | ResourceLocation | get | 作用组件标识。 |
| blockPos | BlockPos | get | 目标方块，可空。 |

# 方法
## 防御塔
| 方法 | 参数 | 返回值 | 描述 |
| --- | --- | --- | --- |
| setTowerModel | ResourceLocation | void | 设置防御塔模型。 |
| setTowerTexture | ResourceLocation | void | 设置防御塔的贴图。 |
| setTowerAnimation | ResourceLocation | void | 设置防御塔的动画路径。 |
| setCurrentAnimation | String | void | 设置防御塔当前播放的动画。 |
| updateTowerComponent | CompoundTag | void | 通过NBT更新防御塔的设置。 |
| setTarget | LivingEntity | void | 设置防御塔的攻击目标。 |
| setIgnoreWorkAnimation | bool | void | 设置防御塔是否屏蔽工作动画。【1.2.2+】 |

### 植物英雄
| 方法 | 参数 | 返回值 | 描述 |
| --- | --- | --- | --- |
| setMoveTo | BlockPos | void | 设置植物英雄主动移动到目标点。 |

## 子弹实体
| 方法 | 参数 | 返回值 | 描述 |
| --- | --- | --- | --- |
| setTowerModel | ResourceLocation | void | 设置防御塔模型。 |
| setTowerTexture | ResourceLocation | void | 设置防御塔的贴图。 |
| setTowerAnimation | ResourceLocation | void | 设置防御塔的动画路径。 |
| setCurrentAnimation | String | void | 设置防御塔当前播放的动画。 |
| updateTowerComponent | CompoundTag | void | 通过NBT更新防御塔的设置。 |

