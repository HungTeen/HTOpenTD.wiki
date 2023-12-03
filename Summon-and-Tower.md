与塔防相关的数据包目前都放在**和mod文件夹平级**的tower_defence文件夹之下。
数据包文件结构目录如下：

- .minecraft（文件夹，你应该找得到它的位置）
   - mods（模组文件夹）
   - saves（地图存档文件夹）
   - tower_defence（本模组塔防数据包文件夹）
      - effects（作用组件文件夹）
      - item_settings（物品设置文件夹）
      - requirements（放置要求文件夹）
      - summon_items（召唤物品文件夹）
      - target_filters（目标过滤器文件夹）
      - target_finders（锁敌器文件夹）
      - tower_settings（防御塔设置文件夹）
      - bullet_settings（子弹设置文件夹）【1.2.0+】

---

# 召唤物品
本模组支持增加新的召唤物品，不过本质上只是改变了同一个物品（**opentd:summon_tower_item**）的nbt而已，新的召唤物需要在**tower_defence/summon_items**文件夹下增加。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| item_settings | string | 对于召唤物品的一些设置，比如堆叠、模型等等。 |
| tower_settings | string | 对于召唤的一些设置，比如生成的实体等等。 |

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
| requirement | 放置要求 | 放置要求，默认无限制。 |

# 放置要求
放置要求需要在**tower_defence/requirements**文件夹下增加。

| 类型 | 描述 |
| --- | --- |
| opentd:experience | 经验限制 |
| opentd:block | 方块限制 |
| opentd:no | 无限制 |
| opentd:entity | 实体限制 |
| opentd:around_entity | 周围实体限制 |
| opentd:inventory | 背包限制 |
| opentd:or | 或限制【1.1.0+】 |
| opentd:and | 与限制【1.1.0+】 |
| opentd:not | 非限制【1.1.0+】 |

## 经验限制
使用时要达到一定的经验值和经验等级，并消耗一定的经验值和经验等级。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| xp | int | 最低经验值要求，默认为0。 |
| level | int | 最低经验等级要求，默认为0。 |
| cost_xp | int | 消耗经验值，默认为0。 |
| cost_level | int | 消耗经验等级，默认为0。 |

## 阳光限制（联动，即将到来）
使用时需要有一定的阳光数，并消耗若干阳光。
## 背包限制
需要消耗玩家背包中的若干数量的物品才能使用。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| own_items | ItemStack list | 背包中需要有的物品。 |
| consume_items | ItemStack list | 放置需要消耗的物品。 |

## 方块限制
不能放在某些方块上，对方块进行筛选，~~比如很多植物要放在草方块上~~。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tip | string | 不能放置的提示，可空。 |
| state | blockstate | 匹配放置方块的blockstate，可空。 |
| tag | string | 匹配放置方块的tag，可空。 |
| blocks | string list | 检查放置方块是否属于枚举方块，可空。 |

## 实体限制
可以放在哪些实体上，~~比如放在矿车、睡莲、花盆上~~。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tip | string | 不能放置的提示，可空。 |
| filter | 目标过滤器 | 是否能放在对应实体上。 |

## 周围实体限制
限制周围实体数量。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| width | double | 搜索宽度。 |
| height | double | 搜索高度 |
| min_count | int | 最少数量要求，默认为0。 |
| max_count | int | 最大数量要求，默认为int最大值。 |
| tip | string | 不能放置的提示，可空。 |
| filter | 目标过滤器 | 搜索的是什么实体。 |

## 与限制【1.1.0+】
成功放置会对所有限制要求进行消耗。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| requirements | 放置要求 list | 一系列需要同时满足的放置要求。 |
| tip | string | 不能放置的提示，可空。 |

## 或限制【1.1.0+】
成功放置不会对任何限制要求进行消耗。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| requirements | 放置要求 list | 一系列需要满足其中之一的放置要求。 |
| tip | string | 不能放置的提示，可空。 |

