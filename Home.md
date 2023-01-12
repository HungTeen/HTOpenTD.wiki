与塔防相关的数据包目前都放在**和mod文件夹平级**的tower_defence文件夹之下。
<a name="stcjY"></a>
# 召唤物品
本模组支持增加新的召唤物品，不过本质上只是改变了同一个物品（**opentd:summon_tower_item**）的nbt而已，新的召唤物需要在**tower_defence/summon_items**文件夹下增加。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| item_settings | string | 对于召唤物品的一些设置，比如堆叠、模型等等。 |
| tower_settings | string | 对于召唤的一些设置，比如生成的实体等等。 |

<a name="KThFe"></a>
# 物品设置
物品设置需要在**tower_defence/item_settings**文件夹下增加。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| name | string | 决定了该物品的名字，可选，名字默认为“召唤物”。 |
| model | string | 决定了物品的渲染模型。 |
| max_stack_size | int | 决定该物品的最大堆叠，默认为1。 |
| max_damage | int | 决定该物品的耐久，默认为0，而0代表无法破坏。 |
| cool_down | int | 使用冷却，默认为5，单位是tick。 |
| texts | list | 物品的描述，默认无。 |
| requirements | list | 放置要求，默认无。 |

<a name="ZxiOw"></a>
# 放置要求
放置要求需要在**tower_defence/requirements**文件夹下增加。

| 类型 | 描述 |
| --- | --- |
| opentd:experience | 经验限制 |
| opentd:block | 方块限制 |

<a name="slv5Q"></a>
## 经验限制
使用时要达到一定的经验值和经验等级，并消耗一定的经验值和经验等级。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| xp | int | 最低经验值要求，默认为0。 |
| level | int | 最低经验等级要求，默认为0。 |
| cost_xp | int | 消耗经验值，默认为0。 |
| cost_level | int | 消耗经验等级，默认为0。 |

<a name="ph4Zu"></a>
## 阳光限制（联动，即将到来）
使用时需要有一定的阳光数，并消耗若干阳光。
<a name="h5uVl"></a>
## 物品限制（即将到来）
需要消耗玩家背包中的若干数量的物品才能使用。
<a name="ljV5W"></a>
## 方块限制
不能放在某些方块上，对方块进行筛选，~~比如很多植物要放在草方块上~~。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| state | blockstate | 匹配放置方块的blockstate，可空。 |
| tag | string | 匹配放置方块的tag，可空。 |
| blocks | string list | 检查放置方块是否属于枚举方块，可空。 |

<a name="UEAQJ"></a>
## 实体限制（即将到来）
可以放在哪些实体上，~~比如放在矿车、睡莲、花盆上~~。
<a name="URy5w"></a>
# 防御塔设置
防御塔他设置需要在**tower_defence/tower_settings**文件夹下增加。

| 类型 | 描述 |
| --- | --- |
| opentd:pvz_plant | 植物大战僵尸中的植物 |
| 即将到来 |  |

<a name="ytYdp"></a>
## 植物
植物的动画默认为idle，休息时为rest。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| plant_setting | 植物设置 | 植物实体的相关设置。 |
| target_settings | 锁敌设置 list | 锁敌行为的相关设置，默认无。 |
| shoot_goal | 射击行为 | 射击/投掷行为的相关设置，可空。 |
| gen_goal | 生产行为 | 生产/生成行为的相关设置，可空。 |
| attack_goal | 近战行为 | 近战行为的相关设置，可空。 |
| instant_setting | 灰烬组件 | 灰烬植物的相关设置，可空。 |
| hurt_settings | 目标作用 list | 受到伤害的相关设置，默认无。 |
| die_settings | 目标作用 list | 死亡时的相关设置，默认无。 |

<a name="odsL2"></a>
### 植物设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| extra_nbt | nbt | 给植物实体附加额外的nbt，默认无。 |
| grow_setting | 生长设置 | 植物生长设置，默认不成长。 |
| change_direction | bool | 植物是否可以改变朝向，默认true。 |
| pushable | bool | 植物是否会被推动，默认false。 |
| render_setting | 渲染设置 | 植物渲染相关设置。 |

<a name="q0YQJ"></a>
#### 生长设置
植物初始成长值为0，每过一段时间会进行成长，直到最大成长值。<br />植物的最大成长值取**scales数组长度和durations数组长度+1的最小值**。
```
public int getMaxAge() {
    return Math.min(this.scales.size(), this.growDurations.size() + 1);
}
```

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| scales | float list | 每个阶段植物的缩放比例，包括碰撞体。 |
| grow_durations | int list | 植物每个阶段成长需要多长时间。 |
| grow_sound | string | 每次生长的音效，可空。 |

<a name="nVzkd"></a>
### 渲染设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| width | float | 植物实体碰撞体的宽度。 |
| height | float | 植物实体碰撞体的高度。 |
| scale | float | 植物模型的初始缩放比例，默认为1。 |
| model | string | 植物模型的路径，如opentd:geo/xxxxx.geo.json |
| texture | string | 植物材质的路径，如opentd:textures/entity/xxxxx.png |
| animaton | string | 植物动画的路径，如opentd:animations/xxxxx.animation.json |

