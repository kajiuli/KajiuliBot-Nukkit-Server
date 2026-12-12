# KajiuliBot-Nukkit-Server

KajiuliBot 的 **Nukkit 系**适配仓库（v0.1.7）。

本仓库自包含，clone 下来直接能编。Bukkit 系见 [KajiuliBot-Bukkit-Server](https://github.com/kajiuli/KajiuliBot-Bukkit-Server)，代理端见 [KajiuliBot_Proxy](https://github.com/kajiuli/KajiuliBot_Proxy)。

## 覆盖平台

- NukkitX / Cloudburst Nukkit
- MOT
- PowerNukkitX（基岩版 Java 服务端，依据 `plugin.yml` 的 `api: ["1.0.5"]` 兼容）

## 构建

```bash
export JAVA_HOME=/path/to/jdk-17
./gradlew :server-Nukkit:shadowJar \
  -Dorg.gradle.java.installations.paths=/path/to/jdk-17,/path/to/jdk-8
```

产物：`server/Nukkit/build/libs/KajiuliBot-Nukkit-0.1.7.jar`

## 安装

jar 放进 `plugins/` 即可，命令为 `/kajiuli`（别名 `/kb`），配置目录 `plugins/kajiulibot/config.yml`。

## 配置

只走 Redis，key 与其它系列一致：`huhobot:config`、`huhobot:servers`、`huhobot:server:<服名>`、`huhobot:groups:main`。

## 更新检查

`https://github.com/kajiuli/KajiuliBot-Nukkit-Server/releases`

## 许可

AGPL-3.0，见 `LICENSE`。
