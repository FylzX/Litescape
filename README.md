<h1 align="center">Litescape</h1>

<p align="center">简体中文 | <a href="#english">English ↓</a></p>

<p align="center">网页标签页里的 Litematica, 你的朋友还能实时围观你建造</p>

<p align="center"><a href="https://litescapemc.pages.dev">litescapemc.pages.dev</a> 有预览器的在线演示</p>

<p align="center">
  <img alt="Minecraft 1.21.1 至 26.3" src="https://img.shields.io/badge/Minecraft-1.21.1%E2%80%9326.3-555?style=flat-square">
  <img alt="Fabric Loader 0.20.1+" src="https://img.shields.io/badge/Fabric_Loader-0.20.1%2B-555?style=flat-square">
  <img alt="Litematica 0.29.1" src="https://img.shields.io/badge/Litematica-0.29.1-555?style=flat-square">
  <a href="LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/badge/license-MIT-555?style=flat-square"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/viewer-dark.png">
  <img alt="一个大概建了 80% 的小屋投影放置。已放置的方块正常渲染, 没建完的屋顶显示为半透明的幽灵方块, 侧边栏显示建造进度和谁能看到这个共享原理图" src="docs/images/viewer-light.png">
</picture>

Litescape 是一个支持 Minecraft 1.21.1 到 26.3 的 Fabric 模组。它可以把你的 Litematica 选区和投影放置 (还有 [BuildPrint](https://modrinth.com/mod/buildprint) 建筑) 变成 3D 模型显示在浏览器标签页里。在装了这个 mod 的服务器上分享一个投影放置, 大家就能一起围观屋顶迟迟没封顶的样子了

## 功能特性

- **真正的 3D 视图** 在 Litematica 里框选一个区域, 它就会带着你的资源包纹理显示在 `http://127.0.0.1:8723/` 上
- **建造进度** 放对的方块正常显示, 缺的显示为幽灵方块, 放错的显示为红色, 朝向不对的显示为琥珀色, 而配错的红石元件 (比如放反的侦测器, 延迟档位不对的中继器) 会显示成紫色, 免得混在普通外观错误里看不出来。"剩余 88 个" 这种进度每 2 秒刷新一次。按 <kbd>N</kbd> 键就能飞到下一个错误方块那里, 看看原本应该放什么
- **材料列表包含实体** 物品展示框和里面的物品, 盔甲架和身上的装备, 画, 矿车, 船还有末地水晶都会算进材料里, 标在 "实体物品" 那几行。建造进度目前还没法把实体跟游戏世界做比对, 所以这些行只告诉你得准备多少, 不会显示已经放了多少。3D 视图会画出带物品的展示框, 把画和盔甲架画成简单几何体, 矿车之类的其他实体显示成小标记, 鼠标悬停上去就能看是什么。生物和掉落物不算在内。原理图里箱子, 木桶和漏斗装的东西也会列在 "容器内" 那几行, 方便你建好容器后往里填, 建造进度同样不检查容器里的东西
- **替代方块** 故意用圆石代替石头砌一堵看不见的暗墙? 按 <kbd>N</kbd> 走到其中一个方块那儿, 选 "在此建筑中接受用圆石替代石头" 就行。被接受的方块会计入已建造, 图例会显示替代了多少个, 悬停信息卡还是会写明实际放的方块名。在共享原理图里, 只有所有者或 OP 可以接受替代方块, 而且所有看的人都会同步收到同一份替代列表。中继器, 侦测器, 活塞和漏斗这类红石元件不能被替代, 所以调错的延迟依然会保持紫色提醒
- **建造顺序** "顺序" 图层模式会按生存模式下的合理顺序一步步展示原理图, 并列出每个阶段需要的材料。水会等挡住它的方块建好后再放, 岩浆放最后, 免得谁手滑把岩浆和水混成黑曜石。这个模式不会帮你规划脚手架或者走路路线
- **尚缺材料统计** 游玩的时候, 材料列表会自动统计你身上带了多少东西 (包括潜影盒里的), 显示每种方块你已经有几个, 还差几个。如果某样材料已经备好放在箱子里了, 可以打勾标记一下, 勾选状态会按原理图存在当前浏览器里, 所以在桌面端应用和导出的网页里也都有效。已经够数和打勾的材料会自动沉底, 点 "隐藏已拥有" 就能藏起来。你的背包数据只留在自己电脑上, 绝对不会发给服务器或者你分享的人
- **蓝图视图** 按 <kbd>B</kbd> 键或者在图层模式里选 "蓝图", 就能切换成无透视的正交视图, 支持从顶部, 正面 (南), 背面, 左侧或右侧看。配合 "分层切片" 功能, 顶视图就能变成逐层看的方块平面图。拖着旋转的时候画面也会保持平的。光影包需要透视效果, 所以蓝图模式下会自动关掉光影
- **原材料统计** 材料列表可以把要放的方块折算成你实际要去收集的原材料: 64 个石砖算成 64 个石头, 6 个橡木楼梯算成 3 根橡木原木, 混凝土折算成沙子, 沙砾和染料。它会跟着服务器自己的合成配方和切石机配方走, 拆到需要挖, 种或者烧的原材料为止。每次合成都会向上取整, 列表里还会显示多出来的边角料。单人模式和装了 Litescape 的服务器都能用
- **农场测试** 在桌面端应用里打开一个原理图文件, 点一下挂机站的位置和要拉的拉杆, 再点运行。后台的测试服务器就会快进跑这个农场, 然后告诉你每小时产出多少, 以及给每个 tick 增加了多少毫秒的开销。测试的时候 Minecraft 可以关着不用开。具体看下面的[农场测试](#农场测试)
- **刷怪检测** 这个面板会把视野里所有能让当前维度常见刷怪塔生物生成的方块标出来: 主世界看僵尸, 下界看僵尸猪灵 (插火把也挡不住它们刷), 末地看末影人。用来检查防刷怪非常顺手。不过它只能看到当前视图范围内的方块, 开着光影包的时候也会关掉
- **跨维度农场** 把分布在不同维度的农场连起来看, 比如把下界基岩顶上的刷金塔和主世界的仓库连到一起。"传送门" 面板会按游戏自己的机制算出每个传送门实际会传到哪儿, 把那些会把物品传歪的传送门标出来
- **分享功能** 点一下 "分享", 其他装了 mod 的玩家就能跟着看了。每个投影放置都是单独开关分享的, 只有所有者或 OP 能取消分享。如果你在自己已经分享过的位置上再分享一个投影放置, 俩会自动合并成一个, 免得同一个地方在列表里出现两遍
- **导出为网页** 把建筑发给没装 mod 的朋友。它会保存成一个单独的 `.html` 文件, 在 Chrome, Firefox 或 Safari 里双击就能打开, 不用开 Minecraft, 不用服务器也不用联网, 用的还是同一个预览器: 分层, 顺序模式, 悬停查看和材料列表全都有。一个小屋大小的建筑大概 0.6 MB, 大部分体积其实是预览器代码本身。超过 10 MB 会提醒你, 超过 100 MB 就导出不了了
- **分享请求** 有人给你分享的时候, 你可以点接受或拒绝。服务器会记住你的选择, 以后想藏起来也随时可以再隐藏
- **系统通知** 你在玩 Minecraft 的时候, 收到分享请求, 所有者更新了你接受的原理图, 或者当前打开的建筑造完了, 系统都会弹通知提醒。点一下通知就能直接跳到那个视图。桌面端应用里默认开启, 浏览器里默认关着, 需要去 "设置 → 通知" 里自己打开
- **访问权限控制** 可以设成所有人可见, 只限你挑的玩家, 或者只有你自己能看 (默认)。权限由服务端强制把关
- **加载到 Litematica** 点一下就把共享原理图直接丢进你游戏的对应坐标里, 连箱子和漏斗里的东西一起载入
- **周边环境** 把建筑周围 8, 16 或 32 格的地形拍个快照带出来, 免得建筑孤零零地浮在虚空里。默认显示成灰色的
- **贡献榜** 统计谁放了多少个对的方块, 还带玩家 Minecraft 头像。水桶岩浆桶倒的, 活塞推的还有 `/fill` 填的都不算, 防作弊这块我们早就盯过了
- **多服务器切换** 切换器会按 Minecraft 账号记住你进过的每一个服务器
- **光影包支持** 支持 Iris 和 OptiFine 光影包, 通过 WebGL 2 渲染 (具体看下面)
- **多窗口支持** 在桌面端应用里, 点 "文件 > 新建窗口" (macOS 是 <kbd>⌘N</kbd>, Windows 和 Linux 是 <kbd>Ctrl+N</kbd>) 就能多开一个预览窗口, 这样 3D 视图放一个显示器, 材料列表或者第二个建筑放另一个显示器。按住 <kbd>⌘</kbd> 点侧边栏里的视图, 或者在命令面板里按 <kbd>⌘Enter</kbd> 选中它, 就能在新窗口里打开。每个窗口都有自己的视图, 服务器选择和面板状态。主题, 语言和隐藏的分享则是全局通用的。因为每个窗口都要用显卡渲染建筑, 最多同时开四个
- **手机或平板副屏** Minecraft 全屏玩的时候, 可以把材料列表和建造进度放到第二块屏幕上盯着看。去 "设置 → 手机或平板" 打开开关然后扫二维码就行。手机端只能看不能改任何东西。默认是关着的, 具体看[隐私与安全](#隐私与安全)
- **预览器实用功能** 分层切片, 悬停认方块, 点击孤立显示单一材料, 截图, 环绕转圈和建造延时视频, <kbd>⌘K</kbd> 命令面板, 明暗主题切换, 还有 10 种语言

在游戏里输入 `/litweb`, 或者直接点聊天栏里的链接就能打开

[Wiki](https://github.com/GA16-24/Litescape/wiki) 里有手把手教程, 所有服务端设置和指令说明, 还有常见问题的解答

## 安装

去下载 Litescape 桌面端应用。它会自动找你的 Minecraft 实例, 帮你装好 mod 和前置依赖, 或者直接给你建一个开箱即用的整合实例

```sh
brew install --cask GA16-24/tap/litescape   # macOS 和 Linux
```

Windows 用户去 [Releases 页面](https://github.com/GA16-24/homebrew-tap/releases)下 `.exe` 运行 (ARM 电脑选 `win-arm64`)。不用 Homebrew 的 Linux 用户也能在那儿下 `.AppImage`, `.deb` 或 `.rpm`

这个应用能读取官方 Minecraft 启动器, Prism, Modrinth App 和 CurseForge。在实例旁边点 "安装", 然后从那个启动器进游戏就行。点安装会自动把缺的 Fabric API, MaLiLib 和 Litematica 补齐。它支持 Fabric 的 Minecraft 1.21.1 到 26.3, 会装对应游戏版本的 jar 包。"创建 Litescape 实例" 会直接在启动器里建好带全套东西的配置, 不过点之前记得先把官方启动器关了, 不然它可能会把配置覆盖掉

应用也能直接打开原理图文件: 支持 Litematica 的 `.litematic`, WorldEdit 的 `.schem`, 还有结构方块, 数据包和机械动力 (Create) 存的结构 `.nbt` 文件。双击文件, 在 "打开方式" 里选 Litescape, 或者把一个或多个文件拖到应用任意窗口或程序坞图标上, 就能在预览器里打开。应用只读取文件, 绝对不会移动或改动你的原文件

macOS 版本暂时还没做公证 (notarized)。用 cask 装会自动清掉隔离标记。如果你是自己下 `.dmg` 装的, 记得去 "系统设置 → 隐私与安全性" 里允许运行

### 不使用桌面应用手动安装

客户端和服务端都是同一个按游戏版本编出来的 jar 包, 自己丢进 `mods/` 文件夹就行

| 位置 | 所需组件 |
| --- | --- |
| 客户端 | Fabric Loader 0.20.1+, Fabric API, Litematica (及 MaLiLib) 或 BuildPrint 0.1.46, 本模组 |
| 服务端 (可选) | 在 Fabric 服务端的 `mods/` 中放入[来自 Modrinth 的本模组 jar](https://modrinth.com/mod/litescape) 和 [Fabric API](https://modrinth.com/mod/fabric-api)。不用装 Litematica。具体看[服务端配置](#服务端配置) |

每个 Litematica 版本分支对应一个 jar 包, 按你的 Minecraft 版本挑就行:

| Jar 文件名后缀 | Minecraft 版本 |
| --- | --- |
| `+1.21.1` | 1.21.1 |
| `+1.21.2` | 1.21.2, 1.21.3 |
| `+1.21.4` | 1.21.4 |
| `+1.21.5` | 1.21.5 |
| `+1.21.6` | 1.21.6, 1.21.7, 1.21.8 |
| `+1.21.9` | 1.21.9, 1.21.10 |
| `+1.21.11` | 1.21.11 |
| `+26.1` | 26.1, 26.1.1, 26.1.2 |
| `+26.2` | 26.2 |
| `+26.3` | 26.3 |

26.2 之前的 jar 包大概有 20 MB, 因为里面打包了着色器编译器 (LWJGL 的 shaderc 和 SPIRV-Cross), 后来的新版 Minecraft 自己就带了这些东西

如果不装服务端那边, 客户端也能直接读自己当前加载的区块, 并告诉你这些区块覆盖了选区的多大比例

## 农场测试

在应用的等待界面点 **Test a farm (农场测试)**, 或者走应用菜单 (<kbd>⌘⇧F</kbd>)。窗口会列出每个实例 `schematics` 文件夹 (机械动力 Create 也把原理图放那儿) 和 WorldEdit 的 `config/worldedit/schematics` 里的 `.litematic`, `.schem` 和 `.nbt` 文件。点 **Open file… (打开文件…)**, 双击文件或者拖一个进去都能加别处的文件。挑好一个之后, 农场测试面板会让你选这几样:

- **挂机点 (AFK spot)** 点 "在 3D 中选择", 再点一下你平时站着的那个方块。系统会在那儿放一个假人替身, 这样怪的刷新和消失就跟真人在旁边挂机一模一样了。不需要玩家在旁边的农场留空就行。如果有什么方块挡着站位, 应用会把它标红并写出名字
- **拉杆和按钮** 点 "在 3D 中选择", 然后依次点要触发的拉杆或按钮。测试在建筑放好之后会拉或按它们一次
- **需保持填满的容器** 给熔炉阵列这种需要一直喂材料的机器用的: 点 "在 3D 中选择", 点要往里填东西的箱子, 木桶或漏斗, 再给每个挑一种物品 (比如粗铁或煤炭)。每挑一个, 3D 视图里都会给它打个跟列表行对应的数字标签。测试的时候系统会一直把它们补满
- **运行时长** 可以选游戏时间 10 分钟, 1 小时或者 1 天, 还得选一下测试用的维度和生物群系

点 **Run test (运行测试)**。第一次跑会去 Fabric 和 Mojang 下载服务端, 再从 Modrinth 下 Fabric API, 大概需要一分钟。弄好之后, 那个服务端上的 Litescape 会把农场贴到一个空世界里, 拉动你的拉杆, 然后用 `/tick sprint` 快进跑完。跑一小时游戏时间, 简单的农场不到 1 秒就出结果, 塞满怪的复杂农场最多大概 20 秒。跑完就能看到农场的箱子和漏斗每小时收了多少东西, 还有 **服务端开销**: 这个农场在每个 tick 允许的 50 毫秒里额外吃掉了多少毫秒。如果你的服务器平时一个 tick 就已经跑到 45 ms 了, 那再加一个开销 6 ms 的农场就会卡服。建筑里要是有熔炉, 烟熏炉或高炉, 结果还会告诉你每小时烧了多少个物品, 离它们的极限满速还差多少

目前还干不了的事: 没被设成保持填满的容器开局是空的, 刷怪笼里刷什么怪这类方块数据不会被复制, 原理图里的生物和矿车会被忽略, 而且农场周围没有地形, 所以刷怪塔的效率测出来是个理想最佳值。另外开销是在你自己的电脑上测的, 不是在你远程服务器上测的

这个应用得从 mod 里学习方块长啥样, 所以用农场测试之前, 记得先带着 Litescape 启动一次 Minecraft 26.3

## 测试服务器

农场测试就是跑在它上面的, 你自己也能拿来用: 从等待界面或者应用菜单打开 **Test server (测试服务器)** (<kbd>⌘⇧S</kbd>)。这是一个自带 Litescape 和 Fabric API 的空白世界 Fabric 服务器, 只监听 `127.0.0.1`, 外人进不来。你连 `localhost` 就能进去。窗口里能看到服务器的每 tick 耗时, TPS 和内存占用, 有切白天, 清天气, `/tick sprint 1d` 和冻结 tick 的快捷按钮, 下面还有个能输任意指令的控制台。它跑的是应用支持的最新版本 Minecraft 26.3, 需要 Java 25, 只要你在启动器里启动过一次 Minecraft 26.3, 应用就会自动借那边的 Java 来用, 或者从 `JAVA_HOME` 找。点 "打开文件夹" 能看到世界存档和 `server.properties`。关掉桌面应用的时候会自动保存世界并停服

## 光影包

打开 Shaders (光影) 标签页或者按 <kbd>V</kbd> 键。光影包会从你的 Iris `shaderpacks` 文件夹里读, 要是里面空的, 这个标签页也能直接从 Modrinth 下热门光影。光影设置, 预设配置和滑块都有。时间, 天气和分辨率都在 Scene (场景) 下面调

测过没问题的: Complementary Reimagined 和 Unbound, BSL, MakeUp Ultra Fast, Sildur's Vibrant, Solas, Super Duper Vanilla, Bliss。Photon 能跑起来, 不过天空是黑的

mod 会像 Iris 一样把光影包预处理一遍, 用 glslang 编译, 再用 SPIRV-Cross 转译, 最后页面用 WebGL 2 把通道链路跑起来。浏览器毕竟不是原生显卡: 不支持 compute shader 和 geometry shader, 只渲染地形 (不画实体, 云和粒子), 生物群系永远算作平原, 而且 LabPBR 贴图还没做加载

## 服务端配置

第一次启动之后会生成 `config/litweb-server.properties`

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `region-read` | `ops` | 允许谁从服务端读取区域数据用于选区视图 (`ops` 仅管理员, `everyone` 所有人, `none` 禁用)。其他人只用自己本地加载的区块 |
| `shared-progress` | `everyone` | 允许谁请求共享原理图的建造进度。如果担心有人借此探图 (scouting), 可以改成 `ops` |
| `max-shared-per-player` | `20` | 单个玩家最多可以同时分享几个原理图 |
| `terrain-capture` | `ops` | 允许谁带出周边地形快照 (`ops`, `everyone`, `none`)。周边地形有可能会暴露矿物和地下基地 |
| `terrain-max-margin` | `32` | 周边地形最多抓几格边距, 上限 64 |

共享数据存在 `<世界存档目录>/litweb/` 里。服务端读方块只碰已经加载的区块, 所以没人能靠框一个十万八千里外的选区把服务器卡死

## 隐私与安全

本地 Web 服务器只监听 `127.0.0.1`, 只要 `Host` 或 `Origin` 不是本地页面就会直接拒绝, 所以其他网站和别的电脑都读不到你的世界

手机和平板访问是唯一的例外。在电脑端设置里手动打开之前它一直关着, 而且下次重开 Minecraft 时默认又会自动关掉, 除非你选了一直保持开启。开着的时候:

- 系统会在你电脑的局域网 IP 地址 (比如 `192.168.1.20`) 上再开一个监听端口, 不会绑到别的地方。它只回应来自私有地址或链路本地地址, 而且请求的就是这个精确 IP 的设备
- 每次请求都得带二维码里的配对码。配对码是 256 位随机密钥, 每次重开访问都会重新生成。扫完码后手机会把它存在网页脚本读不到的 Cookie 里。连续输错十次配对码就会自动把访问关掉
- 配对好的设备能看到你电脑预览器里显示的东西: 你的选区, 投影放置和别人分享给你的原理图, 它们的建造进度, 材料列表, 箱子内容和告示牌文字, 你包里的东西, 你的玩家名, 你加过的服务器和地址, 还有谁在线。它没法分享或取消分享, 回应分享请求, 加载到 Litematica, 改备注, 改权限或替代方块, 也动不了光影包或设置。mod 自己就会直接拒绝这些请求, 页面上也会把按钮藏起来
- 局域网传输走的是明文 HTTP, 没加密。在同一个网络里能抓包的人 (比如咖啡馆, 学校或者其他公共 Wi-Fi 上) 都有可能截获配对码, 在你关掉之前偷看手机上显示的东西。所以只在信得过的网络里开这功能。另外谁看到了二维码也都能配对
- 在设置里关掉开关会立刻关闭监听端口。第一次开的时候电脑可能会弹框问要不要允许 Java 接受传入连接, 在专用网络里点允许就行

多服务器切换器会把你打开过的内容缓存存在 `~/.litescape/<你的玩家 UUID>/` 里, 这台电脑上的其他系统账号看不见。一旦某个原理图取消了分享或者你失去了访问权限, 下次你再进那个服务器的时候本地副本就会被删掉。不过把某人踢出权限并不会撤回他之前已经下载到本地的东西

导出的网页文件里装着: 建筑的方块数据, 建筑名称, 容器里放的物品, 预览器代码, 还有这个建筑用到的方块纹理 (从你预览时用的资源包里提取出来的)。这些纹理是 Minecraft 官方或者对应资源包作者的 PNG 图片, 所以文件发给朋友看就好, 别传到公开下载站, 记得遵守资源包的授权协议。导出的文件里没有世界坐标 (位置全从建筑角落开始算), 没有玩家名字, UUID 或皮肤, 没有贡献榜, 没有原理图作者, 没有服务器名字或地址, 也不会带建筑周围抓出来的地形。容器里的物品只按种类命名 (因为自定义名字可能是玩家自己敲的字), 告示牌文字也因为同样原因被去掉了。实体只保留种类和手里拿着的东西的 ID, 绝不带实体名字或 UUID, 网页预览器, 手机视图和共享原理图都按这个规矩来。世界坐标和设计者备注只有你在导出弹窗里手动勾选打开了才会写进去, 导出前弹窗也会把文件里到底装了啥都列出来给你看

"光影" 标签页会向 Modrinth 请求图标和下载量, 并下载你挑的光影包。桌面端应用打开的时候会问一下 GitHub 最新版是多少 (每天最多一次), 好提醒你该更新了, 但它绝对不会自己偷偷把更新下载下来。系统通知全是在本地拿页面已有的数据生成的, 由浏览器或系统弹出来。除此之外, 没有任何东西会离开你的电脑

## 已知限制

- 视图最多支持 16,777,216 个方块 (256×256×256)。由于读取世界跑在游戏主线程上, 读世界的上限是 4,194,304 个方块, 所以太大的原理图只能给很小的周边环境边距
- 桌面应用能打开最大 256 MB 的 Litematica `.litematic`, WorldEdit/Sponge `.schem` (Sponge 第 2 版和第 3 版) 还有结构 `.nbt` 文件。要是结构文件里带了多个调色板 (比如沉船的不同变体), 应用只显示第一个。结构文件会把里面每个方块逐一列出来, 所以方块列表上限大约是 1000 万条 (结构方块保存时要是把空气也存进去了, 空气也会占名额)。用数字方块 ID 的老版 MCEdit `.schematic` 文件打不开
- 钟, 潮涌核心, 饰纹陶罐还有少数几个靠游戏独立渲染器画出来的方块只会显示成轮廓线框。旗帜只显示底色, 没有图案。告示牌只显示正面的字, 而且开光影包的时候或者在桌面应用的文件预览器里不显示字
- 开着光影包的时候不画实体, 而且盔甲架一直都不显示身上穿的盔甲
- 生物群系染色只在建筑中心点采样一次
- 选区视图会在选区范围变化或者按 <kbd>R</kbd> 键的时候刷新, 直接在选区里改方块不会自动刷新

## 开发指南

```sh
./gradlew build                       # 在 build/libs/ 里为每个 Minecraft 版本构建 mod jar
./gradlew :26.3:runClientGameTest     # 启动真实客户端并跑一遍全套游戏测试
./gradlew productionTest -Ptest_minecraft=1.21.7  # 在 1.21.7 真实客户端里测发行版 jar, 顺便测一下开服
node web-dev/serve.mjs                # 用游戏测试的夹具数据在 :8194 端口启动 Web 应用
./gradlew :26.3:shaderDev -Ppacks=<folder>  # 不用开 Minecraft, 直接在 :8195 端口起光影 API
node web-dev/expr.test.mjs            # 跑自定义 uniform 表达式测试
node web-dev/ui-tokens.test.mjs       # 检查颜色, 字号和圆角是不是老老实实走了 token
cd desktop && npm ci && npm start     # 启动桌面应用 (记得先跑 ./gradlew build)
node --test desktop/*.test.mjs
```

从源码跑起来的桌面应用会把实例文件夹, 打开的原理图和测试服务器存进单独的 `Litescape Dev` 应用数据目录里 (macOS 上是 `~/Library/Application Support/Litescape Dev`), 绝对不会动到正式版应用的数据。加个参数 `npm start -- --user-data-dir=<dir>` 就能改用你指定的 `<dir>` 目录

访问 `/dev?mode=offline|noworld|empty|full` 可以在开发页面的不同状态间切来切去。跑 `PROBLEMS=40 node web-dev/serve.mjs` 会把 40 个放好的方块变成错误方块, 访问 `/dev?fix=3` 就会修好第 3 个错误, 方便测错误巡检跳转。Web 应用就是纯 ES 模块加内置的 three.js r170, 压根没有构建步骤

想发桌面应用新版本的话, 改一下 `desktop/package.json` 里的 `version`, 合并分支然后推一个 `desktop-v<version>` 的 tag 就行。剩下的看 [CONTRIBUTING.md](CONTRIBUTING.md)

## 致谢

[T3 Code](https://github.com/pingdotgg/t3code) 是这个预览器外观, 主题和命令面板的参考对象。我们抄了他们的作业, 而且他们也知道这事

## English

<details>
<summary><strong>English — click to expand / 点击展开英文</strong></summary>

<p align="center">Litematica, but in a browser tab, and your friends can watch you build.</p>

<p align="center"><a href="https://litescapemc.pages.dev">litescapemc.pages.dev</a> has a live demo of the viewer.</p>

<p align="center">
  <img alt="Minecraft 1.21.1 to 26.3" src="https://img.shields.io/badge/Minecraft-1.21.1%E2%80%9326.3-555?style=flat-square">
  <img alt="Fabric Loader 0.20.1+" src="https://img.shields.io/badge/Fabric_Loader-0.20.1%2B-555?style=flat-square">
  <img alt="Litematica 0.29.1" src="https://img.shields.io/badge/Litematica-0.29.1-555?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-555?style=flat-square"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/viewer-dark.png">
  <img alt="A cottage placement about 80% built. Placed blocks render normally, the unbuilt roof shows as see-through ghost blocks, and the side panel shows build progress and who can see the shared schematic." src="docs/images/viewer-light.png">
</picture>

Litescape is a Fabric mod for Minecraft 1.21.1 to 26.3. It shows your Litematica selection and placements (and [BuildPrint](https://modrinth.com/mod/buildprint) builds) as 3D models in a browser tab. Share a placement on a server that runs the mod and everyone can watch the roof not get built.

## What you get

- **A real 3D view.** Select an area in Litematica and it shows up at `http://127.0.0.1:8723/` with your resource pack's textures.
- **Build progress.** Correct blocks look normal, missing ones are ghosts, wrong blocks are red, wrong orientation is amber, and redstone set up wrong (a backwards observer, a repeater on the wrong delay) is purple so it doesn't hide among cosmetic mistakes. "88 left" updates every 2 seconds. Press <kbd>N</kbd> to fly to the next wrong block and see what should be there.
- **Entities in the materials list.** Item frames and the items in them, armor stands and their gear, paintings, minecarts, boats and end crystals count as materials, in rows marked "Entity item". Build progress doesn't check entities against the world yet, so those rows show what you need, not what's placed. The 3D view draws item frames with their item, paintings and armor stands as simple shapes, and other entities such as minecarts as small markers; hover one to see what it is. Mobs and dropped items are left out. What the schematic's chests, barrels and hoppers hold is listed too, in rows marked "In containers", so you can fill them once they're built; build progress doesn't check those either.
- **Substitutes.** Built a hidden wall from cobblestone instead of stone on purpose? Walk to one of those blocks with <kbd>N</kbd> and choose "Accept cobblestone for stone in this build". Accepted blocks count as built, the legend shows how many there are, and the hover card still names what is really there. On a shared schematic only its owner or an operator can accept substitutes, and everyone who sees it gets the same list. Redstone parts such as repeaters, observers, pistons and hoppers can't be substituted, so a wrong delay stays purple.
- **Build order.** The Order layer mode walks a schematic in survival order, one stage at a time, with the materials for each stage. Water waits for what holds it, and lava goes last so nobody makes obsidian by accident. It doesn't plan scaffolding or walking routes.
- **What you still need.** While you play, the materials list counts what you carry, shulker boxes included, and shows how many of each block you have and how many you still need. Tick a material once it waits in a chest; ticks are kept per schematic in that browser, so they work in the app and exported pages too. Held and ticked materials sink to the bottom, and "Hide what I have" hides them. Your inventory stays on your computer and is never sent to the server or to the players you share with.
- **Blueprint view.** Press <kbd>B</kbd> or pick Blueprint under the layer modes for a view without perspective, from the top, front (south), back, left or right. With Layer slicing, Top is a block-by-block floor plan of one layer. Drag to turn it and it stays flat. Shader packs need perspective, so Blueprint shows the build without them.
- **Raw materials.** The materials list can count what you gather instead of the blocks you place: 64 stone bricks become 64 stone, 6 oak stairs become 3 oak logs, and concrete becomes sand, gravel and dye. It follows the server's own crafting and stonecutter recipes and stops at what you mine, farm or smelt. Each craft rounds up, and the list shows what's left over. It works in singleplayer and on servers that run Litescape.
- **Farm test.** In the app, open a schematic file, click the AFK spot and the levers to pull, and press Run. A test server in the background fast-forwards the farm and tells you its items per hour and how many milliseconds it adds to every tick. Minecraft can stay closed. See [Farm test](#farm-test).
- **Mob spawning.** A panel marks every block in view the dimension's farm mob could spawn on: a zombie in the Overworld, a zombified piglin in the Nether (torches don't stop those) and an enderman in the End. Handy for spawnproofing a farm. It only sees as far as the view, and it's off while a shader pack is on.
- **Cross-dimension farms.** Connect the parts of a farm that live in different dimensions, like a gold farm on the Nether roof and its storage in the Overworld. The Portals panel shows where every portal really leads, by the game's own rules, and flags the ones that would send your items somewhere else.
- **Sharing.** Click Share and other players with the mod can follow along. It's opt-in per placement. Only the owner or an op can unshare. Share a placement over one of your own shares and the two become one, so nobody sees the same spot listed twice.
- **Export as web page.** Send a build to someone without the mod. It saves one `.html` file that opens by double-click in Chrome, Firefox or Safari, with no Minecraft, server or internet, and shows the build in the same viewer: layers, Order mode, hover and the materials list. A house-sized build comes to about 0.6 MB, most of it the viewer. Over 10 MB it warns you, and it won't make a file over 100 MB.
- **Share requests.** Someone shares with you, you Accept or Deny. The server remembers. You can hide it again later.
- **Notifications.** While you're in Minecraft, a system notification says when a share request arrives, when the owner updates a schematic you accepted, or when the build you have open is finished. Click one to jump to that view. On in the app, off in a browser until you turn them on in Settings → Notifications.
- **Access control.** Everyone, only the players you pick, or only you (the default). The server enforces it.
- **Load in Litematica.** One click drops a shared schematic into your game at its coordinates, chests and hoppers included.
- **Surroundings.** Snapshot the land 8, 16 or 32 blocks around the build so it doesn't float in the void. Greyed out by default.
- **Contributors.** Who placed how many matching blocks, with their Minecraft face. Buckets, pistons and `/fill` don't count. We checked for cheaters.
- **Many servers.** The switcher remembers every server you've joined, per Minecraft account.
- **Shader packs.** Iris and OptiFine packs, rendered in WebGL 2 (see below).
- **More than one window.** In the app, File > New Window (<kbd>⌘N</kbd>, <kbd>Ctrl+N</kbd> on Windows and Linux) opens another viewer window, so the 3D view can sit on one monitor and the materials or a second build on the other. <kbd>⌘</kbd>-click a view in the sidebar, or pick it in the command palette with <kbd>⌘Enter</kbd>, to open it in its own window. Each window keeps its own view, server and panels. Theme, language and hidden shares apply to all of them. Up to four at once, since each one draws its build on the graphics card.
- **Phone or tablet.** Keep the materials list and build progress on a second screen while Minecraft is full screen. Turn it on in Settings → Phone or tablet and scan the QR code. The phone can look but not change anything. Off until you turn it on; see [Privacy and security](#privacy-and-security).
- **Viewer things.** Layer slicing, hover to identify a block, click to isolate a material, screenshots, turntable and build timelapse videos, a <kbd>⌘K</kbd> command palette, light and dark themes, and 10 languages.

Type `/litweb` in game, or click the link in chat.

The [wiki](https://github.com/GA16-24/Litescape/wiki) has step-by-step guides, every server setting and command, and answers to common problems.

## Install

Get the Litescape app. It finds your Minecraft instances, installs the mod and its dependencies, or makes you a ready-to-play instance.

```sh
brew install --cask GA16-24/tap/litescape   # macOS and Linux
```

On Windows, run the `.exe` from the [releases page](https://github.com/GA16-24/homebrew-tap/releases) (`win-arm64` on ARM). Linux without Homebrew: grab the `.AppImage`, `.deb` or `.rpm` there.

The app reads the Minecraft Launcher, Prism, the Modrinth App and CurseForge. Click Install next to an instance, then start the game from it. Install pulls Fabric API, MaLiLib and Litematica if they're missing. It works on Fabric with Minecraft 1.21.1 to 26.3 and installs the jar built for that version. "Create Litescape instance" makes a launcher profile with everything in it; close the Minecraft Launcher first or it may overwrite the profile.

The app opens schematic files too: Litematica's `.litematic`, WorldEdit's `.schem` and the structure `.nbt` files that structure blocks, datapacks and Create save. Double-click one, pick Litescape under "Open With", or drop one or more files on any of the app's windows or its Dock icon, and the file opens in the viewer. The app only reads them; it never moves or changes your files.

The macOS build isn't notarized yet. The cask clears the quarantine flag. If you use the `.dmg`, allow it under System Settings → Privacy & Security.

### Without the app

One jar per Minecraft version, both sides. Drop it in `mods/` yourself.

| Where             | Needs                                                                                                                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Client            | Fabric Loader 0.20.1+, Fabric API, Litematica (and MaLiLib) or BuildPrint 0.1.46, this mod                                                                                                                      |
| Server (optional) | Fabric server with the [jar from Modrinth](https://modrinth.com/mod/litescape) and [Fabric API](https://modrinth.com/mod/fabric-api) in `mods/`. No Litematica needed. See [Server settings](#server-settings). |

There's one jar for each Litematica release line. Pick the one for your Minecraft version:

| Jar ends in | Minecraft              |
| ----------- | ---------------------- |
| `+1.21.1`   | 1.21.1                 |
| `+1.21.2`   | 1.21.2, 1.21.3         |
| `+1.21.4`   | 1.21.4                 |
| `+1.21.5`   | 1.21.5                 |
| `+1.21.6`   | 1.21.6, 1.21.7, 1.21.8 |
| `+1.21.9`   | 1.21.9, 1.21.10        |
| `+1.21.11`  | 1.21.11                |
| `+26.1`     | 26.1, 26.1.1, 26.1.2   |
| `+26.2`     | 26.2                   |
| `+26.3`     | 26.3                   |

The jars before 26.2 are about 20 MB, because they carry the shader compiler (LWJGL's shaderc and SPIRV-Cross) that newer Minecraft ships itself.

Without the server part, the client reads whatever chunks it has loaded and tells you how much of the area that covers.

## Farm test

Click **Test a farm** on the app's waiting screen, or use the app menu (<kbd>⌘⇧F</kbd>). The window lists the `.litematic`, `.schem` and `.nbt` files in each instance's `schematics` folder (where Create keeps its schematics too) and in WorldEdit's `config/worldedit/schematics`. **Open file…**, double-clicking a file or dropping one on the window adds any other. Pick one and the Farm test panel asks for:

- **AFK spot.** Click Choose in 3D, then the block you'd stand on. A stand-in player waits there so mobs spawn and despawn like they would around you. Leave it empty for farms that don't need you nearby. If something is in the way, the app marks it red and names it.
- **Levers and buttons.** Click Choose in 3D, then each one to use. The test pulls or presses each once, after the farm is built.
- **Containers to keep full.** For farms that need feeding, like a furnace array: click Choose in 3D, then the chests, barrels or hoppers to fill, and pick an item for each, such as raw iron or coal. Each pick gets a numbered label in the 3D view that matches its row. The test tops them up all the time.
- **Run for** 10 minutes, an hour or a day of game time, plus the dimension and biome to test in.

Press **Run test**. The first run downloads the server from Fabric and Mojang, and Fabric API from Modrinth, which takes a minute. After that, Litescape on that server pastes the farm into an empty world, pulls your levers and fast-forwards with `/tick sprint`. An hour of game time takes under a second for a simple farm and up to about 20 seconds for one full of mobs. You get what the farm's chests and hoppers collected, per hour, and the **server cost**: how many of the 50 milliseconds a tick may take the farm adds. With furnaces, smokers or blast furnaces in the build, you also see how many items they smelted per hour and how close that is to their top speed. If your server's ticks already take 45 ms, a farm that adds 6 will make it lag.

What it can't do yet: containers you don't keep full start empty, block data like a spawner's mob isn't copied, mobs and minecarts in the schematic are left out, and there's no terrain around the farm, so mob farm rates are a best case. The cost is measured on your computer, not your server's.

The app learns how blocks look from the mod, so start Minecraft 26.3 with Litescape once before using it.

## Test server

The farm test runs on it, and you can use it yourself: open **Test server** from the waiting screen or the app menu (<kbd>⌘⇧S</kbd>). It's a Fabric server with Litescape and Fabric API and an empty world, listening on `127.0.0.1` only, so nobody else can join. Join it at `localhost`. The window shows the server's tick time, ticks per second and memory, buttons for day, clear weather, `/tick sprint 1d` and freezing ticks, and a console for any other command. It runs Minecraft 26.3, the newest version the app has a jar for, and needs Java 25, which the app takes from your launcher once you've started Minecraft 26.3 there, or from `JAVA_HOME`. Open folder shows the world and `server.properties`. Quitting the app saves the world and stops the server.

## Shader packs

Open the Shaders tab or press <kbd>V</kbd>. Packs come from your Iris `shaderpacks` folder; with none, the tab downloads popular ones from Modrinth. Pack settings, profiles and sliders are all there. Time of day, weather and resolution are under Scene.

Tested: Complementary Reimagined and Unbound, BSL, MakeUp Ultra Fast, Sildur's Vibrant, Solas, Super Duper Vanilla, Bliss. Photon runs, but its sky comes out black.

The mod preprocesses a pack like Iris does, compiles it with glslang, converts it with SPIRV-Cross, and the page runs the pass chain in WebGL 2. A browser isn't a GPU, so: no compute or geometry shaders, terrain only (no entities, clouds or particles), biome is always plains, and LabPBR maps aren't loaded yet.

## Server settings

`config/litweb-server.properties` appears on first start.

| Key                     | Default    | Meaning                                                                                                |
| ----------------------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| `region-read`           | `ops`      | Who may read areas for the selection view (`ops`, `everyone`, `none`). Others use their loaded chunks. |
| `shared-progress`       | `everyone` | Who may request progress on shared schematics. Set `ops` if you worry about scouting.                  |
| `max-shared-per-player` | `20`       | How many schematics one player can share at once.                                                      |
| `terrain-capture`       | `ops`      | Who may include surroundings (`ops`, `everyone`, `none`). They can reveal ores and bases.              |
| `terrain-max-margin`    | `32`       | Max blocks of surroundings, up to 64.                                                                  |

Shares live in `<world>/litweb/`. Server reads only touch loaded chunks, so nobody can stall the server with a far-away selection.

## Privacy and security

The web server listens on `127.0.0.1` and rejects any `Host` or `Origin` that isn't the local page, so other websites and other computers can't read your world.

Phone and tablet access is the one exception. It stays off until you turn it on in Settings on the computer itself, and it's off again the next time Minecraft starts unless you choose to keep it on. While it's on:

- A second listener opens on your computer's local network address, like `192.168.1.20`, and nowhere else. It only answers devices with a private or link-local address that ask for that exact address.
- Every request needs the pairing code from the QR code. It's 256 random bits and changes each time you turn access on. After the scan the phone keeps it in a cookie that page scripts can't read. Ten wrong codes turn access off.
- A paired device sees what the viewer shows on your computer: your selection, placements and the schematics shared with you, their build progress, materials, chest contents and sign text, what's in your inventory, your player name, the servers you've joined with their addresses, and who's online. It can't share or unshare, answer share requests, load into Litematica, edit notes, access or substitutes, or touch shader packs or settings. The mod refuses those requests itself; the page also hides the buttons.
- It's plain HTTP, so it isn't encrypted. Anyone on the same network who can capture traffic, such as on café, school or other shared Wi-Fi, can read the pairing code and see what the phone sees until you turn access off. Turn it on only on a network you trust. Anyone who sees the QR code can pair too.
- Turning it off in Settings closes the listener at once. Your computer may ask whether Java can accept incoming connections; allow it on private networks.

The server switcher keeps copies of what you opened in `~/.litescape/<your player UUID>/`. Other accounts on the computer can't see them. A copy is deleted once it's unshared or you lose access and you next visit that server. Removing someone's access doesn't un-download what they already have.

An exported web page holds the build's blocks, its name, what its containers hold, the viewer's code and the block textures the build uses, taken from the resource pack you view it with. Those textures are Minecraft's or the pack's own PNG files, so send the file to friends, not to a public download page, and respect your resource pack's license. It has no world coordinates (positions count from the build's corner), no player names, UUIDs or skins, no contributors, no schematic author, no server name or address, and not the land captured around the build. Items in containers are named after their kind, since a custom name can be one a player typed, and sign text stays out for the same reason. Entities go in as their kind and the ids of the items they hold, never their names or UUIDs; the viewer, the phone view and shared schematics get the same. World coordinates and designer notes go in only if you switch them on in the export dialog, which lists what the file contains before you save it.

The Shaders tab asks Modrinth for icons and download counts, and downloads the pack you pick. The desktop app asks GitHub for its newest release when it opens, at most once a day, so it can tell you an update is out. It never downloads the update itself. Notifications are made on your computer from what the page already has, and shown by your browser or operating system. Nothing else leaves your computer.

## Limits

- Views max out at 16,777,216 blocks (256×256×256). World reads max out at 4,194,304 because they run on the game thread, so big schematics get small margins.
- The app opens Litematica `.litematic`, WorldEdit/Sponge `.schem` (Sponge versions 2 and 3) and structure `.nbt` files up to 256 MB. A structure with several palettes, like a shipwreck's variants, shows the first. A structure lists each of its blocks, so it tops out at about 10 million listed blocks, air included when the structure block saved it. Old MCEdit `.schematic` files with numeric block ids don't open.
- Bells, conduits, decorated pots and a few other blocks the game draws with its own renderers show as outline boxes. Banners show their base color without patterns. Signs show their front text only, and not with a shader pack or in the desktop app's file viewer.
- Entities aren't drawn while a shader pack is on, and armor stands show without their armor.
- Biome tint is sampled once at the center.
- The selection view refreshes when the selection changes or on <kbd>R</kbd>, not on edits inside it.

## Development

```sh
./gradlew build                       # one mod jar per Minecraft version in build/libs/
./gradlew :26.3:runClientGameTest     # boots the real client and tests the whole thing
./gradlew productionTest -Ptest_minecraft=1.21.7  # the release jar in a real client on 1.21.7, plus a server boot
node web-dev/serve.mjs                # web app on :8194 from the game test's fixtures
./gradlew :26.3:shaderDev -Ppacks=<folder>  # shader API on :8195 without Minecraft
node web-dev/expr.test.mjs            # custom-uniform expression tests
node web-dev/ui-tokens.test.mjs       # colors, font sizes and radii stay on the tokens
cd desktop && npm ci && npm start     # desktop app (run ./gradlew build first)
node --test desktop/*.test.mjs
```

A desktop app run from source keeps its instance folders, opened schematics and test server in its own `Litescape Dev` app data folder (`~/Library/Application Support/Litescape Dev` on macOS), so it never touches the installed app's. `npm start -- --user-data-dir=<dir>` uses `<dir>` instead.

`/dev?mode=offline|noworld|empty|full` switches the dev page between states. `PROBLEMS=40 node web-dev/serve.mjs` turns 40 placed blocks into problems, and `/dev?fix=3` fixes the third one, for checking the problem walk. The web app is plain ES modules with vendored three.js r170. No build step.

To release the desktop app, bump `version` in `desktop/package.json`, merge, and push a `desktop-v<version>` tag. See [CONTRIBUTING.md](CONTRIBUTING.md) for the rest.

## Thanks

[T3 Code](https://github.com/pingdotgg/t3code) was the reference for the viewer's look, themes and command palette. We copied their homework and they know it.

</details>
