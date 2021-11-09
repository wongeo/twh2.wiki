战锤2是一个严格按照模组驱动的游戏，如果设置的数字模组不支持，则不会生效。

## 招募数据

main_units_tables 

>  战役数据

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

## 兵种属性

land_units_tables 

单位数据。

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
* Main Entity：读取battle_entities_table里面定义好的属性，如果骑乘状态，则本属性失效，使用坐骑的Entity指向的属性。

## 近战武器

melee_weapons_tables

* bonus_v_cavalry 对骑兵单位伤害加成
* bonus_v_large 对大型单位伤害加成
* bonus_v_infantry 对步兵单位伤害加成
* damage 普通伤害
* ap_damage穿甲伤害

## 远程武器 

远程武器：missile_weapons_tables

投射物：projectiles_tables，主要武器属性在这里设置

* Shots Per Volley：多管射击弹丸量，鼠特林原版是18
* Damage：伤害
* Ap Damage：穿甲伤害
* Projectile Number：一次发射投射物数量。
* base_reload_time（基础装填时间和之前的reload不是一种东西，坦克炮装填时间这里写的是11，游戏里则是9.9秒）
* Effective Range：射程
* Minimun Range：安全射程？（如果敌人进入这个射程，将不会开火，防止误炸自己）
* Muzzle Velocity：弹道飞行速度。
* Can Damage Buildings 是否可以摧毁房屋
* Can Bounce：是否会跳弹（视觉效果，如果抛射物无跳单物理效果，即使是勾选了也无效果）
* Calibration Distance：校准距离（在这个距离内，比较好瞄准）
* Calibration Area：炮弹落点范围，值越小炮弹命中率约准
* Expiry Range：有效距离，超过有效距离抛射物会小时，设置的值必须大于所有射程。
* Projectile Penetration：穿透效果（步枪改高了一枪倒一排）	
* Projectile Display：投射物模型

key

* wh_emp_rifle_bullet   帝国火枪  
* wh_main_emp_rifle_repeater 帝国骑兵步枪
* wh2_dlc12_skv_ratling_gun_bullet 鼠人加特林机枪
* wh2_dlc14_skv_poison_wind_mortar_globe 毒风迫击炮

## 单位模型

unit_variants_tables：兵模兵牌

* Faction：不填写
* Variant：兵模
* Unit Card：兵牌

variants_tables：修改兵模尺寸

## 坐骑

mounts_tables：坐骑配置总表

> 1）不是什么生物都能骑，需要那个生物本身有作为坐骑的动作
>
> 2）也不是什么人都能去骑坐骑，需要那个人拥有骑乘动作或者能够使用其他人的骑乘动作
>
> 3）配置坐骑后，单位的移速及碰撞数据由坐骑方面配置生效，原基础单位的配置不再实际生效

* Animation：坐骑动画，模组必须有骑乘动作才可以。
* Entity：读取battle_entities_table
* Audio Armour Type：护甲声音
* Variant：兵模
* Voiceover：坐骑声音

## 单位移动碰撞数据

battle_entities_table

> 大部分都是数值化内容，可以自己看着填写，实际移动的东西是哪个就在哪个的表单配置这个东西，步兵就是用land表配置，骑兵就是在mount表配置，后面的战车和火炮一样。

该数据库记录单位模组的物理参数，如速度、类型

* key：模组名，在其他数据库中以key属性调用。
* type：类型，常见的类型包括man（人类）、horse（骑兵）、giant（巨人）、artillery（炮兵）、chariot（战车），值得注意的是虽然战车模型的类型理论上应该是chariot，但实际使用的一般是giant。
* 速度
  * walk_speed：步行速度。
  * run_speed：跑步速度，也就是单位面板上显示的速度，实际显示数值是该参数乘以10。
  * charge_speed：冲锋速度，一般比奔跑速度快不少，因此如果双方速度差距不大，一方打出冲锋后另一方即使试图拉走可能也拉不开。
* fire_arc_close：射击角度，单位为度，一般为60，对全向射击单位该参数为360。

## 