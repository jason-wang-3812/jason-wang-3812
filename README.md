# Jason

遥感影像处理 / GIS / Python

## 方向

- Landsat / Sentinel 多光谱影像处理：辐射定标、大气校正、指数计算
- 地理空间数据批处理与自动化
- 把重复的 GIS 操作写成可复现的命令行工具

## 工具栈

Python · numpy · rasterio · ArcGIS Pro · ENVI · SARscape

## 项目

### [landsat_calib](https://github.com/jason-wang-3812/landsat_calib)

Landsat 8/9 Collection 2 L1 影像的辐射定标与简化大气校正工具。输入 MTL 与波段文件，输出 TOA 反射率和地表反射率 GeoTIFF，保留原始投影与地理变换。内置端到端自测，不依赖真实数据即可验证算法链路。

### [rs_index](https://github.com/jason-wang-3812/rs_index)

遥感归一化差值指数计算器。从两个波段的反射率 GeoTIFF 计算 NDVI / NDWI / NDBI / NDMI，输出保留地理参考的 float32 栅格，支持 JSON 统计，内置合成数据自测。与 landsat_calib 配合可组成「定标 → 校正 → 指数」的完整流程。

## 联系

- Email：381269633@qq.com
