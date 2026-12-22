.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

Yocto-6.1.1 (Blacksail) 发布说明
-----------------------------------------

Yocto-6.1.1 中的安全修复
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  alsa-lib: 修复 :cve_nist:`2026-90781`
-  bind: 修复 :cve_nist:`2026-19630`, :cve_nist:`2026-94300`, :cve_nist:`2026-96888` 和
   :cve_nist:`2026-97313`
-  bison: 修复 :cve_nist:`2026-56390`
-  boost: 修复 :cve_nist:`2023-34399`
-  cups: 修复 :cve_nist:`2025-55480`, :cve_nist:`2026-61702`, :cve_nist:`2026-87875`,
   :cve_nist:`2026-87876`, :cve_nist:`2026-55453`, :cve_nist:`2026-55467` 和
   :cve_nist:`2026-105326`
-  curl: 修复 :cve_nist:`2026-92388` 和 :cve_nist:`2026-92389`
-  expat: 修复 :cve_nist:`2026-77214` 和 :cve_nist:`2026-102633`
-  gcc: 修复 :cve_nist:`2026-102010`
-  glibc: 修复 :cve_nist:`2026-8674`, :cve_nist:`2026-18374`, :cve_nist:`2026-86805`,
   :cve_nist:`2026-89092`, :cve_nist:`2026-95818` 和 :cve_nist:`2026-97399`
-  go: 修复 :cve_nist:`2026-56857`, :cve_nist:`2026-56866`, :cve_nist:`2026-78659`,
   :cve_nist:`2026-78660`, :cve_nist:`2026-78663`, :cve_nist:`2026-78667`, :cve_nist:`2026-78669`,
   :cve_nist:`2026-94439`, :cve_nist:`2026-94440`, :cve_nist:`2026-94444`, :cve_nist:`2026-94447`,
   :cve_nist:`2026-94448`, :cve_nist:`2026-97030`, :cve_nist:`2026-97031`, :cve_nist:`2026-97032`
   和 :cve_nist:`2026-111943`
-  libpng: 修复 :cve_nist:`2026-46675`
-  nasm: 修复 :cve_nist:`2026-6067`
-  openssh: 修复 :cve_nist:`2026-123158`
-  popt: 修复 :cve_nist:`2026-18739` 和 :cve_nist:`2026-18743`
-  python3-mako: 修复 :cve_nist:`2026-102991`
-  python3: 修复 :cve_nist:`2026-114583` 和 :cve_nist:`2026-115557`

Yocto-6.1.1 中的修复
~~~~~~~~~~~~~~~~~~~~

bitbake
-------
-  server/process: 修复关闭期间锁所有者前缀检查。

