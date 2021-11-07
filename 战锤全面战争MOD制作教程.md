## 招募数据

#### main_units_tables 

* unit：兵种名
* additional_building_requirement 招募所需建筑及等级
* caste：兵种种类（hero）、
* creat_time：招募所需回合数
* nun_men：单位总人数
* campaign_cap：战役最多招募量，写多少就只能招募多少
* recruitment_cost：战役招募价格
* upkeep_cost：战役单位维护费用
* can_siege：选择true则该单位有破城者属性。
* unique_index：关键字，需要避免重复。
* mount：坐骑，对于一般的部队此处不需要赋值，对领主和英雄可能需要。

#### unit

* wh2_main_skv_veh_doomwheel 毁灭巨轮

## 战斗实体

#### battle_entities_table

该数据库记录单位模组的物理参数，如速度、射击角度、类型

* key：模组名，在其他数据库中以key属性调用。
* type：类型，常见的类型包括man（人类）、horse（骑兵）、giant（巨人）、artillery（炮兵）、chariot（战车），值得注意的是虽然战车模型的类型理论上应该是chariot，但实际使用的一般是giant。
* walk_speed：步行速度。
* walk_speed：步行速度。
* run_speed：跑步速度，也就是单位面板上显示的速度，实际显示数值是该参数乘以10。
* charge_speed：冲锋速度，一般比奔跑速度快不少，因此如果双方速度差距不大，一方打出冲锋后另一方即使试图拉走可能也拉不开。
* fire_arc_close：射击角度，单位为度，一般为60，对全向射击单位该参数为360。

#### key

* wh2_main_skv_vehicle_doomwheel 毁灭巨轮
* 没有帝国的瑞克禁卫骑兵

## 兵种属性

#### land_units_tables 

该数据库记录每个单位的主要战斗数据。

* morale：领导力
* charge_bonus：冲锋加成（游戏里面，骑兵最高90，最好不好超过这个值，不然影响游戏体验）
* melee_attack：近战攻击（一般50就足够了）
* melee_defence：近战防御（进展躲闪概率，一般50就足够了）
* shield：盾牌
  * （不会影响模型，仅仅影响对远程防御力数值以及被命中几率，可以在unit_shield_types_tables里面修改，在unit_shield_types_tables里面shield_defence_value是盾牌对防御的加成，shield_armour_value是盾牌对护甲的加成，第三项unknown3是对远程小型投射物的防御几率）
  * wh_missile_block_60_wood：60%木盾
* mount：坐骑类型。
* armour护甲，是兵种的护甲种类，只会影响数值，并不会影响到兵种模型，所有护甲可以在db/unit_armour_types_tables里面找到
  * wh2_main_plate_120：120防御的板甲，瑞克禁卫用的就是这个，如果想加强人类兵种防御，最好穿这件。（120、125）
  * wh2_main_heavy_metal_160：160重型金属护甲，一般坦克会用。

* primary_melee_weapon 主要近战武器（不会影响模型，仅仅影响攻击数值，所有近战武器都在melee_weapons_tables里面）
  * wh_main_brt_lance：巴托尼亚长矛

* accuracy：精度，这个值应该是越高越好。
* primary_missile_weapon 主要远程武器，武器在projectiles_tables 表里面。
* attribute_group：单位特性（如不溃、抵冲、心免等）。
  * 取在unit_attributes_to_groups_junctions_tables中定义好的属性，如下
  * wh_fear_terror_unbreakable：引发恐惧、惊骇敌军、永不战败
    * causes_fear：引发恐惧
    * causes_terror：惊骇敌军
    * unbreakable：永不战败
    * guerrilla_deploy：先锋部署
* can_skirmish：只有远程部队为true，好像是允许近战攻击？
* damage_mod_missiels  远程抗性
* damage_mod_all  特殊保护
* ground_stat_effect_group 是否攻城者  填写large的话会有攻城特性

#### key

* wh_main_emp_veh_steam_tank_driver：帝国坦克
* wh_main_emp_inf_handgunners：帝国瑞克禁卫骑兵
* wh2_main_skv_veh_doomwheel：毁灭巨轮
* wh_main_brt_cav_knights_of_the_realm：王国骑士

## 近战武器

#### melee_weapons_tables

* bonus_v_cavalry 对骑兵单位伤害加成
* bonus_v_large 对大型单位伤害加成
* bonus_v_infantry 对步兵单位伤害加成
* damage 普通伤害
* ap_damage穿甲伤害

#### key

* wh_main_emp_lance_reiksguard 瑞克禁卫长矛武器

## 远程武器 

#### projectiles_tables

* effective_range射程
* burst_size  每轮弹丸数量
* damage伤害
* ap_damage穿甲伤害
* base_reload_time（基础装填时间和之前的reload不是一种东西，坦克炮装填时间这里写的是11，游戏里则是9.9秒）
* minimun_range安全射程？（如果敌人进入这个射程，将不会开火，防止误炸自己
* max_elevation 最大仰角
* projectile_display (一般用wh_emp_auto_gun)这里物体丢出的显示可以修改变更我让他射箭改成都火球也可以自行参照那一行表格内的物体复制变更修改
* can_damage_buildings 是否可以摧毁房屋
* can_bounce是否会反弹（大概是指视觉效果）
* calibration_distance 校准距离
* calibration_area 校准区域（这两越低越好）
* expiry_range有效距离（这项一点要大于射程，矮人火龙炮有效距离很低，之前射程改成了350，然后发现炮弹飞了3分之2后就直接消失了，改了这项后可以避免这种情况）
* projectile_penetration炮弹穿透效果（步枪改高了一枪倒一排）	

#### key

* wh_emp_rifle_bullet   帝国火枪  
* wh_main_emp_rifle_repeater 帝国骑兵步枪
* wh2_dlc12_skv_ratling_gun_bullet 鼠人加特林机枪
* wh2_dlc14_skv_poison_wind_mortar_globe 毒风迫击炮