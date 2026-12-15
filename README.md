# 深空当铺 Mod · 米塔角色合集

**[下载米塔角色合集（五位角色和帽子米塔玩偶）](https://github.com/Aoogle-Zeroer/DeepSpacePawnshop-Mod-Player/raw/refs/heads/main/MitaCollection-ITEM-4.zip)**

一个 `MitaCollection` 文件夹、一个游戏内启用项，即可加载本合集当前全部角色：**帽子米塔、米拉、短发米塔、瞌睡米塔和疯狂米塔**。五位角色各有角色图、中文对话和专属对话框。

已验证 Steam **1.0.1.5（BuildID 27316719）** · [SHA-256 校验（可选）](SHA256SUMS.txt)

ITEM-4 版已通过 20 项实机验收，覆盖五位角色、模组扫描、玩偶交易和存读档。

## 帽子米塔玩偶

目前只能通过 F9 → Spawn → Open Debug Spawner 输入 `dsp_items_hat_mita_doll` 生成。玩偶占 2×2 格，基础价值为 520，属于奢侈品。暂时没有常规获取或角色赠送途径。

请先备份存档，单独使用合集测试槽。不要同时启用独立物品版 MitaItems 或独立角色版。跨版本迁移及持有玩偶时停用再启用的恢复效果尚未验证。

## 五位角色

| 顾客 | 怎么遇见 | 交易与对话 |
| --- | --- | --- |
| 帽子米塔 | 依原版规则用食品展示柜吸引探险供应商，或使用买家推荐服务 | 收购食品，带有「夜猫」对话框。合规食品在 Market 阶段享有「帽子米塔的爱慕」+25 个百分点。 |
| 米拉 | 依原版规则用对应展示柜吸引自卫爱好者，或使用买家推荐服务 | 收购原版允许的武器、弹药与护甲。带有「暮紫书卷」对话框；适购商品在 Market 阶段享有「米拉的安全需求」+25 个百分点。 |
| 短发米塔 | 依原版规则用材料类展示柜吸引下层区发明家，或使用买家推荐服务 | 为维修传送机收购原版允许的材料、模块、节点、工具及能量电池。她有蓝色齿轮对话框，并以「亲爱的」开头。适购商品在 Market 阶段享有「短发米塔的传送机计划」+25 个百分点。 |
| 瞌睡米塔 | 第 14 天起，按原版规则用价值达到 300 的日用品展示柜吸引上层区仆从，或使用对应的买家推荐 | 收购日用品，有眼罩名称框和月亮正文框。适购商品在 Market 阶段享有「瞌睡米塔的梦游」+25 个百分点。 |
| 疯狂米塔 | 第 14 天起，按原版规则用价值达到 350 的对应装备展示柜吸引私人安保承包商，或使用对应的买家推荐 | 收购符合原版条件的武器、弹药与护甲，拒收简陋装备和日用品。适购商品在 Market 阶段享有「疯狂米塔的痴迷」+25 个百分点。 |

五位角色的初始预算均为各自原版实际初始预算的 1.52 倍，按原版方式取整。Market 加成与其他市场修正相加。展开交易属性的「特殊人物」栏目即可查看。购买资格、议价和扣款沿用原版机制。

![帽子米塔在店铺柜台说话的实机截图](images/hat-mita-in-game.png)

## 角色与对话框设计

| 角色图 | 名称牌 | 正文框 |
| --- | --- | --- |
| ![帽子米塔角色图](images/hat_mita.png) | ![帽子米塔夜猫名称牌](images/hat_mita_nameplate_192x160.png) | ![帽子米塔酒红正文框](images/hat_mita_dialogue_panel_192x160.png) |
| ![米拉角色图](images/mila.png) | ![米拉暮紫书卷名称牌](images/mila_nameplate_192x160.png) | ![米拉暮紫书卷正文框](images/mila_dialogue_panel_192x160.png) |
| ![短发米塔角色图](images/short_hair_mita.png) | ![短发米塔蓝色齿轮名称牌](images/short_hair_mita_nameplate_192x160.png) | ![短发米塔蓝色齿轮正文框](images/short_hair_mita_dialogue_panel_192x160.png) |
| ![瞌睡米塔立绘](images/sleepy_mita.png) | ![瞌睡米塔眼罩名称框](images/sleepy_mita_nameplate_192x160.png) | ![瞌睡米塔月亮正文框](images/sleepy_mita_dialogue_panel_192x160.png) |
| ![疯狂米塔立绘](images/crazy_mita.png) | ![疯狂米塔名称框](images/crazy_mita_nameplate_192x160.png) | ![疯狂米塔正文框](images/crazy_mita_dialogue_panel_192x160.png) |

## 安装合集

1. 下载首页的 `MitaCollection-ITEM-4.zip`，退出游戏。在 Steam 库右键游戏，选择「管理 → 浏览本地文件」。
2. 解压后，把整个 `MitaCollection` 文件夹放入游戏的 `Mods` 目录。若已安装旧合集或单角色版，先将旧文件夹移出 `Mods` 并备份。安装后应能看到 `Mods/MitaCollection/manifest.xml`，且 DLL 与清单同层。
3. 启动游戏，在 Mods 菜单启用 **「米塔角色合集」**。如果游戏要求审核或重启，按提示操作。五位角色共用这一个启用项，之后按各自的原版顾客生成规则到访。

ZIP 内已包含合集 DLL、清单、本地化文件、角色和玩偶资源。页面上的配图与校验表仅供预览或核对。

更新或卸载时先退出游戏，再移出原 `Mods/MitaCollection` 目录。其他 Steam 版本和修改同一顾客或交易规则的 Mod 组合尚未验证。

<details>
<summary>旧版归档与回退</summary>

[MitaCollection-Five-Characters.zip](https://github.com/Aoogle-Zeroer/DeepSpacePawnshop-Mod-Player/raw/refs/heads/main/MitaCollection-Five-Characters.zip) 为不含玩偶的五角色版。

[MitaCollection-Three-Characters.zip](https://github.com/Aoogle-Zeroer/DeepSpacePawnshop-Mod-Player/raw/refs/heads/main/MitaCollection-Three-Characters.zip) 包含帽子米塔、米拉与短发米塔。

[MitaCollection-MILA-5.zip](https://github.com/Aoogle-Zeroer/DeepSpacePawnshop-Mod-Player/raw/refs/heads/main/MitaCollection-MILA-5.zip) 是仅含帽子米塔与米拉的旧版合集。回退时先移出当前合集文件夹，再安装旧版。

[HatMita-M8.zip](https://github.com/Aoogle-Zeroer/DeepSpacePawnshop-Mod-Player/raw/refs/heads/main/HatMita-M8.zip) 供旧版本回退使用，安装目录为 `Mods/DeepSpacePawnshopMod`。使用角色合集时请将独立版移出 `Mods`。

</details>

## 鸣谢与声明

感谢《Probably Stolen》开发团队提供内置 ModLoader，也感谢参与实机验收的玩家。游戏截图由项目用户提供，角色和界面配图来自该 Mod 的运行素材。本项目为非官方 Mod，与原游戏开发团队无隶属关系。
