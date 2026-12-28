# Switch 本地多档案实现与验证记录

## 基线

- 仓库：`reference/wiliwili`，工作分支 `yoga`。
- 基线 commit：`88e5876bea9502d06f46a8656e3530684d3aaf7d`（v1.6.0）。
- 未合并上游 #710；本补丁直接在 v1.6.0 上加入更宽容的解析。动态 UP 列表 `mid` 接受字符串及数字；缺失的可选字段取默认值；单条损坏数据被跳过。

## 布局与启动

```text
config/wiliwili/
  profiles.json                      # id（nx-<Switch账户UID> 或旧版 id）、displayName、uid、loginName、customName、lastUsed
  profiles/<id>/wiliwili_config.json # 整份账号配置
  font.ttf, icon.ttf, emoji.ttf, danmaku.ttf, theme/, gamecontrollerdb.txt ...
```

`bootstrap()` 只初始化进程资源、共享主题/字体路径及档案索引，不加载 Cookie。创建框架窗口后，**应用内不再显示任何选择页**：直接用 Switch 启动时选定的系统账户（`accountGetPreselectedUser`，回退 `accountGetLastOpenedUser`）自动定位/创建其 `nx-<UID>` 本地档案，加载该档案的完整配置、应用窗口后设置，再调用一次 `BILI::init`。此后所有 `save()` 写入选定档案。登录、刷新令牌和登出沿用原调用链；登出清当前档案 Cookie、refreshToken 和该档案记录的登录身份。

应用内没有账户/档案选择界面；档案显示名仍来自 Switch 账户昵称，Bilibili 登录身份保存在该档案的 `loginName/uid` 字段；登录不会再把本地档案改名为 Bilibili 用户名。账户决定“由谁游玩”，Bilibili 账号、历史与设置由每个账户对应的档案配置文件区分。首次运行若存在根目录的旧 `wiliwili_config.json`，将其按字节复制到 `profiles/default/wiliwili_config.json`，写入索引。旧文件保留作迁移备份。共享资源始终留在根目录。若索引损坏，启动失败并保留磁盘文件，避免覆盖已有档案。桌面/模拟器没有 Switch 账户服务时回退到上次/首个本地档案直接进入。

## 使用

每次启动都直接进入 Switch 系统选中/最近打开账户对应的档案，不再显示应用内选定账户或档案的选择页。每个 Switch 账户在本软件中自动对应唯一一个本地档案，首次进入自动创建；`ProfileActivity` 文件已删除，应用内没有新建/重命名/删除档案入口，“设置 → 工具 → 新建档案”也已移除。新建的账户档案只复制 `client`、`device` 标识，不复制 Cookie、登录身份、设置和历史。进入后，在“我的”扫码登录该账户档案自己的 Bilibili 账号。切换账户需退出并重新从对应 Switch 账户启动应用。

部署目标：`sdmc:/switch/wiliwili.nro`。配置位于 `sdmc:/config/wiliwili/`。

## 验证记录（2026-12-28）

- `git rev-parse HEAD`：`88e5876bea9502d06f46a8656e3530684d3aaf7d`。
- `git diff --check`：通过。
- Python 解析 `resources/i18n/*/wiliwili.json`：7 个文件均有效。设置页 XML 在补充 Borealis 命名空间后通过结构解析。
- `tests/dynamic_up_parser.cpp`：在 WSL 用 `/usr/bin/g++` 编译并运行，通过数字/字符串 `mid`、缺失可选字段及单条坏数据用例。
- 当前 PowerShell 无 Switch 工具链且 Git/MSYS 子模块命令报 `NtCreateDirectoryObject(...): 0xC0000022`。DSH 的构建缓存显示工具链实际位于 WSL `/opt/devkitpro`。获准访问 WSL 后，已初始化 wiliwili 顶层子模块。
- WSL devkitA64、CMake、deko3d libmpv 构建 `wiliwili.nro` 成功。产物：`cmake-build-switch/wiliwili.nro`；35,411,475 字节；SHA256 `583EBC79255FA7F51B475770CD88EB71CF06D7723DC37EBE5FD1FE3A424DA9D8`。OpenGL 配置与已安装的 deko3d libmpv 链接冲突，最终使用 `-DUSE_DEKO3D=ON`。
- 未接入 Eden 或 Switch。动态 UP 列表可见/可点击、双账号隔离、迁移及界面回归均未进行运行时验证；不能视作验收通过。