## 非限制【1.1.0+】
成功放置不会对任何限制要求进行消耗。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| requirement | 放置要求 | 放置要求不满足时才能放置。 |
| tip | string | 不能放置的提示，可空。 |

# 防御塔设置
防御塔他设置需要在**tower_defence/tower_settings**文件夹下增加。
防御塔的动画默认为idle，休息时为rest。

| 类型 | 描述 |
| --- | --- |
| opentd:pvz_plant | 植物大战僵尸中的植物 |
| opentd:plant_hero | 可以移动的植物英雄【1.1.0+】 |
| 即将到来 |  |

## 一般设置【1.2.0+】
设置了custom_death为true的话，模型需要包含dead动画。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| can_ride_in_water | bool | 在水下能不能保持骑乘，默认为false。 |
| custom_death | bool | 是否采用原版的死亡动画，默认true。 |
| death_duration | int | 不采用原版时的死亡动画持续时间，默认为0。 |
| persistent | bool | 实体是否能防止自然消失，默认为false。【1.2.2+】 |

## 植物
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| plant_setting | 植物设置 | 植物实体的相关设置。 |
| target_settings | 锁敌设置 list | 锁敌行为的相关设置，默认无。 |
| movement_setting | 移动设置 | 移动相关设置，可空。【1.1.0-】 |
| shoot_goal | 射击行为 | 射击/投掷行为的相关设置，可空。 |
| gen_goal | 生产行为 | 生产/生成行为的相关设置，可空。 |
| attack_goal | 近战行为 | 近战行为的相关设置，可空。 |
| laser_goal | 激光行为 | 激光行为相关设置，可空。【1.1.0+】 |
| instant_setting | 灰烬组件 | 灰烬植物的相关设置，可空。 |
| constant_settings | 持续作用组件 list | 持续作用的相关设置，默认无。 |
| hurt_effect | 作用组件 | 受到伤害的相关设置，可空。 |
| die_effect | 作用组件 | 死亡时的相关设置，可空。 |
| follow_goal | 跟随行为 | 跟随行为相关设置，可空。【1.2.0+】 |

### 植物设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tower_setting | 一般设置 | 防御塔通用的设置，有默认值。 |
| extra_nbt | nbt | 给植物实体附加额外的nbt，默认无。 |
| grow_setting | 生长设置 | 植物生长设置，默认不成长。 |
| id | string | 植物的id标识。 |
| max_exist_tick | int | 植物存在时间，为0表示一直存在，默认为0。 |
| change_direction | bool | 植物是否可以改变朝向，默认true。 |
| pushable | bool | 植物是否会被推动，默认false。 |
| can_float | bool | 植物可以在水面漂浮，默认为false。【1.1.0+】 |
| same_team_with_owner | bool | 是否和召唤者同步队伍，默认为true。【1.2.0+】 |
| render_setting | 渲染设置 | 植物渲染相关设置。 |

#### 生长设置
植物初始成长值为0，每过一段时间会进行成长，直到最大成长值。
植物的最大成长值取**scales数组长度和durations数组长度+1的最小值**。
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
| grow_effects | {作用组件，int} list | {"effect": xxx, "age": xxx} 作用组件以及作用于哪个阶段 |

## 植物英雄
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| hero_setting | 植物英雄设置 | 植物英雄实体的相关设置。 |
| target_settings | 锁敌设置 list | 锁敌行为的相关设置，默认无。 |
| movement_setting | 移动设置 | 移动相关设置，可空。 |
| shoot_goal | 射击行为 | 射击/投掷行为的相关设置，可空。 |
| gen_goal | 生产行为 | 生产/生成行为的相关设置，可空。 |
| attack_goal | 近战行为 | 近战行为的相关设置，可空。 |
| laser_goal | 激光行为 | 激光行为相关设置，可空。【1.1.0+】 |
| instant_setting | 灰烬组件 | 灰烬植物的相关设置，可空。 |
| constant_settings | 持续作用组件 list | 持续作用的相关设置，默认无。 |
| hurt_effect | 作用组件 | 受到伤害的相关设置，可空。 |
| die_effect | 作用组件 | 死亡时的相关设置，可空。 |
| boss_bar_setting | Boss条设置 | Boss条相关设置，可空。【1.2.0+】 |
| follow_goal | 跟随行为 | 跟随行为相关设置，可空。【1.2.0+】 |

