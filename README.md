# libcamera-gaokun-config

高锟3（华为 MateBook E Go，sc8280xp）的 libcamera 管线选择配置。

## 作用

安装 `/etc/libcamera/configuration.yaml`（或用户级配置），让
`libcamera-gaokun` 优先匹配 `qcom-ife` 硬件 ISP 管线，匹配不到时回退到
`simple` 软件 ISP 管线。

本配置只选择管线，不改变自动对焦模式、不增加相机功能、不调整图像质量，
也不会自动重启 PipeWire/WirePlumber 或相机应用。

## 与默认管线的区别

libcamera 0.8.0 在没有管线偏好时，普通应用和 `cam -l` 通常先匹配到 `simple`：

- `simple`：V4L2 + 软件 ISP，去马赛克、AWB、AGC 等由 CPU 完成。通用性好，
  但用不上后摄全尺寸、双 IFE、PDAF 相位对焦和 IFE 统计等能力。
- `qcom-ife`：走高通 CAMSS/IFE 硬件 ISP，输出 NV12，支持双 IFE、
  `ScalerCrop`/显示输出、PDAF 相位对焦和 IFE 统计，CPU 占用和延迟更低。

安装本配置后，加载的配置是：

```yaml
version: 1
configuration:
  pipelines_match_list:
    - qcom-ife
    - simple
```

libcamera 会先尝试 `qcom-ife`；不匹配或不可用时回退 `simple`。`simple`
管线仍然保留，不是删除或替换。

优先级从高到低：

1. 环境变量 `LIBCAMERA_PIPELINES_MATCH_LIST`
2. 用户配置 `$XDG_CONFIG_HOME/libcamera/configuration.yaml`
   （默认 `~/.config/libcamera/configuration.yaml`；存在时整份生效，
   不与系统配置合并）
3. 系统配置 `/etc/libcamera/configuration.yaml`
4. libcamera 内置默认

注意：`qcom-ife` 需要配套的内核 CAMSS/IFE 支持。内核必须注册 OV13B10、
HI846 等 sensor、CSIPHY 和 IFE 节点后才会匹配成功。管线选择本身不等于
自动对焦、画质、功耗或待机恢复已经验收。

## 下载 DEB 并安装

适用于 Debian/Ubuntu 等使用 `dpkg`/`apt` 的发行版。

- 下载地址：
  <https://artifacts.chyk.ink/aosc/pool/main/libc/libcamera-gaokun-config/libcamera-gaokun-config_1-0_all.deb>
- 依赖：`libcamera-gaokun (>= 0.8.0-2)`
- SHA256：
  `1228420f258b0eb23ae0597d4b09076fcecd28f1b3f3c9c459e3760c5e04f9b1`

```sh
curl -fLO https://artifacts.chyk.ink/aosc/pool/main/libc/libcamera-gaokun-config/libcamera-gaokun-config_1-0_all.deb
sudo apt-get install ./libcamera-gaokun-config_1-0_all.deb
```

也可以直接用 `dpkg`：

```sh
sudo dpkg -i libcamera-gaokun-config_1-0_all.deb
sudo apt-get -f install
```

安装后检查：

```sh
dpkg -L libcamera-gaokun-config
cat /etc/libcamera/configuration.yaml
cam -l
```

已有 PipeWire/WirePlumber 或相机进程可能缓存了旧的管线选择，需要重启相应
进程或重新登录；本包不会自动重启服务，以免打断音频。

卸载：

```sh
sudo apt-get purge libcamera-gaokun-config
```

`/etc/libcamera/configuration.yaml` 由 dpkg 作为 conffile 管理，升级时
保留本地修改；purge 会删除该文件。

## 手动安装 YAML

不是每个发行版都用 `.deb`。libcamera 只读取 YAML，直接把仓库里的
`configuration.yaml` 放到配置目录即可。

- 仓库文件：
  <https://github.com/gaokun3/libcamera-gaokun-config/blob/main/configuration.yaml>
- 原始文件：
  <https://raw.githubusercontent.com/gaokun3/libcamera-gaokun-config/main/configuration.yaml>

系统级（所有用户）：

```sh
sudo install -Dm644 configuration.yaml /etc/libcamera/configuration.yaml
```

用户级（只对当前用户，优先于系统级）：

```sh
install -Dm644 configuration.yaml ~/.config/libcamera/configuration.yaml
```

用户级文件存在时整份生效，不与系统级合并；环境变量
`LIBCAMERA_PIPELINES_MATCH_LIST` 优先级最高。

手动安装不依赖 dpkg，但仍需确认已安装 `libcamera-gaokun >= 0.8.0-2`，
并且 PipeWire 满足其 `Breaks: pipewire (<= 1.6.10)` 要求。

验证：

```sh
cam -l
```

不设置 `LIBCAMERA_PIPELINES_MATCH_LIST` 时，应显示相机使用 `qcom-ife`。

临时绕过本配置：

```sh
LIBCAMERA_PIPELINES_MATCH_LIST=simple cam -l
LIBCAMERA_PIPELINES_MATCH_LIST=qcom-ife cam -l
```

恢复默认：删除对应的 `configuration.yaml`（用户级或系统级）即可。

## 文件

- `configuration.yaml`：安装到 `/etc/libcamera/configuration.yaml`，或用户级
  `~/.config/libcamera/configuration.yaml`

## 相关仓库

- libcamera 源码与高锟补丁：
  <https://github.com/gaokun3/libcamera-gaokun>
