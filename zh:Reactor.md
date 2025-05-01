本项目包含了核反应堆的控制程序。它可用于强冷堆的自动化控制。

目前实现了以下特性：

- 一机多控：至多控制 4 台反应堆实例。
- 自动元件更新：根据配置的元件布局，自动放置元件。
- 堆温控制：可以设置反应堆升温和降温的方式，并自动维持堆温。
- 全局控制：可以设置一个红石输入，一键启停反应堆，按需发电。

# OC 硬件需求

| 反应堆数量 | 推荐 CPU 等级 | 推荐显卡等级 | 推荐内存等级 |
| -------- | ------------ | ---------- | ---------- |
| 1        | T2           | T2         | 1 MB       |
| 2        | T2           | T2         | 1 MB       |
| 3        | T3           | T2         | 1 MB       |
| 4        | T3           | T2         | 1 MB       |

由于 OC 的机制限制，读取反应堆状态及内部物品，发出红石信号均需 1 tick，每个反应堆的检测时间大概需要 3 tick。
因此不建议在同一台 OC 机器上控制多于 4 台反应堆实例，您需要分配 1 秒内剩余的 tick 用来更换元件。

在 OC 机器上安装好 OpenOS 后，可以安装本项目。

# 下载安装

项目在 GitHub 进行发布，您可以在这里找到项目的发布版本：
- https://github.com/EmingK/gtnh-oc-scripts/releases
- （国内镜像） https://gitee.com/emingk/gtnh-oc-scripts/releases

置顶版本为项目的最新版本，请下载其中的 `reactor.zip` 文件。 **请勿下载 Source code** 。

打开 Minecraft 的实例文件夹，将 reactor.zip 文件解压到 saves/<存档名称>/opencomputers/<硬盘ID>/home 文件夹下。

<img width="392" alt="image" src="https://github.com/user-attachments/assets/dcb88e77-47d8-4396-84bb-214f1d119fab" />

如图所示，解压完后您应当在 home 目录下看到 reactor.lua 文件和 res 文件夹。

# 配置反应堆