# pvz1-change-some-values
游戏版本：Plants_Vs_Zombies_V1.0.0.1051_EN
冰西瓜标志性特征码：
50 00 00 00 06 00 00 00 00 00 00 00 28
偏移地址：29F204 (内存 69F204) 文件中位置：29F204
30 02 00 00 06 00 00 00...

西瓜子弹在内存里的这串长长的数据长这样：
50 00 00 00 04 00 00 00 00 00 00 00 14 00 00 00
内存中位置：69F1EC  物理偏移地址：29F1EC   文件中位置：29F1EC
30 02 00 00 04 00 00 00...


更改阳光，把以下位置的原代码改成如下情况，一共两处修改309EF 309FB
PlantsVsZombies_1068x600.exe+309E8 - 75 47                 - jne PlantsVsZombies_1068x600.exe+30A31
PlantsVsZombies_1068x600.exe+309EA - 83 F8 04              - cmp eax,04 { 4 }
PlantsVsZombies_1068x600.exe+309ED - 75 07                 - jne PlantsVsZombies_1068x600.exe+309F6
PlantsVsZombies_1068x600.exe+309EF - B9 4B000000           - mov ecx,0000004B { 75 }
PlantsVsZombies_1068x600.exe+309F4 - EB 18                 - jmp PlantsVsZombies_1068x600.exe+30A0E
PlantsVsZombies_1068x600.exe+309F6 - 83 F8 05              - cmp eax,05 { 5 }
PlantsVsZombies_1068x600.exe+309F9 - 75 05                 - jne PlantsVsZombies_1068x600.exe+30A00
PlantsVsZombies_1068x600.exe+309FB - 8D 48 2D              - lea ecx,[eax+2D]

其它植物攻击力（网上复制的）
69F1C8//普通豌豆攻击力
69F1D4//冰豌豆攻击力
69F1E0//卷心菜攻击力
69F1EC//普通西瓜攻击力
69F1F8//孢子攻击力
69F204//冰西瓜攻击力
69F210//火豌豆攻击力
69F21C//星星攻击力
69F228//尖刺攻击力
69F234//篮球攻击力
69F240//玉米粒攻击力
69F258//黄油攻击力
69F264//豌豆(豌豆僵尸)攻击力
前面减去4即为EXE文件中的位置