oecore
------
-  README: 将 blacksail 主题前缀添加到 git-send-email 建议中。
-  archiver.bbclass: 修复致命消息中的格式字符串参数不匹配。
-  b4-config: 为 blacksail 添加发送前缀。
-  barebox: 继承 upstream-stable-release-point。
-  bind: 升级到 9.20.30。
-  bluez5: 修复 obexd/pbap 中 u128_to_string 跳过 data[4] 的问题。
-  build-appliance-image: 更新到 blacksail 最新修订版。
-  ca-certificates: 禁用已泄露的 CA 证书。
-  cups: 升级到 2.4.20。
-  devtool: ide-sdk: 在 CMake kits 中遵循 XDG_DATA_HOME。
-  elfutils: 修复 DWARF5 编译单元的处理。
-  erofs-utils: 使不同 :term:`BUILD_ARCH` 下可复现。
-  glibc: 稳定 2.44 分支更新到 34106fee69。
-  go: 当 cpu.max 不可用时跳过 internal/cgrouptest。
-  go: 升级到 1.27.3。
-  gstreamer1.0-plugins-bad: 使用 gtk+3 依赖名称。
-  insane: 修复 unimplemented-ptest 错误处理。
-  kea: 升级到 3.2.1。
-  kernel-fit-image: 将 FIT_LOADABLE_* 变量添加到 do_compile 的 vardeps。
-  lib/oe/recipeutils: 对 :term:`UPSTREAM_CHECK_COMMITS` 配方遵循 stable_upgrade。
-  libfyaml: 在配置时检测是否需要 libatomic。
-  libfyaml: 在缺少 64 位原子操作的目标上链接 libatomic。
-  libical: 升级到 4.0.7。
-  libpcre2: 删除 testoutput3C 文件。
-  libpcre2: 升级到 10.49。
-  libpcre2-ptest: 为 locale 变体添加 testoutput3C。
-  libpng: 升级到 1.6.59。
-  linux-yocto/6.18: aufs: 刷新到上游 aufs6.18。
-  linux-yocto/6.18: 更新到 v6.18.59。
-  linux-yocto/7.2: aufs: 刷新到上游 aufs7.2。
-  linux-yocto/7.2: 更新到 v7.2.13。
-  linux-yocto/7.2: yaffs2: 回移植上游修复并恢复重新挂载处理。
-  lttng-tools: 当内核测试被禁用时跳过内核用例。
-  oe-selftest: devtool: 不要将 ide-sdk 测试套件添加到用户的 CMake kits。
-  oe-selftest: devtool: 握手超时时重试 lldb 批处理。
-  oe.patch: 修复 commitIgnored 中的 Git note 身份。
-  oe/reproducible: 从任务哈希中排除 __CACHED_SOURCE_DATE_EPOCH。
-  opensbi: 修复使用 clang 23 的构建。
-  opkg: 从目标 CPU 获取默认架构。
-  opkg: 更新已合并补丁的 Upstream-Status。
-  packagegroup-core-tools-testapps: 对 rv32 忽略 gst-examples。
-  perlcross: 升级 1.6.4 -> 1.6.5。
-  perlcross: 删除冗余的 LDFLAGS-when-linking-libperl 补丁。
-  piglit: 修复与 glibc 2.43+ 和 clang 的构建。
-  piglit: 修复使用 Python 3.14.9 的构建。
-  populate_sdk_ext: 修复 SDK 中的 locale 错误处理。
-  pseudo: 升级到 1.9.12+git (e627b0dcb6...)。
-  python3: 修复构建架构可复现性问题。
-  python3: ptest: 跳过不稳定的 test_shutdown_no_wait_max_tasks_gh119592。
-  python3: 在 musl 上跳过 test.test_readline.TestHistoryManipulation。
-  python3: 升级到 3.14.10。
-  python3-babel: 将 python3-zoneinfo 添加到 :term:`RDEPENDS`。
-  python3-certifi: 升级到 2026.10.19。
-  python3-click: 为 shlex 依赖 python3-shell。
-  python3-hypothesis: 升级到 6.168.3。
-  python3-mako: 升级到 1.4.3。
-  python3-numpy: 在 riscv64 上为 ceil/floor/trunc 调用 libm。
-  python3-pip: 升级到 26.2.2。
-  python3-pyelftools: 添加缺失的运行时依赖。
-  python3-pytz: 升级到 2026.4。
-  python3-sphinx: 将 python3-compile 添加到 :term:`RDEPENDS`。
-  python3-sphinxcontrib-applehelp: 添加缺失的运行时依赖。
-  python3targetconfig: 不要将当前目录添加到 PYTHONPATH。
-  recipes-support/gnutls: 为 RISCV64 禁用慢速测试。
-  rust-common: 对 riscv32 musl 使用 64 位 time_t 的 libc 布局。
-  scripts/install-buildtools: 将默认值更新为 6.1。
-  spdx_common: 修复使用 externalsrc 时的源码收录问题。
-  sqlite3: 修复使用 readline/editline 时主机包含路径泄漏。
-  sstatesig: 原子写入 locked-sigs.inc。
-  strace: 在 riscv64 上跳过 qual_fault-syscall.test。
-  stress-ng: 继承 pkgconfig。
-  systemd: 为 udev 添加 iproute2-devlink 运行时依赖。
-  systemd: 为 udev 创建 clock 组。
-  systemd: 合并来自 /etc/group 和 nss-systemd 的组成员。
-  tcl, tcl8: 在 SKIPPED_TESTS 中设置特定 override 的 ptest 跳过项。
-  tcl, tcl8: 在 RISC-V 上跳过 binary-40.3。
-  tcl: 跳过对时序敏感的 clock 测试。
-  tzdata/tzcode-native: 升级到 2026e。
-  util-linux: 将 flock 测试补丁的 Upstream-Status 更新为 Backport。