### 植物英雄设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tower_setting | 一般设置 | 防御塔通用的设置，有默认值。 |
| extra_nbt | nbt | 给植物实体附加额外的nbt，默认无。 |
| id | string | 植物的id标识。 |
| same_team_with_owner | bool | 是否和召唤者同步队伍，默认为true。【1.2.0+】 |
| render_setting | 渲染设置 | 植物渲染相关设置。 |

## 公共设置
### 渲染设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| width | float | 植物实体碰撞体的宽度。 |
| height | float | 植物实体碰撞体的高度。 |
| scale | float | 植物模型的初始缩放比例，默认为1。 |
| model | string | 植物模型的路径，如opentd:geo/xxxxx.geo.json |
| texture | string | 植物材质的路径，如opentd:textures/entity/xxxxx.png |
| animation | string | 植物动画的路径，如opentd:animations/xxxxx.animation.json |
| translucent | bool | 实体渲染是否可以支持半透明贴图，默认为false。【1.2.2+】 |

### 锁敌设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| priority | int | 此锁敌AI的优先级，值越低优先级越高。 |
| chance | float | 每tick的搜索频率，范围[0, 1]。 |
| closest | bool | 选取最近的实体或随机选择，默认true。 |
| refresh_cd | int | 找到目标后，多久更新一次，默认1000。 |
| target_finder | 锁敌器 | 锁敌方式。 |

#### 锁敌器
锁敌器需要在**tower_defence/target_finders**文件夹下增加，锁敌器有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:range | 范围锁敌 |
| opentd:line | 直线锁敌 |

##### 范围锁敌
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| check_sight | bool | 是否需要视野，默认为true。 |
| width | float | 锁敌宽度。 |
| height | float | 锁敌高度。 |
| target_filter | 目标过滤器 | 目标过滤，筛选符合条件的目标。 |

##### 直线锁敌
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| horizontal_degree | float | 水平面逆时针偏移角度，默认为0。 |
| vertical_degree | float | 垂直面向上偏移角度，默认为0。 |
| length | float | 直线搜索长度。 |
| target_filter | 目标过滤器 | 目标过滤，筛选符合条件的目标。 |

### 移动设置【1.1.0+】
拥有此行为的植物，其动画需包含move。
有移动设置的植物，一定是可以转向的。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| navigator_setting | 导航设置 | 防御塔路径导航设置。 |
| move_controller | 移动控制器 | 防御塔的移动控制器，默认为空（采用原版）。 |
| can_random_move | bool | 可以随意移动，默认为true。 |
| avoid_water | bool | 随意移动会避开水，默认为true。 |
| keep_distance | bool | 移动方式采取保持距离的方式，默认为false。 |
| speed_modifier | double | 速度的倍率，默认为1。 |
| backward_percent | double | 距离小于锁敌范围的多少比例时会后退，默认为0.3，范围[0, 1]。 |
| upward_percent | double | 距离大于锁敌范围的多少比例时会前进，默认为0.7，范围[0, 1]。 |

#### 导航设置
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| navigator | 导航类型 | 防御塔的导航类型。 |
| node_weight_list | 路径权重对 list | 指定路径结点类型的权重。 |
| can_open_doors | bool | 能否开门，默认为false。【暂时没有用处？】 |
| can_pass_doors | bool | 能否通过门，默认为false。 |
| can_float | bool | 能否在水中漂浮，默认为true。 |

##### 导航类型
| 类型 | 描述 |
| --- | --- |
| opentd:ground | 地面 |
| opentd:water | 水下 |
| opentd:fly | 飞行 |
| opentd:amphibious | 水路两栖 |

