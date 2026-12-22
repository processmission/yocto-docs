.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

.. |yocto-codename| replace:: garburn
.. |yocto-ver| replace:: 6.2
.. 注意：下方的锚点 id 不能包含替换，因此请用上方 |yocto-ver| 的值替换它们。

|yocto-ver| (|yocto-codename|) 迁移说明
**************************************************

本节提供从上一版本迁移到 Yocto Project |yocto-ver| 版本（代号“|yocto-codename|”）的迁移信息。
有关新功能和增强功能的列表，请参阅
:doc:`/migration-guides/release-notes-6.2` 一节。

支持的内核版本
-------------------------

本版本中 :term:`OLDEST_KERNEL` 设置为 5.15，这意味着默认情况下不支持更旧的内核。
详细参阅 :ref:`4.3 迁移说明 <migration-4.3-supported-kernel-versions>`。

支持的发行版
-----------------------

与之前的版本相比，BitBake 现在支持在以下新的 GNU/Linux 发行版上运行：

-  XXX

参阅 :ref:`支持所有的发行版本 <system-requirements-supported-distros>`。

新的层配置文件格式
-----------------------------------

在 |yocto-codename| 中，:term:`layer` 配置文件采用了新格式，所有层都应适配该格式。此文件即任何层中的 ``conf/layer.conf`` 文件。

本节逐一说明这些变更带来的影响，以及更新配置文件所需执行的操作。