meta-yocto
----------
-  修复 :term:`LICENSE` 文件和许可。
-  poky.conf: 为 6.1.1 发布提升版本。
-  yocto-bsps: 更新到 v6.18.59。
-  yocto-bsps: 更新到 v7.2.13。

yocto-docs
----------
-  AGENTS.md: 添加文件。
-  AGENTS.md: 为 agent 提供项目约定与规范说明。
-  contributor-guide: 采用新的 AI 辅助贡献政策。
-  dev-manual/devtool: 为 ide-sdk 工作流和架构添加图表。
-  dev-manual/devtool: 将添加/修改/升级流程图转换为 Mermaid。
-  dev-manual/devtool: 修复非补丁本地文件处理文档。
-  dev-manual/devtool: 根据近期功能更新 devtool ide-sdk 章节。
-  dev-manual: 更正 oe-core wic 文件的目录名。
-  dev-manual: 缩进列表续行以使代码块结束。
-  dev-manual: 更新预发布配方章节，移除对 “irssi” 的引用。
-  dev-manual: 更新构建系统建议。
-  docs-wide: 将使用 Nimbus Roman 的图表转换为使用 Nimbus Sans。
-  docs-wide: 建议至少 16 个 CPU 核心。
-  governance: 添加项目历史和领导层章节的开头。
-  migration-guide: 添加 5.0.21 和 6.0.4 的发布说明。
-  migration-guides/release-notes-6.1.rst: 添加最新变更。
-  migration-guides/release-notes-6.1.rst: 添加配方升级。
-  migration-guides/release-notes-6.1.rst: 更新贡献者。
-  migration-guides/release-notes-6.1.rst: 新增 CVE 修复。
-  ref-manual/faq: 新增关于补丁合并邮件的条目。
-  ref-manual/faq: 新增关于 GitHub 拉取请求的条目。
-  ref-manual/release-process.rst: 新增文字图例。
-  ref-manual/svg/releases.svg: 更新图表。
-  ref-manual: 移除作为 wic kickstart 命令的 “partition”。
-  release-notes-6.1: 更新下载章节。
-  standards.md: 建议使用 Nimbus Sans 而非 Nimbus Roman。
-  standards.md: 更新我们对警告提示的推荐用法。
-  theme_overrides.css: 重做警告提示颜色。

Yocto-6.1.1 中的已知问题
~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  无。

Yocto-6.1.1 的贡献者
~~~~~~~~~~~~~~~~~~~~~~~~~~~


感谢以下人员为本版本做出贡献：

-  Adarsh Jagadish Kamini
-  Adrian Freihofer
-  Ankur Tyagi
-  Antonin Godard
-  Bhavikkumar Girishbhai Ronvelia
-  Bruce Ashfield
-  Daniel Turull
-  Darsh Kelaiya
-  Francesco Valla
-  Frieder Schrempf
-  Hemanth Kumar M D
-  Jaipaul Cheernam
-  Jinwang Li
-  João Marcos Costa
-  Khem Raj
-  Kris Gavvala
-  Lee Chee Yang
-  Luca Boccassi
-  Lucas Stach
-  Martin Hundebøll
-  Mathieu Dubois-Briand
-  Maxin John
-  OOHehir
-  Owen O'Hehir
-  Paul Barker
-  Peter Kjellerstedt
-  Peter Marko
-  Pratik Farkase
-  Reda Maher
-  Ricardo Salveti
-  Richard Purdie
-  Robert P. J. Day
-  Ross Burton
-  Roy Cohen
-  Shantanu Majumdar
-  Sunil Dora
-  Theo Gaige (Schneider Electric)
-  Trevor Woerner
-  Yoann Congal
-  Yogita Urade

Yocto-6.1.1 的仓库与下载
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

yocto-docs