<a name="PgGoh"></a>
### 锁敌设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| priority | int | 此锁敌AI的优先级。 |
| chance | float | 每tick的搜索频率，范围[0, 1]。 |
| target_finder | 锁敌器 | 锁敌方式。 |

锁敌器需要在**tower_defence/target_finders**文件夹下增加，锁敌器有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:range | 范围锁敌 |
| opentd:line | 直线锁敌 |

<a name="woL8Q"></a>
#### 范围锁敌
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| check_sight | bool | 是否需要视野，默认为true。 |
| width | float | 锁敌宽度。 |
| height | float | 锁敌高度。 |
| target_filter | 目标过滤器 | 目标过滤，筛选符合条件的目标。 |

<a name="ytfuz"></a>
#### 直线锁敌
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| horizontal_degree | float | 水平面逆时针偏移角度，默认为0。 |
| vertical_degree | float | 垂直面向上偏移角度，默认为0。 |
| length | float | 直线搜索长度。 |
| target_filter | 目标过滤器 | 目标过滤，筛选符合条件的目标。 |

<a name="ZXnRX"></a>
### 射击行为
拥有此行为的植物，其动画需包含shoot。<br />shoot_count决定了射击设置中的shoot_tick的范围，**后者不能大于等于前者**。<br />比如shoot_count = 4，那么可以选择的shoot_tick就是0, 1, 2, 3。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| duration | int | 每次射击需要等待的时间，默认为0tick。 |
| cool_down | int | 射击动画持续的时间，默认30tick。 |
| start_tick | int | 开始射击的tick点，默认为20tick。 |
| shoot_count | int | 开始射击的有效tick，默认为1。 |
| need_rest | bool | 等待时是否播放休息动画，默认为false。 |
| shoot_sound | optional string | 射击的音效，可选。 |
| shoot_settings | 射击设置 list | 更详细的射击设置。 |

<a name="l32XK"></a>
#### 射击设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| plant_food_only | bool | 能量豆专用，默认为false。 |
| is_parabola | bool | 是否是抛物线，默认为false。 |
| shoot_tick | int | 在哪个tick实现此射击，默认在第0tick。 |
| origin_offset | vec3 | 子弹生成相对位置偏移，默认不偏移。 |
| vertical_angle_limit | double | 垂直角度限制，默认为0。 |
| horizontal_angle_limit | double | 水平角度限制，默认为0。 |
| pult_height | double | 投掷最大高度，默认为10。 |
| bullet_settings | 子弹设置 | 此次射击的子弹的设置。 |

<a name="peQHP"></a>
#### 子弹设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| target_filter | 目标过滤器 | 选择可碰撞的目标。 |
| effects | 效果 list | 碰撞到实体或方块后的效果。 |
| bullet_speed | float | 子弹的速度，默认为0.15。 |
| max_hit_count | int | 子弹的撞击实体次数，默认为1。 |
| max_exist_tick | int | 子弹的生存时间，多少tick后会消失，默认为50。 |
| gravity | float | 子弹的重力大小，默认为0.03。 |
| slow_down | float | 空气阻力，每tick速度都会乘以此值，范围在[0, 1]，默认为0.99。 |
| ignore_block | bool | 是否忽略对方块的碰撞，默认为false。 |
| lock_to_target | bool | 是否对目标进行追踪，默认为false。 |
| render_setting | 渲染设置 | 子弹实体的渲染设置。 |
| hit_particle | 粒子组件 | 子弹命中时的粒子效果，可空，默认为空。 |
| trail_particle | 粒子组件 | 子弹拖尾粒子效果，可空，默认为空。 |

<a name="Pgmos"></a>
### 生产行为
拥有此行为的植物，动画中要包含gen。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| cool_down | int | 生产动画持续的时间，默认20tick。 |
| start_tick | int | 开始射击的tick点，默认为10tick。 |
| total_weight | int | 所有生产项的权重总和，默认为0。 |
| empty_cd | int | 轮空时再次生产的CD，默认为100。 |
| need_rest | bool | 等待时是否播放休息动画，默认为false。 |
| gen_sound | string | 生产时的音效，可空。 |
| productions | 产物设置 list | 具体的生产列表。 |

<a name="R8G3X"></a>
#### 产物设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| plant_food_only | bool | 能量豆专用，默认为false。 |
| weight | int | 该产物的权重，越大越有可能选择此产物，默认为10。 |
| cool_down | int | 选择该产物的等待时间，默认为500。 |
| count | int | 一次生产会生成多少个产物，默认为1。 |
| entity_type | string | 产物的实体类型。 |
| nbt | nbt | 产物实体的nbt。 |
| offset | vec3 | 产物实体生成位置的偏移，默认不偏移。 |
| horizontal_speed | double | 水平方向产物的速度，默认为0.25。 |
| vertical_speed | double | 垂直方向产物的速度，默认为0.3。 |

