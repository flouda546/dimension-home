# 维度——家 · Dimension Home

[下载 0.9.1 / Download](https://github.com/flouda546/dimension-home/releases/tag/v0.9.1) · Minecraft Java 1.21.1 · Fabric · Java 21

每位玩家都能拥有一片 256 × 256 方块的独立空间。256 个区块持续强加载，离家后作物仍能生长，已配置核心的区块可在满足条件时刷怪。

## 安装与使用

安装 Fabric Loader 0.20.1 或更高版本、适配 1.21.1 的 Fabric API 和发行页的模组 JAR。联机时客户端和服务器使用同一版本。Fantasy 已内嵌。

- 使用归家之引或 `/dimensionhome enter` 进入家世界，用 `/dimensionhome leave` 返回。
- 右键时序权杖或天象宝珠调整时间与天气，潜行右键打开高级设置。
- 用刷新核心右键方块设置规则。观测镜可查看强加载、九种生物的规则和最近一分钟的刷新活动。

![时序权杖 / Time controls](docs/time.png)
![区块观测镜 / Chunk survey](docs/multi.png)

## English

Dimension Home gives each player a persistent 16 × 16 chunk dimension. Crops keep growing while you are away. Configured chunks can spawn mobs when conditions allow.

Install Fabric Loader 0.20.1 or later, Fabric API for Minecraft 1.21.1 and the release JAR on both client and server. Fantasy is bundled. Use `/dimensionhome enter` and `/dimensionhome leave` to travel. Right-click a block with a core to configure spawning. Use the spyglass to inspect chunk rules, forced loading and recent spawns.

## 构建 / Build

JDK 21 · Windows `gradlew.bat build` · Linux/macOS `sh gradlew build` · 输出 / Output `build/libs/`

## 许可 / License

© 2026 王沐 · [MIT](LICENSE). [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font) and its upstream fonts retain their [own licenses](src/main/resources/assets/dimensionhome/font/). Gradle Wrapper is distributed under [Apache 2.0](https://github.com/gradle/gradle/blob/master/LICENSE).