-  仓库位置: :yocto_git:`/yocto-docs`
-  分支: :yocto_git:`blacksail </yocto-docs/log/?h=blacksail>`
-  标签:  :yocto_git:`yocto-6.1.1 </yocto-docs/log/?h=yocto-6.1.1>`
-  Git 修订版本: :yocto_git:`28a708ecb3c2ce1669094f9f4c1bdcbc28438bcc </yocto-docs/commit/?id=28a708ecb3c2ce1669094f9f4c1bdcbc28438bcc>`
-  发布产物: yocto-docs-28a708ecb3c2ce1669094f9f4c1bdcbc28438bcc
-  SHA 校验值: 193cdf17390a86e2fa958a30ad7c22b76d7106a1c7c71d0896b0de4ff797903b
-  下载地址:
   https://downloads.yoctoproject.org/releases/yocto/yocto-6.1.1/yocto-docs-28a708ecb3c2ce1669094f9f4c1bdcbc28438bcc.tar.bz2
   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.1.1/yocto-docs-28a708ecb3c2ce1669094f9f4c1bdcbc28438bcc.tar.bz2

openembedded-core

-  仓库位置: :oe_git:`/openembedded-core`
-  分支: :oe_git:`blacksail </openembedded-core/log/?h=blacksail>`
-  标签:  :oe_git:`yocto-6.1.1 </openembedded-core/log/?h=yocto-6.1.1>`
-  Git 修订版本: :oe_git:`5b458838c126051c884c8cb5225c7265d1483ea6 </openembedded-core/commit/?id=5b458838c126051c884c8cb5225c7265d1483ea6>`
-  发布产物: oecore-5b458838c126051c884c8cb5225c7265d1483ea6
-  SHA 校验值: 2a0337e5cf600797a13a0c65fdac60fba13f3ac4079b638505b7e7669033fb3a
-  下载地址:
   https://downloads.yoctoproject.org/releases/yocto/yocto-6.1.1/oecore-5b458838c126051c884c8cb5225c7265d1483ea6.tar.bz2
   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.1.1/oecore-5b458838c126051c884c8cb5225c7265d1483ea6.tar.bz2

meta-yocto

-  仓库位置: :yocto_git:`/meta-yocto`
-  分支: :yocto_git:`blacksail </meta-yocto/log/?h=blacksail>`
-  标签:  :yocto_git:`yocto-6.1.1 </meta-yocto/log/?h=yocto-6.1.1>`
-  Git 修订版本: :yocto_git:`c5b4882e75c926e44e141efcdb7e3f75945389ab </meta-yocto/commit/?id=c5b4882e75c926e44e141efcdb7e3f75945389ab>`
-  发布产物: meta-yocto-c5b4882e75c926e44e141efcdb7e3f75945389ab
-  SHA 校验值: dfdd94054c4163fcdffe1fd039c3a1209ce513321f3be947373d547b4266e591
-  下载地址:
   https://downloads.yoctoproject.org/releases/yocto/yocto-6.1.1/meta-yocto-c5b4882e75c926e44e141efcdb7e3f75945389ab.tar.bz2
   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.1.1/meta-yocto-c5b4882e75c926e44e141efcdb7e3f75945389ab.tar.bz2

bitbake

-  仓库位置: :oe_git:`/bitbake`
-  分支: :oe_git:`2.20 </bitbake/log/?h=2.20>`
-  标签:  :oe_git:`yocto-6.1.1 </bitbake/log/?h=yocto-6.1.1>`
-  Git 修订版本: :oe_git:`7f7ae8cd58993a389adbd130b07ea5de8415d2f9 </bitbake/commit/?id=7f7ae8cd58993a389adbd130b07ea5de8415d2f9>`
-  发布产物: bitbake-7f7ae8cd58993a389adbd130b07ea5de8415d2f9
-  SHA 校验值: d750c26845ced45de63226192302d18d97f27028cefbe1a59b0c62b8088cc531
-  下载地址:
   https://downloads.yoctoproject.org/releases/yocto/yocto-6.1.1/bitbake-7f7ae8cd58993a389adbd130b07ea5de8415d2f9.tar.bz2
   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.1.1/bitbake-7f7ae8cd58993a389adbd130b07ea5de8415d2f9.tar.bz2

