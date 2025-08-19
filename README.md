# demo-olcs

本项目是一个基于 Vue 3、OpenLayers、Cesium 和 OL-Cesium（olcs）的 2D/3D 地图联动演示。

## 技术栈
- Vue 3
- OpenLayers（2D 地图）
- CesiumJS（3D 地球）
- olcs（OpenLayers 与 Cesium 联动）
- Vite（前端构建工具）

## 主要功能
- 2D 地图（OpenLayers）与 3D 地球（Cesium）并排显示
- 2D 显示 OSM 底图，3D 显示 WMS 影像图层
- 2D/3D 视图（中心、缩放）双向同步

## 快速开始

```bash
# 安装依赖
pnpm install

# 启动开发环境
pnpm dev

# 构建生产包
pnpm build
```

## 目录结构

```
├── public/           # 静态资源
├── src/              # 源码目录
│   ├── App.vue       # 主组件，地图联动逻辑
├── package.json      # 项目依赖
├── vite.config.ts    # Vite 配置
└── README.md         # 项目说明
```

## 注意事项

### 项目配置

- cesium 库包含很多worker相关内容，需要在`vite.config.ts`中需要配置`vite-plugin-cesium`插件，否则无法通过编译
- 需要全局挂载`window.Cesium`对象，因为`olcs`库依赖此对象

### 视图同步机制说明

- 2D 地图（OpenLayers）和 3D 地球（Cesium）分别用不同的地图实例和图层。
- 通过监听 OpenLayers 视图和 Cesium 相机的变化，实现中心点和缩放级别的双向同步：
	- 2D → 3D：监听 2D 视图变化，调用 Cesium 相机 setView 实现同步
	- 3D → 2D：监听 Cesium 相机变化，计算地理中心和高度，反算 2D 视图参数
- 采用标志位防止循环触发

## 主要依赖版本
- cesium: ^1.132.0
- ol: ^10.6.1
- olcs: ^2.22.1
- vue: ^3.5.18

## 参考
- [OpenLayers 官方文档](https://openlayers.org/en/latest/apidoc/)
- [CesiumJS 官方文档](https://cesium.com/learn/cesiumjs/ref-doc/)
- [ol-cesium 项目](https://github.com/openlayers/ol-cesium)
