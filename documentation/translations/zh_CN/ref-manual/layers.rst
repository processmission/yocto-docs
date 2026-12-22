.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

******
层
******

本节是《Yocto Project 参考手册》的一部分，提供关于层（:term:`Layers <layer>`）
的参考文档。层是 :term:`OpenEmbedded Build System` 的核心组件。

层配置文件
=========================

:term:`layer` 是 :term:`metadata` 的集合，元数据可以是
:term:`configuration files <Configuration File>`、:doc:`类 </ref-manual/classes>`、
配方、追加文件（bbappend）或
:term:`configuration fragments <Configuration Fragment>`。

这一集合以目录的形式表示，其结构至少应包含一个 ``conf/`` 目录和一个
``layer.conf`` 配置文件：

.. code-block:: text

   meta-foo/
   └── conf/
       └── layer.conf

按照惯例，:term:`layer` 目录名以 ``meta-`` 为前缀，例如上例中的
``meta-example``。

.. _structure-conf-layer.conf:

``conf/layer.conf``
-------------------

当某个 :term:`layer` 被包含在 :ref:`structure-build-conf-bblayers.conf`
文件（位于 :term:`Build Directory` 中）时，:term:`BitBake` 会查找
:ref:`structure-conf-layer.conf` 文件。该文件声明层及其依赖项的基本信息。

此文件至少应包含以下变量赋值::

   LAYERNAME = "meta-example"
   LAYERVERSION = "1"
   LAYERDEPENDS = "oe-core ..."
   LAYERSERIES_COMPAT = "garburn"

更多信息请参阅 :doc:`变量表 </ref-manual/variables>` 中各变量的定义。

除这些变量之外：

-  只能从 :ref:`structure-conf-layer.conf` 文件设置以
   :term:`LAYER_PASSTHROUGH_VARS_PREFIXES` 所列前缀开头的变量。该变量由
   :term:`OpenEmbedded-Core (OE-Core)` 层设置。

   除上面列出的四个变量外，建议对这些变量使用追加（用 ``+=``），
   因为可能有多个层需要修改它们的值。

   .. note::

      虽然不建议这样做，但层可以覆盖
      :term:`LAYER_PASSTHROUGH_VARS_PREFIXES` 变量，以允许从
      :ref:`structure-conf-layer.conf` 文件设置其他变量。

      该层必须用普通的 ``=`` 赋值设置 *整个* 前缀列表。它还必须是
      :term:`BBLAYERS` 列表中第一个设置
      :term:`LAYER_PASSTHROUGH_VARS_PREFIXES` 变量的层。因此，其他层设置
      或追加 :term:`LAYER_PASSTHROUGH_VARS_PREFIXES` 变量的任何语句都会
      被忽略。

      如果需要设置全局变量，建议从发行版 :term:`configuration file` 或
      :term:`configuration fragment` 进行设置。

   .. warning::

      在此文件中设置的其他任何变量都不会生效！要通过层配置文件设置
      仅影响该层 :term:`metadata` 部分作用域的变量，请参阅
      :ref:`structure-conf-layervars.conf` 文件的定义。

-  :ref:`addpylib <bitbake-user-manual/bitbake-user-manual-metadata:Extending Python Library Code>`
   指令可用于将内部 Python 库提供给 :term:`metadata` 使用。

.. _structure-conf-layervars.conf:

``conf/layervars.conf``
-----------------------

与 :ref:`structure-conf-layer.conf` 一样，:ref:`structure-conf-layervars.conf`
也是层 ``conf/`` 目录的一部分，可以包含变量赋值。这些赋值仅影响该层自身的
:term:`recipes <Recipe>` 部分，*而不影响全局作用域*。

.. warning::

   这些赋值仅影响该层的配方部分，不影响同属该层的追加文件（``bbappend``）。

例如，如果某个层提供了一个全局 :doc:`类 </ref-manual/classes>`，但该类
只对该层的配方部分有意义，那么可以在 :ref:`structure-conf-layervars.conf`
中写入以下内容::

   INHERIT += "myclass"

这样，只有包含该文件的层的配方部分会继承这个类，而 *不* 属于该层的其他
配方不会继承该类。

层元数据
==============

层可以包含多种形式的 :term:`metadata`。本节的目的不是解释每种
:term:`metadata` 的作用，而是列出与它们相关的文档各部分并给出链接：

-  配方：更多信息见
   :ref:`bitbake-user-manual/bitbake-user-manual-intro:Recipes` 一节。

-  追加文件（bbappend）：相关信息见 :ref:`bitbake:append-bbappend-files`
   一节。

-  配置文件：

   -  机器配置文件，更多信息见
      :ref:`bsp-manual/bsp:Hardware Configuration Options` 一节。

   -  发行版配置文件，更多信息见 :doc:`/dev-manual/custom-distribution`
      一节。

   -  配置片段，更多信息见 :doc:`/dev-manual/creating-fragments` 一节。

-  :doc:`类 </ref-manual/classes>`：应位于层根目录下的 ``classes/``、
   ``classes-global/`` 或 ``classes-recipe/`` 目录中，供 :term:`BitBake`
   查找。

   有关类的更多信息，请参阅 :doc:`/ref-manual/classes` 一节。

-  内部 Python 库：更多信息见
   :ref:`bitbake-user-manual/bitbake-user-manual-metadata:Extending Python Library Code`
   一节。

层的附加信息
================================

《BitBake 用户手册》包含关于层的更多信息，可在以下各节找到：

-  :ref:`bitbake-user-manual/bitbake-user-manual-execution:Locating and Parsing Recipes`
-  :ref:`bitbake-user-manual/bitbake-user-manual-execution:Dynamic Recipes and Append Files`
-  :ref:`bitbake-user-manual/bitbake-user-manual-execution:Parsing Order And Priorities`

《Yocto Project 开发任务手册》也包含关于层的其他信息：

-  :ref:`dev-manual/layers:Understanding and Creating Layers`
-  :ref:`dev-manual/layers:Making Sure Your Layer is Compatible With Yocto Project`

还可以使用 ``bitbake-setup`` 克隆层并自动完成设置：请参阅
:doc:`bitbake:bitbake-user-manual/bitbake-user-manual-environment-setup`。