##### 路径权重对
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| type | 导航类型 | 见下，采用大写。 |
| weight | int | 权重。 |

![image.png](https://cdn.nlark.com/yuque/0/2023/png/27390777/1684243796921-298c87d1-17b3-44f8-9d1e-54cce6b7366d.png#averageHue=%23202934&clientId=u7deab964-fb58-4&from=paste&height=599&id=u51cd4e1f&originHeight=749&originWidth=860&originalType=binary&ratio=1.25&rotation=0&showTitle=false&size=741452&status=done&style=none&taskId=u1fee16cb-869f-48fa-b309-594ffb7b08f&title=&width=688)
#### 移动控制器
移动控制器需要在**tower_defence/move_controllers**文件夹下增加，移动控制器有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:swimming | 游泳 |
| opentd:flying | 飞行 |

##### 游泳
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| max_turn_x | int | x轴转向角度，默认为85。 |
| max_turn_y | int | y轴转向角度，默认为10。 |
| in_water_speed_modifier | float | 水中速度倍率，默认为0.02。 |
| outside_water_speed_modifier | float | 水外速度倍率，默认为0.1。 |
| apply_gravity | bool | 是否有重力，默认为true。 |

##### 飞行
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| max_turn | int | 转向角度，默认为20。 |
| hover_in_place | bool | 是否在空中盘旋，默认为false。 |

### 射击行为
拥有此行为的植物，其动画需包含shoot。
shoot_count决定了射击设置中的shoot_tick的范围，**后者不能大于等于前者**。
比如shoot_count = 4，那么可以选择的shoot_tick就是0, 1, 2, 3。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| duration | int | 每次射击需要等待的时间，默认为0tick。 |
| cool_down | int | 射击动画持续的时间，默认30tick。 |
| start_tick | int | 开始射击的tick点，默认为20tick。 |
| shoot_count | int | 开始射击的有效tick，默认为1。 |
| need_rest | bool | 等待时是否播放休息动画，默认为false。 |
| shoot_sound | optional string | 射击的音效，可选。 |
| shoot_settings | 射击设置 list | 更详细的射击设置。 |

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
| bullet_setting | 子弹设置 | 此次射击的子弹的设置。 |

#### 子弹设置
子弹设置需要在**tower_defence/bullet_settings**文件夹下增加。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| target_filter | 目标过滤器 | 选择可碰撞的目标。 |
| effect | 效果 list | 碰撞到实体或方块后的效果。 |
| bullet_speed | float | 子弹的速度，默认为0.15。 |
| max_hit_count | int | 子弹的撞击实体次数，默认为1。 |
| max_exist_tick | int | 子弹的生存时间，多少tick后会消失，默认为50。 |
| gravity | float | 子弹的重力大小，默认为0.03。 |
| slow_down | float | 空气阻力，每tick速度都会乘以此值，范围在[0, 1]，默认为0.99。 |
| water_slow_down | float | 水中阻力，每tick速度都会乘以此值，范围在[0, 1]，默认为0.8。【1.2.0+】 |
| ignore_block | bool | 是否忽略对方块的碰撞，默认为false。 |
| lock_to_target | bool | 是否对目标进行追踪，默认为false。 |
| same_team_with_owner | bool | 是否和召唤者同步队伍，默认为true。【1.2.0+】 |
| render_setting | 渲染设置 | 子弹实体的渲染设置。 |
| hit_particle | 粒子组件 | 子弹命中时的粒子效果，可空，默认为空。 |
| trail_particle | 粒子组件 | 子弹拖尾粒子效果，可空，默认为空。 |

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
| effect | 作用组件 | 近战对目标造成的作用，默认为空。 |

### 激光行为【1.1.0+】
拥有此行为的植物，动画中要包含shoot【暂时和射击行为公用】。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| cool_down | int | 每次激光需要等待的时间，默认为100tick。 |
| duration | int | 激光持续的时间，默认80tick。 |
| effect_interval | int | 激光开始后作用间隔，默认为1tick。 |
| laser_filter | 目标过滤器 | 激光能否攻击命中的目标。 |
| need_rest | bool | 等待时是否播放休息动画，默认为false。 |
| laser_width | float | 激光的攻击判定宽度，默认为0.5格。 |
| track_distance | double | 目标进入一定的距离才会触发此行为，默认为10格。 |
| laser_distance | double | 激光的长度，默认为15格。 |
| continue_effect | 作用组件 | 激光持续对目标造成的作用，默认为空。 |
| final_effect | 作用组件 | 激光结束对目标造成的作用，默认为空。 |
| laser_texture | ResourceLocation | 激光贴图，默认为守卫者激光贴图。 |

### 跟随行为【1.2.0+】
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| teleport_distance | double | 多远后会自动传送到主人身边，默认不传送。 |
| start_distance | float | 多远距离开始跟随，默认为10。 |
| stop_distance | float | 多近距离停止跟随，默认为2。 |
| speed_modifier | float | 跟随时速度倍率，默认为1。 |
| can_fly | bool | 能否传送到树叶上，默认为false。 |

### 距离灰烬组件
灰烬组件需要配合植物的生长设置来使用，植物生长到某个阶段时会自爆（触发相应作用组件）。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| close_range | double | 敌人需要靠近多少距离才会自爆，默认为3。 |
| instant_tick | int | 自爆的倒计时，会触发instant动画，默认30。 |
| target_filter | 目标过滤器 | 对目标进行过滤，满足时才会自爆。 |
| instant_sound | string | 自爆时的音效，可空。 |
| effect | 作用组件 | 决定对合格的目标进行哪些作用，默认为空。 |

### 持续作用设置
持续作用组件会定时持续对周围造成影响。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| cd | int | 每次作用的间隔，最少为1。 |
| target_finder | 锁敌器 | 对哪些目标造成作用。 |
| effect | 作用组件 | 决定对合格的目标进行的作用。 |

### 粒子组件
is_random如果为true，偏移若为x，那么最终偏移会在[-x, x]之间，速度同理。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| particle_type | string | 粒子效果的ID。 |
| amount | int | 生成粒子效果的数量，默认为1。 |
| is_random | bool | 位置和速度是否随机，默认为true。 |
| offset | vec3 | 位置偏移，默认不偏移。 |
| speed | vec3 | 粒子的速度，默认速度为0。 |

### Boss条设置【1.2.0+】
会给实体增加一个Boss血条。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| title | string | Boss条的名字，默认为空，空则显示实体的名字。 |
| color | string | Boss条的颜色（见下图的小写单词）。 |
| darken_screen | bool | 是否会让视野变暗，默认为false。 |
| play_boss_music | bool | 是否播放Boss音乐，默认为false。【貌似没用】 |
| create_world_fog | bool | 是否会让视野产生雾，默认为false。 |

![image.png](https://cdn.nlark.com/yuque/0/2023/png/27390777/1687577674634-2652afa1-2af6-4fd5-89c8-1293a17c663e.png#averageHue=%23222a36&clientId=u6779ff51-5135-4&from=paste&height=192&id=u663758b4&originHeight=240&originWidth=615&originalType=binary&ratio=1.25&rotation=0&showTitle=false&size=210840&status=done&style=none&taskId=ufdfe567a-7e2b-4a38-8205-87ee10311c2&title=&width=492)
# 目标过滤器
目标过滤器需要在**tower_defence/target_filters**文件夹下增加，过滤器有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:tag | 标签过滤 |
| opentd:or | 或过滤 |
| opentd:types | 枚举过滤 |
| opentd:and | 与过滤 |
| opentd:not | 非过滤 |
| opentd:true | 真过滤（不过滤） |
| opentd:entity_predicate | 实体预测过滤 |
| opentd:class | 类过滤 |
| opentd:nbt | NBT过滤 |
| opentd:event | 事件过滤 |
| opentd:self | 自身过滤【1.2.0+】 |
| opentd:team | 队伍过滤【1.2.0+】 |

## 标签过滤【1.2.0更新】
过滤掉不属于此tag的目标实体类型。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| tag | string | 实体类型tag，1.2.0后默认为空。 |
| entity_tag | string | 实体tag，默认为空。【1.2.0+】 |

## 或过滤
过滤掉一个过滤器的条件都不满足的目标实体类型

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filters | 过滤器 list | 过滤器数组。 |

## 枚举过滤
过滤掉不在此实体类型数组中的目标实体类型。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| types | string list | 实体类型数组。 |

## 与过滤
保留满足所有过滤器条件的目标实体类型

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filters | 过滤器 list | 过滤器数组。 |

## 非过滤
过滤结果取反。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filter | 过滤器 | 一个过滤器。 |

## 实体预测过滤【bug，不建议使用】
复用原版进度中对实体预测的格式，实体预测组件格式见[wiki](https://minecraft.fandom.com/wiki/Advancement/Conditions/entity)或[中文wiki](https://minecraft.fandom.com/zh/wiki/%E8%BF%9B%E5%BA%A6/%E6%9D%A1%E4%BB%B6/%E5%AE%9E%E4%BD%93)。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| owner_predicate | 实体预测组件 | 对自身的预测组件，默认不过滤。 |
| target_predicate | 实体预测组件 | 对目标的预测组件，默认不过滤。 |

## 类过滤
根据代码继承关系来过滤。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| class | string | 一个类的标识，继承此类的实体不被过滤。 |

标识如下：

| 类型 | 描述 |
| --- | --- |
| opentd:living | 生物 |
| opentd:player | 玩家 |
| opentd:villager | 村民 |
| opentd:enemy | 怪物 |
| opentd:raider | 袭击者 |
| opentd:animal | 动物（不包括水生） |
| opentd:water_animal | 水生动物 |

## NBT过滤
实体预测组件的替补选项。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| self_nbt | nbt | 对自身的NBT比较，默认不过滤。 |
| target_nbt | nbt | 对目标的NBT比较，默认不过滤。 |

## 事件过滤（kubejs联动）
此过滤会触发targetFilter事件，详见kubejs章节。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| id | string | 事件标识 |

## 自身过滤【1.2.0+】
此过滤会保留自身不被过滤。
## 队伍过滤【1.2.0+】
与原版队伍相关的过滤。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| team_name | string | 指定队伍的名字，若为空则采用自身队伍和目标队伍进行比较。 |
| same | bool | 队伍相同时过滤还是不同是过滤。 |
| self_empty | bool | 自身没有队伍时的结果，默认为false。 |
| target_empty | bool | 目标没有队伍时的结果，默认为false。 |

# 作用组件
效果组件一般用于子弹撞击、受到伤害、死亡时对目标进行的作用。
效果组件需要在**tower_defence/effects**文件夹下增加，效果组件有以下几种：

| 类型 | 描述 |
| --- | --- |
| opentd:damage | 伤害 |
| opentd:vanilla_hurt | 原版伤害【1.1.0+】 |
| opentd:splash | 溅射作用 |
| opentd:potion | 药水效果 |
| opentd:explosion | 原版爆炸 |
| opentd:attract | 嘲讽 |
| opentd:random | 随机作用 |
| opentd:summon | 召唤 |
| opentd:nbt | NBT作用 |
| opentd:function | 函数作用 |
| opentd:kb | 击退 |
| opentd:list | 列表 |
| opentd:filter | 过滤 |
| opentd:effect | 音效粒子 |
| opentd:event | 事件作用 |

## 伤害
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| ignore_immune_tick | bool | 取消无敌帧，默认为false。 |
| amount | float | 对目标造成的伤害，默认为0。 |
| kb_strength | float | 击退强度，默认为0（无击退）。 |

## 原版伤害【1.1.0+】
只对生物有效（子弹无效），根据attack_damage来造成伤害，受力量效果影响。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| ignore_immune_tick | bool | 取消无敌帧，默认为false。 |

## 溅射作用
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| radius | double | 水平面上圆的半径或正方形的半边长，默认为1。 |
| height | double | 垂直面上溅射高度，默认为1。 |
| is_circle | bool | 水平面上范围是圆，否则是正方形，默认为true。 |
| filter | 目标过滤器 | 筛选有效的实体。 |
| effect | 作用组件 | 对范围内的实体造成作用，默认为空。 |

## 药水效果
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| mob_effect | string | 药水效果注册名。 |
| duration | int | 效果持续时间。 |
| level | int | 药水效果的等级，默认为0。 |
| display | bool | 是否有可视化粒子，默认为true。 |
| self | bool | 是对目标实体使用，还是对自己用，默认为false。 |

## 原版爆炸
在目标实体位置产生一个爆炸。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| can_break | bool | 决定爆炸是否可以破坏方块，默认为true。 |
| destroy_mode | bool | 破坏方块的模式，true为destroy，false为break，默认为true。 |
| power | float | 爆炸的破坏力。 |

## 嘲讽
在条件适合时使目标的目标转移到自己身上。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| target_filter | 目标过滤器 | 决定目标能否被嘲讽，默认一定可转移。 |
| attract_filter | 目标过滤器 | 决定目标的目标能否被转移，可选，默认一定可转移。 |

## 召唤
在目标实体位置召唤若干实体。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| count | int | 召唤实体的数量，默认为1。 |
| radius | int | 召唤半径，默认为1。 |
| max_height_offset | int | 生成高度偏移，默认为空。为空时默认生成在地表。【1.2.2+】 |
| tries | int | 生成尝试次数，默认为16。【1.2.2+】 |
| self | bool | 以自己为半径，还是以目标，默认为true。 |
| enable_default_spawn | bool | 是否运行默认生成附近，默认为true。 |
| entity_type | string | 实体类型。 |
| nbt | nbt | 追加NBT，默认为空。 |

## 随机作用
若干个带权重的作用，随机进行若干次抽取，抽到的作用产生效果。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| total_weight | int | 总随机权重，默认为0（0代表不会有空的结果）。 |
| effect_times | int | 随机抽取的次数，默认为1。 |
| different | bool | 是否要求抽到不同的作用，默认为true。 |
| effects | {作用组件，int} list | {"effect" : xxx, "weight": xxx} 作用组件以及它的权重。 |

## NBT作用
更改实体NBT，可以实现燃烧等效果。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| self | bool | 对自己还是目标进行更改，默认为false。 |
| nbt | nbt | 更改NBT。 |

## 函数作用
原版函数的作用。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| self | bool | 对自己还是目标进行更改，默认为false。 |
| function | string | 函数路径。 |

## 击退
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| self | bool | 对自己还是目标进行更改，默认为false。 |
| horizontal_only | bool | 是否是水平面的击退，不考虑y轴，默认为false。 |
| kb_strength | float | 击退力度，默认为0.4。 |
| affect_percent | float | 改变比例（保持原速度的程度），默认为0.5，范围[0, 1]。 |
| extra_speed | vec3 | 额外附加的速度，默认为不附加。 |

## 列表
扩展作用组件的数目。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| effects | 作用组件 list | 同时作用多个。 |

## 过滤
只对目标实体进行过滤。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| filter | bool | 对自己还是目标进行更改，默认为false。 |
| effect | 作用组件 list | 过滤后生效。 |

## 音效粒子
~~花里胡哨。~~

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| self | bool | 对自己还是目标的效果，默认为true。 |
| particle_settings | 粒子组件 list | 播放的粒子效果。 |
| sound | string | 播放的音效，可空。 |

## 事件作用（kubejs联动）
此组件会触发entityEffect事件，详见kubejs章节。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| id | string | 事件标识 |

# 其他组件
