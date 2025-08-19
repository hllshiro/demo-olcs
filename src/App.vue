<script setup lang="ts">
import { onMounted, ref } from "vue";
import olMap from "ol/Map";
import olView from "ol/View";
import olLayerTile from "ol/layer/Tile";
import olSourceOSM from "ol/source/OSM";
import olcs from "olcs";
import ImageLayer from "ol/layer/Image";
import { ImageWMS } from "ol/source";
import * as Cesium from "cesium";

const map2dRef = ref();
const map3dRef = ref();
let map2d: olMap;
let map3d: olcs;

let isSyncingFrom2D = false;
let isSyncingFrom3D = false;

const sync2DTo3D = () => {
  if (isSyncingFrom3D) return;
  isSyncingFrom2D = true;
  const center = map2d.getView().getCenter();
  const zoom = map2d.getView().getZoom();
  if (center && zoom !== undefined) {
    // 设置3D相机位置
    const scene = map3d.getCesiumScene();
    const camera = scene.camera;
    // 计算高度（简单估算，实际可根据分辨率更精确换算）
    const height = 100 * Math.pow(2, 19 - zoom);
    const destination = Cesium.Cartesian3.fromDegrees(
      center[0],
      center[1],
      height
    );
    camera.setView({
      destination,
      orientation: {
        heading: camera.heading,
        pitch: camera.pitch,
        roll: camera.roll,
      },
    });
  }
  isSyncingFrom2D = false;
};

const sync3DTo2D = () => {
  if (isSyncingFrom2D) return;
  isSyncingFrom3D = true;
  const scene = map3d.getCesiumScene();
  const camera = scene.camera;
  // 获取 Cesium 相机的地理中心点（WGS84，经纬度）
  const cartographic = Cesium.Cartographic.fromCartesian(camera.positionWC);
  const lon = Cesium.Math.toDegrees(cartographic.longitude);
  const lat = Cesium.Math.toDegrees(cartographic.latitude);
  // 计算 OpenLayers 视图中心
  const center = [lon, lat];
  // 估算缩放级别（可根据实际需求调整算法）
  const height = cartographic.height;
  // 这里简单用地球半径和高度估算zoom，实际可根据分辨率更精确换算
  const zoom = Math.max(1, 19 - Math.log2(height / 100));
  map2d.getView().setCenter(center);
  map2d.getView().setZoom(zoom);
  isSyncingFrom3D = false;
};

const initMap = () => {
  const baseLayer = new olLayerTile({ source: new olSourceOSM() });
  const imageLayer = new ImageLayer({
    source: new ImageWMS({
      url: "https://demo.mapserver.org/cgi-bin/wms",
      params: {
        LAYERS: ["bluemarble"],
        VERSION: "1.3.0",
        FORMAT: "image/png",
      },
      // projection: "EPSG:4326",
      // note serverType only needs to be set when hidpi is true
      // hidpi: true,
      // serverType: "mapserver",
    }),
  });
  // 创建 2D 地图
  map2d = new olMap({
    target: map2dRef.value,
    layers: [baseLayer],
    view: new olView({
      projection: "EPSG:4326",
      center: [0, 0],
      zoom: 2,
      minZoom: 1,
    }),
  });

  // 创建 3D 影像
  const map3dImage = new olMap({
    target: map3dRef.value,
    layers: [imageLayer],
    view: new olView({
      // projection: "EPSG:4326",
      center: [0, 0],
      zoom: 2,
      minZoom: 1,
    }),
  });

  // 创建 3D 地图
  map3d = new olcs({
    map: map3dImage,
  });
  map3d.setEnabled(true);

  // 创建地形
  Cesium.createWorldTerrainAsync({
    requestWaterMask: true,
    requestVertexNormals: true,
  }).then((terrainProvider) => {
    const scene = map3d.getCesiumScene();
    scene.terrainProvider = terrainProvider;
  });

  // 监听 2D 视图变化
  map2d.getView().on("change:center", sync2DTo3D);
  map2d.getView().on("change:resolution", sync2DTo3D);

  // 监听 3D 视图变化
  map3d.getCesiumScene().camera.changed.addEventListener(sync3DTo2D);
};

onMounted(() => {
  initMap();
});
</script>

<template>
  <div class="map-container">
    <div class="map" ref="map2dRef"></div>
    <div class="map" ref="map3dRef"></div>
  </div>
</template>

<style scoped>
.map-container {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}
.map {
  position: relative;
  width: 100%;
  height: 100%;
}
.map:first-child {
  border-right: 4px solid #ccc;
}
:deep(.cesium-credit-logoContainer),
:deep(.cesium-credit-textContainer) {
  display: none !important;
  visibility: hidden !important;
}
</style>