<a name="NHB4b"></a>
### 近战行为
拥有此行为的植物，动画中要包含attack。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| duration | int | 每次近战需要等待的时间，默认为0tick。 |
| cool_down | int | 近战动画持续的时间，默认30tick。 |
| start_tick | int | 开始近战的tick点，默认为20tick。 |
| need_rest | bool | 等待时是否播放休息动画，默认为false。 |
| distance | double | 目标在距离之内才会触发近战行为，默认为3。 |
| attack_sound | string | 近战的音效，可选。 |
| effects | 作用组件 list | 近战对目标造成的作用，默认为空。 |

<a name="d2APS"></a>
### 灰烬组件
灰烬组件需要配合植物的生长设置来使用，植物生长到final_age阶段时会自爆，并对周围环境产生一定的作用。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| need_close | bool | 是否需要敌人靠近才会自爆，默认为false。 |
| close_range | double | 敌人需要靠近多少距离才会自爆，默认为3。 |
| final_age | int | 自爆的成长阶段，默认为2，最少为2。 |
| target_filter | 目标过滤器 | 对目标进行过滤，满足时才会自爆。 |
| instant_sound | string | 自爆时的音效，可空。 |
| effects | 作用组件 list | 决定对合格的目标进行哪些作用，默认为空。 |

<a name="oKyJw"></a>
### 持续作用组件
持续作用组件会定时持续对周围造成影响。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| cd | int | 每次作用的间隔，最少为1。 |
| target_finder | 锁敌设置 | 对哪些目标造成作用。 |
| effects | 目标作用组件 list | 决定对合格的目标进行哪些作用，默认为空。 |

<a name="zEbMH"></a>
### 目标作用
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filter | 目标过滤器 | 对目标进行筛选，决定是否进行作用。 |
| effects | 作用组件 list | 决定对合格的目标进行哪些作用，默认为空。 |

<a name="ez9B1"></a>
### 粒子组件

<a name="RcJX5"></a>
# 目标过滤器
目标过滤器需要在**tower_defence/target_filters**文件夹下增加，过滤器有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:tag | 标签过滤 |
| opentd:or | 或过滤 |
| opentd:types | 枚举过滤 |
| opentd:and | 与过滤 |

<a name="ijWXm"></a>
## 标签过滤
过滤掉不属于此tag的目标实体类型。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tag | string | 实体tag。 |

<a name="J1G20"></a>
## 或过滤
过滤掉一个过滤器的条件都不满足的目标实体类型

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filters | 过滤器 list | 过滤器数组。 |

<a name="GyoZO"></a>
## 枚举过滤
过滤掉不在此实体类型数组中的目标实体类型。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| types | string list | 实体类型数组。 |

<a name="K3Lqr"></a>
## 与过滤
保留满足所有过滤器条件的目标实体类型

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filters | 过滤器 list | 过滤器数组。 |

<a name="GmqeK"></a>
# 作用组件
效果组件一般用于子弹撞击、受到伤害、死亡时对目标进行的作用。<br />效果组件需要在**tower_defence/effects**文件夹下增加，效果组件有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:damage | 伤害 |
| opentd:splash | 溅射作用 |
| opentd:potion | 药水效果 |
| opentd:explosion | 原版爆炸 |
| opentd:attract | 嘲讽 |

<a name="thiJb"></a>
## 伤害
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| amount | float | 对目标造成的伤害，默认为0。 |

<a name="Nl1SX"></a>
## 溅射作用
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| radius | double | 水平面上圆的半径或正方形的半边长，默认为1。 |
| height | double | 垂直面上溅射高度，默认为1。 |
| is_circle | bool | 水平面上范围是圆，否则是正方形，默认为true。 |
| filter | 目标过滤器 | 筛选有效的实体。 |
| effects | 作用组件 list | 对范围内的实体造成作用，默认为空。 |

<a name="TdKkh"></a>
## 药水效果
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| mob_effect | string | 药水效果注册名。 |
| duration | int | 效果持续时间。 |
| level | int | 药水效果的等级，默认为0。 |
| display | bool | 是否有可视化粒子，默认为true。 |
| self | bool | 是对目标实体使用，还是对自己用，默认为false。 |

<a name="EpXmO"></a>
## 原版爆炸
在目标实体位置产生一个爆炸。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| can_break | bool | 决定爆炸是否可以破坏方块，默认为true。 |
| destroy_mode | bool | 破坏方块的模式，true为destroy，false为break，默认为true。 |
| power | float | 爆炸的破坏力。 |

<a name="FZEEa"></a>
## 嘲讽
在条件适合时使目标的目标转移到自己身上。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| attract_filter | 目标过滤器 | 决定目标的目标能否被转移，可选，默认一定可转移。 |

<a name="b6jWF"></a>
## 召唤（即将到来）
在目标实体位置召唤一个实体。
