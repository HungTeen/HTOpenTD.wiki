HTLib<font style="color:rgb(38, 38, 38);">-1.20.1-1.0.1</font>为了修复数据包晚于资源包加载，导致在数据包定义的物品模型未能被MC正确加载的问题，引入了额外模型。

## 数据格式
类似于原版的tag格式，直接将所需的模型列出即可。

```json
{
  "models": [
    "opentd:pea_shooter_card",
    "opentd:sun_flower_card"
  ]
}
```

## 路径
### 模组开发者
模组内部可以直接在资源包中添加。

```plain
.
├── assets
│   └── mod_id
│       └── extra_models
│           └── xxx.json
└── data
```



**整合包作者**  
整合包可以在全局路径中添加。

```json
.minecraft
├── mods
│ 
├── resourcepacks
│ 
├── saves
│ 
└── extra_models
    └── xxx.json
```

  


### 
