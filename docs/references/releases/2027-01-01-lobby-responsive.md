# 2027-01-01 正式版：大厅视觉与有效安全区适配

## 版本链路
- 正式基线：`bab94b070def49ad185e20b6eaa1bab4005a2443`（1.3.87，梦境宝箱解锁前隐藏）。
- 来源：已确认预览 `c5ede70b80711ee033e652f2ea14f0fe0b18128f`（不含）至 `2d1980d9912f92a59782c89a78946280c14a7a0f`（含，1.3.329），完整10个提交聚合成一个正式小版本。用户确认短横屏逻辑、宝箱位置、最终D版联机图标，并于1月1日01:18明确要求同步正式版及准备微信同步。
- 本次定向同步后，570个 web/ 文件中568个与已确认预览完全一致，仅 js/ui.js 与 js/updater.js 保持正式版原分享及更新地址。本次不覆盖正式应用身份、原生签名、AppID、正式分享/更新地址；保持预览和正式仓版本号独立。

## 最终生效的变化
- 【玩法与数值】宝箱首通第2关开放不变，计时、收益、概率、领取与存档不变。未解锁不生成热区或装饰。已解锁宝箱与右下出发按钮行垂直对齐，位于宠物正下方；领取光点仍飞向晶石栏。所有主线规则、角色解锁、每日梦境、派遣、噩梦及战斗数值不变。
- 【美术与UI】大厅从可用宽度计算：扣除系统左右实际遮挡后两侧各留2%；无刘海/屏下摄像头无实际占用时对称，左/右刘海分别单侧避让。左栏29.5%、右玩法栏28%可用屏宽；Logo左边、称号右边与详情栏对齐；角色卡和详情同宽。角色/浮岛/名称/旋转放射线/光晕同轴，遇短屏及宽安全区动态限制显示尺寸以防重叠，不降低资产质量。短横屏共用640设计宽度的比例单位，3:2/4:3在纵向空余时增加地图与技能文字行数。
- 首页角色特征标签：护盾辅助、范围伤害、灵活机动、防御辅助、治疗辅助、范围控制、回旋攻击；角色详情保留原完整职业。
- 右上扭蛋机、矿场、联机三项使用统一128×128透明PNG及显示槽，文字基线相同。扭蛋机为原安卓同款Noto Emoji v2.034的圆顶777机台（Apache-2.0，随包附许可证和NOTICE）；矿镐为64px原像素图无损2倍放大；联机为原创双人D版，相同轮廓、同水平线、原深浅蓝色、右侧约55%可见面积。中间尝试的双手柄、像素扭蛋机、错落/高对比配色均已被替代，不复活。
- 【性能】静态CSS和小型图标，不增加每帧计算。人物原 192/256 高精度动画、地图/战斗优化保留。禁止为降低成本改回字体Emoji或缩略图。
- 【存档与兼容】不修改存档、云存档、广告或网络服务；保留正式身份与更新通道。
- 【微信对齐】按本详单连同前次[七区70关大版本](2026-12-31-mainline-70.md)、[宝箱门槛修复](2026-12-31-chest-gate.md)迁移。微信原生Canvas需将有效宽度、2%边距、三图尺寸与文字基线映射到同一几何，保留胶囊与手柄避让；联机保持暂不上线，不接中继/IAA。许可文件随资产打包，禁止覆盖合作方云存档、剪贴板与微信性能适配。

## 验收（本次正式构建）
- 实际构建入口：8种横屏三图尺寸、标签基线、左右留白、宝箱轴线与三玩法切换；3短屏×7英雄×3模式共63组；4种尺寸左刘海×7、804×360无刘海与反向刘海各7，共42组检测实际角色不透明像素与详情间距、品牌/称号对齐。
- 源码入口：4种尺寸新档/旧档主线0/1/2，切换角色与宝箱真实解锁门槛。
- 所有浏览器测试CPU节流16倍，合成隔离存档。未执行真实手机GPU或玩家数据测试。
- 验收代码：`test/lobby-tile-baseline-browser.cjs`、`test/short-lobby-browser.cjs`、`test/lobby-hero-clearance-browser.cjs`、`test/chest-gate-browser.cjs`，及已同步的`test/chest-position-browser.cjs`。
- 变更源码：`web/css/style.css`、`web/js/lobby.js`、`web/js/storyui.js`、`web/js/data.js`，三个图标、2份许可、SVG源和测试；重新构建 `docs/`，281个运行时资源。完成发布后从 Git 与流水线读取实际正式提交和版本号。

## 上游提交清单
- [`f4bd9a63d108ac4091213f0f9e70d3b9d918c6f1`](https://github.com/Designer-Awei/infinite-dream-preview/commit/f4bd9a63d108ac4091213f0f9e70d3b9d918c6f1): fix: 大厅宝箱独立布局与人物背景同轴
- [`b77accf7152712feef4b6e656c69db822bae49f6`](https://github.com/Designer-Awei/infinite-dream-preview/commit/b77accf7152712feef4b6e656c69db822bae49f6): fix: 短横屏和平板大厅按比例自适应
- [`aa1bf904a25d9d11c049f09fe1d86558ac6d85e6`](https://github.com/Designer-Awei/infinite-dream-preview/commit/aa1bf904a25d9d11c049f09fe1d86558ac6d85e6): fix: 扭蛋机矿场联机入口文字基线一致
- [`adacadcff87f55f2dbc0aae18fcaaaf29337a0ba`](https://github.com/Designer-Awei/infinite-dream-preview/commit/adacadcff87f55f2dbc0aae18fcaaaf29337a0ba): fix: 大厅三个入口统一原生图标与文字基线
- [`b7a6caa07d4505207ce8bd818f434ff61bd9ef40`](https://github.com/Designer-Awei/infinite-dream-preview/commit/b7a6caa07d4505207ce8bd818f434ff61bd9ef40): fix: 大厅详情栏留白与四字角色特征标签
- [`c64495a07f465a7813de91f658071dabf7fd958e`](https://github.com/Designer-Awei/infinite-dream-preview/commit/c64495a07f465a7813de91f658071dabf7fd958e): fix: 大厅品牌和称号随详情栏对齐安全区
- [`d57e64557f579ac964fe6300ad36992fc1773f6c`](https://github.com/Designer-Awei/infinite-dream-preview/commit/d57e64557f579ac964fe6300ad36992fc1773f6c): fix: 大厅按有效安全区计算统一比例与对称留白
- [`831fa8a680ed6ad4d98f805220b965c047728238`](https://github.com/Designer-Awei/infinite-dream-preview/commit/831fa8a680ed6ad4d98f805220b965c047728238): fix: 恢复经典扭蛋机和简洁双人联机图标
- [`f192a79da2348bb2c1615ba676dc2f59ee7b2721`](https://github.com/Designer-Awei/infinite-dream-preview/commit/f192a79da2348bb2c1615ba676dc2f59ee7b2721): fix: 联机双人图标共用相同直立轮廓
- [`2d1980d9912f92a59782c89a78946280c14a7a0f`](https://github.com/Designer-Awei/infinite-dream-preview/commit/2d1980d9912f92a59782c89a78946280c14a7a0f): fix: 联机图标采用用户确认的D版
