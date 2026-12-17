# 一起听罗马音拓展

![罗马音拓展图标](icon.png)

为「一起听」（Listen Together）提供离线日语分词与汉字读音，把日语歌词转换为罗马音。

主模组仓库：[KKKuuichi/Listentogether](https://github.com/KKKuuichi/Listentogether)

## 支持版本

| 目录 | Minecraft | 加载器 | 环境 | 构建产物 |
| --- | --- | --- | --- | --- |
| `forge-1.20.1` | 1.20.1 | Forge | Java 17，Forge 47+ | `ListentogetherRomaji-1.0.0-forge-1.20.1.jar` |
| `fabric-1.20.1` | 1.20.1 | Fabric | Java 17，Loader 0.15+，API 0.92+ | `ListentogetherRomaji-1.0.0-fabric-1.20.1.jar` |
| `fabric-26.2` | 26.2 | Fabric | Java 25，Loader 0.19.3+，API 0.161.2+26.2 | `ListentogetherRomaji-1.0.0-fabric-26.2.jar` |
| `fabric-26.3` | 26.3 | Fabric | Java 25，Loader 0.20.1+，API 0.169.4+26.3 | `ListentogetherRomaji-1.0.0-fabric-26.3.jar` |

## 安装与使用

1. 安装与游戏版本对应的「一起听」主模组。
2. 将对应版本的罗马音拓展 jar 放进 `mods` 文件夹。
3. 进入游戏，在播放器设置页打开「罗马音显示」。

开启后，日语歌曲的翻译行会替换为罗马音；非日语歌词仍显示原翻译。转换使用 Kuromoji + IPADIC 离线完成，不联网，因此拓展 jar 约 13 MB。

## 构建

四个版本各自带有对应的 Gradle Wrapper。每个子工程通过 `main_mod_jar` 属性引用主模组 jar，默认路径假设主仓库 `Listentogether` 与本仓库同级，并且已经构建好对应版本：

```text
Documents/
  Listentogether/
  Listentogether-Romaji/
```

```
cd forge-1.20.1
./gradlew build
```

其他版本分别进入 `fabric-1.20.1`、`fabric-26.2`、`fabric-26.3` 执行同样的命令；Windows 使用 `gradlew.bat`。如果主模组 jar 在别的位置，用 `-Pmain_mod_jar=<jar 路径>` 覆盖即可，例如：

```
./gradlew build -Pmain_mod_jar=D:/path/to/Listentogether-1.3.4-fabric-26.3.jar
```

26.2 / 26.3 需要 JDK 25；1.20.1 使用 JDK 17。若 Gradle 找不到对应 JDK，请通过 `JAVA_HOME` 或 `org.gradle.java.home` 指定。

## 说明

- 使用 Kuromoji + IPADIC 词典离线转换，不联网。
- 仅支持日语歌词；英文、中文歌词不受影响。
- 拓展自身代码使用 GPL-3.0-only；内嵌的 Kuromoji / IPADIC 采用 Apache-2.0，许可证文件位于各工程资源目录的 `META-INF/licenses/`。