### “谁来游玩”启动页改动后的构建（2026-12-28 21:37）

- 改动：无论档案数量都在启动时显示选择页；主标题改为“Who's playing?”/“谁来游玩”；档案按钮显示“本地档案名 · 已登录/未登录（登录名）”；`loginName` 作为索引字段保存，登录不再改写本地档案名；旧索引中曾自动写成用户名的非自定义名称会迁移为登录名，本地名称回到默认名。
- 重新构建 `wiliwili.nro` 成功：**35,412,947 字节**，SHA-256 `E2FB010FB62EEEFD42EE3948437D1EAEFF31F2CE1921CB18D1B8F38285C33012`。
- 7 个 i18n JSON 均通过解析检查；`git diff --check`（wiliwili/resources/docs）通过。
- 已通过 MTP 部署最终构建到 Switch SD 为 **`wiliwili-1.6.0-profile-20261228-r2.nro`**（35,412,947 字节），保留原有 `wiliwili.nro` 未覆盖；同为中间构建的 `wiliwili-1.6.0-profile-20261228.nro` 也保留在 SD 上，可忽略或手动清理。
- 仍未在 Eden 或 Switch 上运行验证选择页交互、单档案进入、登录隔离与重启后的高亮。

### Switch 系统账户自动映射（2026-12-28 22:00 最终调整）

- 新增 `wiliwili/include/utils/switch_accounts.hpp`、`wiliwili/source/utils/switch_accounts.cpp`：用 libnx 读取 Switch 本地账户（最多 8 个）与昵称，首选账户取启动预选或最近打开用户；桌面/无账户服务时返回空。
- 账户档案 ID 与 KazumiNX 共用 `nx-<32位十六进制 UID>` 规则；`ProgramConfig::selectSystemProfile(id, nickname)` 首次进入时自动创建空档案（只复用 `client`/`device` 标识，不复制 Cookie、登录、设置、历史），随后调用既有 `selectProfile` 一次加载并 `BILI::init`。
- 应用内选档界面已按要求删除：`ProfileActivity` 的 hpp/cpp 文件、`main.cpp` 引用和启动调用均已移除；设置页的 `tools/new_profile` 入口及绑定/XML 节点也已移除。启动时直接用 Switch 预选账户（回退最近打开账户）调用 `selectSystemProfile` 并进入对应档案，不再出现任何内部账户/档案列表。
- 旧版多档案迁移：`ProgramConfig::migrateLegacyProfilesToSystemAccounts()` 按昵称唯一匹配移动旧档案到 `nx-` 账户；只有一个旧档案时迁移到首选/唯一账户；不唯一匹配的旧档案保留但不再显示。单档案旧路径 `default` 与 `wiliwili_config.json` 迁移逻辑仍保留作回退/备份。
- i18n 7 个语言文件更新标题、账户提示、首次进入自动建档等键，JSON 解析通过。
- 最终本地构建（版本 **1.7.0**，含重启登录多轮修复）：`cmake-build-switch/wiliwili.nro` **35,413,571 字节**，SHA-256 `cbbb3e28837305b1a634303f7242e506392c9d5601a4048c8d0f2d6c1e58818b`；NACP 版本 `1.7.0`；`git diff --check`（wiliwili/resources/docs）通过。
- 本次部署尝试时 Switch 未连接 MTP，新包尚未写入 SD；之前部署的 `wiliwili-1.6.0-profile-20261228-r2.nro` 仍为旧构建。
- 仍未在 Eden 或 Switch 上运行验证系统账户列表读取、选择、自动建档、旧档案迁移和多账户登录隔离。

### 修复重启后要求重新登录（2026-12-28 22:17）

- 根因：`ProgramConfig::discoverProfiles()` 读取 `profiles.json` 时只允许 `a-z0-9_`，而 Switch 账户档案 ID 为 `nx-<32位Hex>`，包含 `-`。重启时已有 `nx-...` 条目被当成非法 ID 丢弃，随后 `selectSystemProfile()` 找不到档案就用空配置覆盖原 `profiles/<nx-id>/wiliwili_config.json`，导致 Cookie/refreshToken 丢失而要求重新登录；KazumiNX 的校验允许 `-`，所以没有该问题。
- 修复：抽出 `wiliwili::isValidProfileId()`，允许 `A-Za-z0-9_-`、长度 1–64、拒绝 `.`/`..`，`discoverProfiles()` 和 `selectSystemProfile()` 共用；新增 `tests/profile_id_validation.cpp`，主机 g++ 编译运行通过（`PROFILE_ID_TEST_PASS`）。
- 修复后重新构建 1.7.0：`cmake-build-switch/wiliwili.nro` 35,413,571 字节，SHA-256 `c14e07db6a7e013a1e405b811f78aadfabcce2c8bbbdcfc341a96287889b9180`；NACP 仍为 `1.7.0`。
- 说明：若 SD 上已有一次被空档案覆盖的 `nx-.../wiliwili_config.json`，安装修复包后还需重新登录一次，之后重启会保留登录；其他旧建档数据未被该 bug 删除。

