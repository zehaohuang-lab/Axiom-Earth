# Axiom Earth

在三维地球上浏览卫星影像与地形，搜索地点，规划自驾线路，也可以手绘轨迹、查看海拔剖面和沿线飞行。

**[下载最新版本](https://github.com/zehaohuang-lab/Axiom-Earth/releases/latest)**

| 平台 | 安装文件 | 使用方式 |
| --- | --- | --- |
| Windows x64（Intel、AMD 64 位电脑） | `Axiom-Earth-版本号-Windows-x64.zip` | 完整解压到可写入的目录，运行 `Axiom Earth.exe`。请保留同目录下的资源和运行库。 |
| Windows ARM64 | `Axiom-Earth-版本号-Windows-ARM64.zip` | 完整解压到可写入的目录，运行 `Axiom Earth.exe`。请保留同目录下的资源和运行库。 |
| Android 10 及更高版本 | `Axiom-Earth-版本号-Android.apk` | 下载 APK 后用系统安装程序安装。更新时直接覆盖安装。 |

## 在线更新

从 2.4.3 起，启动应用会自动检查 GitHub 的最新正式版本。发现更新后，点击「新版本」下载。电脑版入口在「沿线飞行」左侧，手机版入口在搜索框旁。也可在「关于 Axiom Earth」中手动检查。

下载完成后，Windows 用户点击「安装并重启」，Android 用户点击「安装更新」并在系统界面确认。升级前请先保存当前工作。

- 个人地图和离线数据保存在本机。首次安装的资料库为空。
- `windows-x64.json`、`windows-arm64.json` 和 `android.json` 是各平台的签名更新清单。手动安装只需下载相应的 ZIP 或 APK。
- `SHA256SUMS.txt` 供手动核对文件完整性。
- Axiom 助手由用户自行配置 API 密钥。地图的浏览和本机资料管理可独立使用。

## 地图数据

EOxCloudless by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2024)。应用对影像进行了重投影、裁剪和分级处理。该影像和改编影像依 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 提供，仅供非商业使用。道路及部分地名 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。其他来源包括 NASA、Natural Earth、Mapzen 和 GeoNames。完整署名及各项数据的使用条件见安装包内的 `Earth/CREDITS.md` 和数据来源文件。

里程、用时和地形高程为估算值。出行前请核实最新路况及当地通行要求。
