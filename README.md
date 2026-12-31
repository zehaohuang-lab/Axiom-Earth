# Axiom Earth

在三维地球上浏览卫星影像与地形，搜索地点，规划自驾线路，也可以手绘轨迹、查看海拔剖面和沿线飞行。

## 应用内更新

本仓库仅提供 **Android、Windows x64 和 Windows ARM64** 的[增量更新](https://github.com/zehaohuang-lab/Axiom-Earth/releases/latest)，不提供首次安装包。

- **已安装 2.5.3 或更高版本**的用户可启动应用，点击「新版本」。
- **手动检查更新**时，Windows 版打开「工具 → 设置」，安卓版上拉「地图工具」后打开「设置」。点击版本号右侧的「检查更新」。2.5.3 和 2.5.4 的入口仍在「关于 Axiom Earth」。
- **使用 2.5.2 或更早版本**的用户，请先从原分发渠道获取适合当前设备的新版完整包。安卓直接覆盖安装。Windows 退出应用后更新原安装目录，保留「我的数据」和离线地图。
- 请保留本机的程序资源。应用会下载对应平台的差异数据，复用已安装的地图资源，在本地合成并校验新版本。Windows 点击「安装并重启」，安卓点击「安装更新」并在系统界面确认。

发布页中的 `.aedelta` 文件无法单独安装。`*-delta.json` 是各平台的签名更新清单，`SHA256SUMS.txt` 用于核对发布文件。

个人地图和离线数据保存在本机。Axiom 助手由用户自行配置 API 密钥。地图浏览和本机资料管理可独立使用。

## 地图数据

EOxCloudless by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2024)。应用对影像进行了重投影、裁剪和分级处理。该影像和改编影像依 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 提供，仅供非商业使用。道路及部分地名 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。其他来源包括 NASA、Natural Earth、Mapzen 和 GeoNames。完整署名及各项数据的使用条件见安装包内的 `Earth/CREDITS.md` 和数据来源文件。

里程、用时和地形高程为估算值。出行前请核实最新路况及当地通行要求。