### 二次修复：profiles.json 无法覆盖写入（2026-12-28 22:24）

- 用户复测仍要求重新登录。复查发现 `saveProfiles()` 使用 `std::rename(temporary, profiles.json)` 直接覆盖旧索引，没有像 Windows 那样先删除目标；Switch FAT 上覆盖重命名可能失败，导致 `profiles.json` 停留在旧的 `default` 条目，`nx-...` 档案仍会在重启时被判定不存在并被空配置覆盖。
- 修复：所有平台先 `std::remove(profiles.json)` 再重命名；若重命名仍失败，则从临时文件直接截断回写索引，并记录 warning。另加诊断日志（不输出令牌/Cookie 内容）：`Creating local profile...`、`Selecting local profile id=... existed=...`、`Load config from: ... cookies=N login=0/1`、`Write config to: ... cookies=N login=0/1`、`Local profile config missing`、`profiles.json replaced by direct write after rename failed`。
- 再次构建：`cmake-build-switch/wiliwili.nro` 35,413,571 字节，SHA-256 `144e39cb611dcea69408b34fa3ae865eca8d5c6edab15d0a3781f81dab3ea070`；`PROFILE_ID_TEST_PASS` 再次通过。
- 仍未连接 Switch MTP，修复包尚未部署；若实机仍复现，请用该包启动一次、退出后抓取 `wiliwili` 日志中上述关键行，即可判断是索引未写入还是 config 未加载。

### 三轮加固：把登录丢失的所有已知路径封死（2026-12-28 22:29）

- 配置与索引写入统一改为 `replaceFileKeepingBackup()`：先读旧文件并备份到 `.bak`，写 `.tmp`，尝试覆盖 rename；失败则删除旧文件后 rename；仍失败则直接截断回写；任何一步失败都保留/恢复旧文件，避免 `wiliwili_config.json` 或 `profiles.json` 被截成空文件。
- `ProgramConfig::load()` 现在先读主配置，解析失败或缺失时自动读取 `wiliwili_config.json.bak`；只有成功解析才替换内存登录态。
- `discoverProfiles()` 在索引缺失/损坏时扫描 `profiles/` 下所有合法目录（含 `nx-...`）并重建索引，不再因为 `profiles.json` 丢失而让有效档案“查无此人”。
- `selectSystemProfile()` 在索引里找不到条目时，如果 `profiles/<id>/wiliwili_config.json` 已存在，只补索引条目，绝不写空配置覆盖；只有配置确实不存在才新建空档案。
- `BilibiliClient::init()` 初始化前清空 `HTTP::COOKIES`，避免重复 init 把旧 Cookie 与新 Cookie 叠加；Cookie 编码函数与登录成功时保持同一实现。
- 两个软件启动时先读 `accountGetPreselectedUser`（回退最近打开账户），再枚举账户列表，避免其他账号服务初始化消耗掉启动预选用户。
- 复核结论：KazumiNX 保存逻辑使用 `writeTextFileAtomic` + 校验，不依赖 uid 字符串当路径以外的索引过滤；本次仅同步调整了“先读预选账户”顺序并重新构建。

部署时将上述 NRO 复制到 SD 路径，并按任务验收清单进行 Eden 或真机验证。

## 已知限制

- 档案以整份配置为单位，设置与搜索历史不跨档案共享。
- 不支持运行时切换。
- 已打开窗口后才应用桌面档案设置；窗口尺寸可更新，历史窗口位置与桌面键位图标字体仍需运行时回归验证。
- 当前仓库中的 borealis 在初始化时缓存语言，无法在选择档案后切换其语言；档案语言设置尚未达到验收要求。
- 根目录旧配置作为备份保留，后续写入只发生在档案目录。
