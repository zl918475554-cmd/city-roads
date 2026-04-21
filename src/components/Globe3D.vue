<template>
  <div ref="globeContainer" class="globe-container"></div>
</template>

<script>
import * as echarts from 'echarts';
import 'echarts-gl';

export default {
  name: 'Globe3D',
  props: {
    autoRotateSpeed: {
      type: Number,
      default: 0.5
    },
    initialCenter: {
      type: Array,
      default: () => [104.0, 35.0]
    },
    initialDistance: {
      type: Number,
      default: 150
    }
  },
  data() {
    return {
      chart: null,
      animationId: null
    };
  },
  mounted() {
    this.initChart();
    window.addEventListener('resize', this.handleResize);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize);
    if (this.chart) {
      this.chart.dispose();
      this.chart = null;
    }
    if (this.animationId) {
      cancelAnimationFrame(this.animationId);
      this.animationId = null;
    }
  },
  methods: {
    initChart() {
      const container = this.$refs.globeContainer;
      if (!container) return;

      this.chart = echarts.init(container);

      const option = {
        backgroundColor: 'transparent',
        globe: {
          baseTexture: this.createBaseTexture(),
          heightTexture: null,
          displacementScale: 0,
          globeRadius: 100,
          environment: this.createStarfieldBackground(),
          shading: 'realistic',
          realisticMaterial: {
            roughness: 0.8,
            metalness: 0.1
          },
          atmosphere: {
            show: true,
            offset: 8,
            color: '#3d7fff'
          },
          light: {
            main: {
              intensity: 1.5,
              shadow: false
            },
            ambient: {
              intensity: 0.3
            },
            ambientCubemap: {
              texture: null,
              diffuseIntensity: 0.5,
              specularIntensity: 0.2
            }
          },
          viewControl: {
            autoRotate: true,
            autoRotateDirection: 'cw',
            autoRotateSpeed: this.autoRotateSpeed,
            autoRotateAfterStill: 0,
            distance: this.initialDistance,
            minDistance: 80,
            maxDistance: 300,
            targetCoord: this.initialCenter,
            alpha: 30,
            beta: 0,
            center: [0, 0, 0],
            rotateSensitivity: 1,
            zoomSensitivity: 1,
            panSensitivity: 0
          },
          layers: [
            {
              type: 'blend',
              blendTo: 'emission',
              texture: this.createNightLightsTexture(),
              intensity: 2,
              show: true
            }
          ]
        },
        series: [
          {
            type: 'scatter3D',
            coordinateSystem: 'globe',
            symbolSize: 8,
            itemStyle: {
              color: '#ffeb3b',
              opacity: 0.8
            },
            label: {
              show: false
            },
            data: this.getCityLightsData()
          },
          {
            type: 'lines3D',
            coordinateSystem: 'globe',
            blendMode: 'lighter',
            effect: {
              show: true,
              period: 4,
              trailWidth: 2,
              trailLength: 0.2,
              trailOpacity: 1,
              trailColor: '#00ffff'
            },
            lineStyle: {
              width: 1,
              color: '#4fc3f7',
              opacity: 0.3
            },
            data: this.getFlightLinesData()
          }
        ]
      };

      this.chart.setOption(option);
    },

    createBaseTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      const gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
      gradient.addColorStop(0, '#1a3a5c');
      gradient.addColorStop(0.5, '#0d2847');
      gradient.addColorStop(1, '#1a3a5c');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      this.drawContinents(ctx, canvas.width, canvas.height);

      return canvas.toDataURL();
    },

    drawContinents(ctx, width, height) {
      ctx.fillStyle = '#2d5a3a';
      ctx.strokeStyle = '#1a3a25';
      ctx.lineWidth = 1;

      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [100, 120], [150, 100], [200, 110], [250, 130],
        [280, 180], [260, 250], [220, 300], [180, 350],
        [150, 380], [120, 400], [100, 380], [80, 350],
        [90, 300], [110, 250], [130, 200], [100, 150]
      ]);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#3a6a4a';
      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [500, 180], [550, 160], [600, 170], [620, 200],
        [610, 250], [580, 280], [540, 290], [510, 270],
        [490, 240], [495, 200]
      ]);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#2d5a3a';
      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [500, 380], [550, 360], [580, 370], [600, 400],
        [590, 500], [550, 600], [520, 650], [490, 620],
        [480, 550], [485, 480], [495, 420]
      ]);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#3a6a4a';
      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [850, 100], [950, 80], [1050, 90], [1150, 100],
        [1200, 150], [1180, 200], [1150, 250], [1100, 280],
        [1000, 300], [900, 280], [850, 250], [820, 200],
        [830, 150]
      ]);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#2d5a3a';
      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [1450, 150], [1550, 120], [1650, 130], [1750, 150],
        [1800, 200], [1780, 300], [1700, 380], [1600, 420],
        [1500, 400], [1450, 350], [1430, 280], [1440, 220],
        [1450, 180]
      ]);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#3a6a4a';
      ctx.beginPath();
      this.drawContinent(ctx, width, height, [
        [1650, 550], [1750, 520], [1850, 530], [1900, 580],
        [1880, 650], [1800, 680], [1700, 670], [1650, 630],
        [1640, 590]
      ]);
      ctx.fill();
      ctx.stroke();
    },

    drawContinent(ctx, width, height, points) {
      const scaleX = width / 2048;
      const scaleY = height / 1024;

      ctx.moveTo(points[0][0] * scaleX, points[0][1] * scaleY);
      for (let i = 1; i < points.length; i++) {
        ctx.lineTo(points[i][0] * scaleX, points[i][1] * scaleY);
      }
      ctx.closePath();
    },

    createNightLightsTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = 'rgba(0, 0, 0, 1)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      this.drawCityLights(ctx, canvas.width, canvas.height);

      return canvas.toDataURL();
    },

    drawCityLights(ctx, width, height) {
      const cities = [
        { x: 180, y: 200, size: 30, intensity: 0.9 },
        { x: 220, y: 220, size: 25, intensity: 0.8 },
        { x: 150, y: 250, size: 20, intensity: 0.7 },
        { x: 560, y: 210, size: 25, intensity: 0.85 },
        { x: 540, y: 230, size: 20, intensity: 0.75 },
        { x: 1050, y: 160, size: 35, intensity: 0.95 },
        { x: 1100, y: 180, size: 30, intensity: 0.9 },
        { x: 1000, y: 200, size: 28, intensity: 0.85 },
        { x: 1150, y: 220, size: 25, intensity: 0.8 },
        { x: 950, y: 180, size: 22, intensity: 0.78 },
        { x: 1550, y: 200, size: 40, intensity: 1.0 },
        { x: 1600, y: 220, size: 35, intensity: 0.95 },
        { x: 1500, y: 250, size: 30, intensity: 0.9 },
        { x: 1650, y: 280, size: 28, intensity: 0.85 },
        { x: 1480, y: 300, size: 25, intensity: 0.8 },
        { x: 1700, y: 240, size: 22, intensity: 0.75 },
        { x: 1750, y: 260, size: 20, intensity: 0.7 },
        { x: 1780, y: 600, size: 25, intensity: 0.85 },
        { x: 1700, y: 620, size: 20, intensity: 0.75 },
        { x: 550, y: 480, size: 22, intensity: 0.78 },
        { x: 530, y: 520, size: 18, intensity: 0.7 }
      ];

      cities.forEach(city => {
        const x = (city.x / 2048) * width;
        const y = (city.y / 1024) * height;

        const gradient = ctx.createRadialGradient(x, y, 0, x, y, city.size);
        gradient.addColorStop(0, `rgba(255, 235, 59, ${city.intensity})`);
        gradient.addColorStop(0.3, `rgba(255, 200, 50, ${city.intensity * 0.6})`);
        gradient.addColorStop(0.6, `rgba(255, 150, 50, ${city.intensity * 0.3})`);
        gradient.addColorStop(1, 'rgba(255, 100, 50, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(x, y, city.size, 0, Math.PI * 2);
        ctx.fill();
      });
    },

    createStarfieldBackground() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#0a0a1a';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      const starCount = 5000;
      for (let i = 0; i < starCount; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        const size = Math.random() * 2 + 0.5;
        const opacity = Math.random() * 0.8 + 0.2;

        ctx.fillStyle = `rgba(255, 255, 255, ${opacity})`;
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }

      const nebulaCount = 10;
      for (let i = 0; i < nebulaCount; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        const radius = Math.random() * 200 + 50;
        const hue = Math.random() * 60 + 200;

        const gradient = ctx.createRadialGradient(x, y, 0, x, y, radius);
        gradient.addColorStop(0, `hsla(${hue}, 70%, 30%, 0.15)`);
        gradient.addColorStop(0.5, `hsla(${hue}, 60%, 25%, 0.08)`);
        gradient.addColorStop(1, 'rgba(0, 0, 0, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(x, y, radius, 0, Math.PI * 2);
        ctx.fill();
      }

      return canvas.toDataURL();
    },

    getCityLightsData() {
      return [
        { name: '北京', value: [116.46, 39.92, 0] },
        { name: '上海', value: [121.48, 31.22, 0] },
        { name: '广州', value: [113.23, 23.16, 0] },
        { name: '深圳', value: [114.07, 22.62, 0] },
        { name: '成都', value: [104.07, 30.67, 0] },
        { name: '杭州', value: [120.19, 30.26, 0] },
        { name: '武汉', value: [114.31, 30.52, 0] },
        { name: '西安', value: [108.95, 34.27, 0] },
        { name: '重庆', value: [106.54, 29.59, 0] },
        { name: '南京', value: [118.78, 32.04, 0] },
        { name: '东京', value: [139.69, 35.68, 0] },
        { name: '纽约', value: [-74.00, 40.71, 0] },
        { name: '伦敦', value: [-0.13, 51.51, 0] },
        { name: '巴黎', value: [2.35, 48.86, 0] },
        { name: '悉尼', value: [151.21, -33.87, 0] },
        { name: '迪拜', value: [55.27, 25.20, 0] },
        { name: '新加坡', value: [103.82, 1.35, 0] },
        { name: '莫斯科', value: [37.62, 55.75, 0] }
      ];
    },

    getFlightLinesData() {
      return [
        {
          coords: [[116.46, 39.92], [-74.00, 40.71]],
          lineStyle: { color: '#4fc3f7' }
        },
        {
          coords: [[116.46, 39.92], [-0.13, 51.51]],
          lineStyle: { color: '#81c784' }
        },
        {
          coords: [[116.46, 39.92], [139.69, 35.68]],
          lineStyle: { color: '#ffb74d' }
        },
        {
          coords: [[121.48, 31.22], [103.82, 1.35]],
          lineStyle: { color: '#ba68c8' }
        },
        {
          coords: [[116.46, 39.92], [55.27, 25.20]],
          lineStyle: { color: '#4dd0e1' }
        }
      ];
    },

    handleResize() {
      if (this.chart) {
        this.chart.resize();
      }
    }
  }
};
</script>

<style lang="stylus" scoped>
.globe-container {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  z-index: 0;
}
</style>
