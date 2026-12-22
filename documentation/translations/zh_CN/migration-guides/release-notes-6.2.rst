.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

.. |yocto-codename| replace:: garburn
.. |yocto-ver| replace:: 6.2
.. 注意：下方锚点不能使用替换变量，应使用上方 |yocto-ver| 的值。

|yocto-ver| (|yocto-codename|) 发布说明
================================================

本文列出 Yocto Project |yocto-ver| （代号“ |yocto-codename| ”）的新功能与增强。
不兼容变更和迁移方法见 :doc:`/migration-guides/migration-6.2`。

|yocto-ver| 的新功能与增强
------------------------------------------

-  Linux 内核 XXX、gcc XXX、glibc XXX、LLVM XXX，以及超过 XXX 个其他配方升级。

..
   来源：meta/lib/oe/sanity.py:check_sanity_everybuild

-  主机最低 Python 版本为 XXX。

-  内核相关变更：

-  新核心配方：

-  新核心类：

-  新变量：

-  :term:`OpenEmbedded-Core (OE-Core)` 库变更：

-  全局配置变更：

-  BitBake 变更：

-  SPDX 相关变更：

-  :ref:`ref-classes-sbom-cve-check` 相关变更：

-  打包变更：

-  QEMU / ``runqemu`` 变更：

-  文档变更：

-  Go 变更：

-  测试相关变更：

-  实用脚本变更：

-  Clang/LLVM 相关变更：

-  Patchtest 相关变更：

-  :ref:`ref-classes-insane` / :ref:`ref-classes-sanity` 相关变更：

-  安全变更：

-  :ref:`ref-classes-sbom-cve-check` 相关变更：

-  各配方新增 :term:`PACKAGECONFIG` 选项：

-  systemd 相关变更：

-  U-Boot 相关变更：

-  Busybox 相关变更：

-  ``initramfs-framework`` 相关变更：

-  其他变更：

|yocto-ver| 的已知问题
---------------------------

无。

|yocto-ver| 的配方许可证变更
-------------------------------------

..
   遍历 OE-Core 上的提交，按 License-Update: 过滤：
   git log -U0 --patch --grep "License-Update:" yocto-6.1..origin/master

配方设置的 :term:`LICENSE` 值有以下变化：

.. list-table::
   :widths: 20 40 40
   :header-rows: 1

   * - 配方
     - 原值
     - 新值
   * - recipe
     - previous
     - new

|yocto-ver| 的安全修复
-----------------------------

..
   由 documentation/tools/gen-cve-release-notes 生成
   数据来自 https://git.yoctoproject.org/yocto-metrics/plain/cve-check

以下 CVE 已修复：

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - 配方
     - CVE IDs
   * - recipe
     - cve

|yocto-ver| 的配方升级
------------------------------

..
   由 https://layers.openembedded.org/layerindex/branch_comparison 生成
   选择“rST”输出

以下配方已升级：

.. list-table::
   :widths: 20 40 40
   :header-rows: 1

   * - 配方
     - 先前版本
     - 新版本
   * - recipe
     - previous
     - new

|yocto-ver| 的贡献者
---------------------------

..
   列表通过以下 shell 片段获得：

      authors=""
      for repo in openembedded-core yocto-docs bitbake meta-yocto; do
         authors="${authors}\n$(git --no-pager -C $repo log --format="-  %an" yocto-6.1..origin/master)"
      done
      echo $authors | sort | uniq

   已去除电子邮件地址和重复项。

感谢以下为本次发布做出贡献的人员：

Yocto-|yocto-ver| 的仓库与下载
----------------------------------------------
