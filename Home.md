### 兵种规模修改
#### main_units_tables
* Additional_building_requirement 招募所需建筑及等级
* caste 兵种种类
* Creat time招募所需回合数
* Nun_men单位总人数
* Campaign cap战役最多招募量，写多少就只能招募多少
* Multiplayer cap多人及自定义最多招募量
* Multiplayer cost多人及自定义招募价格
* Recruitment cost战役招募价格
* Upkeep cost战役单位维护费用

#### land_units_tables 兵种基础属性修改文件
* morale领导力
* charge_bonus冲锋加成
* shield盾牌（不会影响模型，仅仅影响对远程防御力数值以及被命中几率，可以在unit_shield_types_tables里面修改，在unit_shield_types_tables里面shield_defence_value是盾牌对防御的加成，shield_armour_value是盾牌对护甲的加成，第三项unknown3是对远程小型投射物的防御几率）
* armour护甲，是兵种的护甲种类，只会影响数值，并不会影响到兵种模型，所有护甲可以在db/unit_armour_types_tables里面找到
* primary_melee_weapon 主要近战武器（不会影响模型，仅仅影响攻击数值，所有近战武器都在melee_weapons_tables里面）
* primary_missile_weapon 主要远程武器，武器在projectiles_tables 表里面。
* melee_attack 近战攻击
* melee_defence 近战防御
* can_skirmish 前哨站
* damage_mod_missiels  远程抗性
* damage_mod_all  特殊保护
* ground_stat_effect_group 是否攻城者  填写large的话会有攻城特性

#### melee_weapons_tables(近战武器修改文件)	
* Bonus v cavalry 
* Bonus v large 对大型单位伤害加成
* Bonus v infantry 对步兵单位伤害加成
* Damage 普通伤害
* Ap damage穿甲伤害

#### projectiles_tables(远程武器修改文件)
* Effective range射程
* Minimun range安全射程？（如果敌人进入这个射程，将不会开火，防止误炸自己
* Max elevation 最大仰角
* projectile_display (一般用wh_emp_auto_gun)这里物体丢出的显示可以修改变更我让他射箭改成都火球也可以自行参照那一行表格内的物体复制变更修改
* can_damage_buildings 是否可以摧毁房屋
* burst_size  每轮弹丸数量
* damage伤害
* ap damage穿甲伤害
* Can bounce是否会反弹（大概是指视觉效果）
* Base reload time（基础装填时间和之前的reload不是一种东西，坦克炮装填时间这里写的是11，游戏里则是9.9秒）
* Calibration distance 校准距离
* Calibration area 校准区域（这两越低越好）
* Expiry range有效距离（这项一点要大于射程，矮人火龙炮有效距离很低，之前射程改成了350，然后发现炮弹飞了3分之2后就直接消失了，改了这项后可以避免这种情况）
* Projectile penetration炮弹穿透效果（步枪改高了一枪倒一排）	
##### 修改精度
* marksman bonus调高 直接一百
* caliberation range调到射程一样
* area调低
* velocity弹速
* calibration distance和area越低越好
* marksmanship bonus改高精度也好

#### 一些重点单位
* wh_emp_rifle_bullet   火枪
* wh_main_emp_rifle_repeater 骑兵步枪
* ratling guns   鼠特林
* poisoned wind mortar  毒风迫击炮