#. 此文件现在应只包含最少数量的变量::

      LAYERNAME = "<layer name>"
      LAYERVERSION = "1"
      LAYERDEPENDS = "oe-core ..."
      LAYERSERIES_COMPAT = "garburn"

   这四个变量（:term:`LAYERNAME`、:term:`LAYERVERSION`、
   :term:`LAYERDEPENDS` 和 :term:`LAYERSERIES_COMPAT`）足以让一个层正常运行。

   我们来看一下层配置文件先前的默认定义::

      # We have a conf and classes directory, add to BBPATH
      BBPATH .= ":${LAYERDIR}"

      # We have recipes-* directories, add to BBFILES
      BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
                  ${LAYERDIR}/recipes-*/*/*.bbappend"

      BBFILE_COLLECTIONS += "<layer name>"
      BBFILE_PATTERN_<layer name> = "^${LAYERDIR}/"
      BBFILE_PRIORITY_<layer name> = "100"

      LAYERDEPENDS_<layer name> = "core"
      LAYERSERIES_COMPAT_<layer name> = "garburn"

   有些变量 *不再需要设置*：:term:`BBPATH`、:term:`BBFILES`、
   ``BBFILE_COLLECTIONS``、``BBFILE_PATTERN`` 和
   ``BBFILE_PRIORITY``。这些变量要么由 :term:`BitBake` 自动确定，要么已过时。优先级移除的详情见下文。

   下表总结了从一种格式到另一种格式的转换：

   .. list-table::
      :widths: 50 50
      :header-rows: 1

      * - 变更前
        - 变更后
      * - ``BBPATH .= ":${LAYERDIR}"``
        - *不再需要*
      * - ``BBFILES += "..."``
        - *不再需要*
      * - ``BBFILE_COLLECTIONS += "<layer name>"``
        - ``LAYERNAME = "<layer name>"``
      * - ``BBFILE_PATTERN_<layer name> = "^${LAYERDIR}/"``
        - *不再需要*
      * - ``BBFILE_PRIORITY_<layer name> = "100"``
        - *不再需要* （见下方说明）
      * - ``LAYERDEPENDS_<layer name> = "core"``
        - ``LAYERDEPENDS = "oe-core"``
      * - ``LAYERSERIES_COMPAT_<layer name> = "garburn"``
        - ``LAYERSERIES_COMPAT = "garburn"``
      * - ``LAYERVERSION_<layer name> = "1"``
        - ``LAYERVERSION = "1"``

#. 允许在 :ref:`structure-conf-layer.conf` 文件中设置的变量列表，仅限于
   :term:`LAYER_PASSTHROUGH_VARS_PREFIXES` 变量所包含的变量前缀。更多信息请参阅
   :ref:`structure-conf-layer.conf`。

   层还可以通过 :ref:`structure-conf-layervars.conf` 文件设置仅适用于该层 :term:`metadata` 的变量。
   否则，建议提供你自己的发行版 :term:`configuration file`，或你自己的 :term:`configuration fragments <Configuration Fragment>`
   （可通过 :term:`LAYER_FRAGMENT_RECOMMENDS_ANY` 推荐）。

#. 层不再有编号优先级的概念，该概念此前由 ``BBFILE_PRIORITY`` 变量表示。

   优先级主要用于两个层提供同一配方的情况：优先级更高的层胜出，其配方被选中。

   现在，用户应在 :term:`configuration file` 中设置 :term:`PREFERRED_VERSION` 变量，
   以选择他们希望为构建选用的版本。

   否则，配方可以设置 :term:`DEFAULT_PREFERENCE` 变量。

   有关新优先级工作方式的更多信息，请参阅 :ref:`bitbake-user-manual/bitbake-user-manual-execution:Parsing Order And
   Priorities`。

新的层名称
---------------

以下层的层名称（:term:`LAYERNAME`）已变更：

.. list-table::
   :widths: 30 35 35
   :header-rows: 1

   * - 层
     - 先前名称
     - 新名称
   * - :oe_git:`openembedded-core </openembedded-core>`
     - ``core``
     - ``oe-core``
   * - :yocto_git:`meta-poky </meta-yocto/tree/meta-poky>`
     - ``yocto``
     - ``meta-yocto-poky``
   * - :yocto_git:`meta-yocto-bsp </meta-yocto/tree/meta-yocto-bsp>`
     - ``yoctobsp``
     - ``meta-yocto-bsp``
   * - :oe_git:`meta-oe </meta-openembedded/tree/meta-oe>`
     - ``openembedded-layer``
     - ``meta-oe``
   * - :oe_git:`meta-filesystems </meta-openembedded/tree/meta-filesystems>`
     - ``filesystems-layer``
     - ``meta-oe-filesystems``
   * - :oe_git:`meta-gnome </meta-openembedded/tree/meta-gnome>`
     - ``gnome-layer``
     - ``meta-oe-gnome``
   * - :oe_git:`meta-initramfs </meta-openembedded/tree/meta-initramfs>`
     - ``meta-initramfs``
     - ``meta-oe-initramfs``
   * - :oe_git:`meta-multimedia </meta-openembedded/tree/meta-multimedia>`
     - ``multimedia-layer``
     - ``meta-oe-multimedia``
   * - :oe_git:`meta-networking </meta-openembedded/tree/meta-networking>`
     - ``networking-layer``
     - ``meta-oe-networking``
   * - :oe_git:`meta-perl </meta-openembedded/tree/meta-perl>`
     - ``perl-layer``
     - ``meta-oe-perl``
   * - :oe_git:`meta-python </meta-openembedded/tree/meta-python>`
     - ``meta-python``
     - ``meta-oe-python``
   * - :oe_git:`meta-webserver </meta-openembedded/tree/meta-webserver>`
     - ``webserver``
     - ``meta-oe-webserver``
   * - :oe_git:`meta-xfce </meta-openembedded/tree/meta-xfce>`
     - ``xfce-layer``
     - ``meta-oe-xfce``

这些层通常用于 :term:`LAYERDEPENDS` 定义中，或在选择
:term:`configuration fragments <Configuration Fragment>` 时使用。

已移除的配方
---------------

已移除的变量
-----------------

已移除的 :term:`PACKAGECONFIG` 选项
-------------------------------------

已移除的类
---------------

其他变更
---------------------
