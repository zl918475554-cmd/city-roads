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
      default: 0.3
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
      baseTextureCanvas: null,
      nightTextureCanvas: null,
      envTextureCanvas: null
    };
  },
  mounted() {
    this.createTextures();
    this.$nextTick(() => {
      this.initChart();
    });
    window.addEventListener('resize', this.handleResize);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize);
    if (this.chart) {
      this.chart.dispose();
      this.chart = null;
    }
  },
  methods: {
    createTextures() {
      this.baseTextureCanvas = this.createEarthTexture();
      this.nightTextureCanvas = this.createNightLightsTexture();
      this.envTextureCanvas = this.createStarfieldTexture();
    },

    createEarthTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      const oceanGradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
      oceanGradient.addColorStop(0, '#0a2a4a');
      oceanGradient.addColorStop(0.3, '#0d3a5a');
      oceanGradient.addColorStop(0.5, '#104a6a');
      oceanGradient.addColorStop(0.7, '#0d3a5a');
      oceanGradient.addColorStop(1, '#0a2a4a');
      ctx.fillStyle = oceanGradient;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      this.drawSimplifiedContinents(ctx, canvas.width, canvas.height);

      return canvas;
    },

    drawSimplifiedContinents(ctx, width, height) {
      const continents = [
        {
          color: '#2d5a3a',
          points: [
            [100, 100], [200, 80], [300, 100], [350, 150],
            [330, 250], [280, 320], [200, 380], [150, 400],
            [120, 350], [100, 280], [120, 200], [100, 150]
          ]
        },
        {
          color: '#3a6a4a',
          points: [
            [520, 160], [600, 150], [640, 180], [630, 260],
            [580, 300], [530, 280], [510, 220], [520, 180]
          ]
        },
        {
          color: '#2d5a3a',
          points: [
            [520, 370], [580, 360], [600, 390], [590, 500],
            [560, 620], [520, 640], [500, 580], [505, 480],
            [515, 410]
          ]
        },
        {
          color: '#3a6a4a',
          points: [
            [850, 90], [950, 70], [1050, 80], [1150, 100],
            [1200, 150], [1180, 220], [1120, 280], [1020, 300],
            [920, 270], [870, 220], [840, 160], [850, 120]
          ]
        },
        {
          color: '#2d5a3a',
          points: [
            [1450, 130], [1550, 100], [1650, 110], [1750, 140],
            [1800, 200], [1780, 300], [1700, 380], [1600, 410],
            [1500, 390], [1450, 340], [1430, 280], [1440, 200],
            [1450, 160]
          ]
        },
        {
          color: '#3a6a4a',
          points: [
            [1650, 550], [1750, 520], [1850, 530], [1900, 580],
            [1880, 650], [1800, 680], [1700, 670], [1650, 630],
            [1640, 590]
          ]
        }
      ];

      continents.forEach(continent => {
        ctx.fillStyle = continent.color;
        ctx.strokeStyle = '#1a3a25';
        ctx.lineWidth = 2;
        ctx.beginPath();

        const scaleX = width / 2048;
        const scaleY = height / 1024;

        ctx.moveTo(continent.points[0][0] * scaleX, continent.points[0][1] * scaleY);
        for (let i = 1; i < continent.points.length; i++) {
          ctx.lineTo(continent.points[i][0] * scaleX, continent.points[i][1] * scaleY);
        }
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      });
    },

    createNightLightsTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = 'rgba(0, 0, 0, 1)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      const cities = [
        { x: 180, y: 200, size: 35, intensity: 1.0 },
        { x: 220, y: 220, size: 30, intensity: 0.9 },
        { x: 150, y: 250, size: 25, intensity: 0.8 },
        { x: 560, y: 210, size: 30, intensity: 0.9 },
        { x: 540, y: 230, size: 25, intensity: 0.8 },
        { x: 1050, y: 160, size: 40, intensity: 1.0 },
        { x: 1100, y: 180, size: 35, intensity: 0.95 },
        { x: 1000, y: 200, size: 32, intensity: 0.9 },
        { x: 1150, y: 220, size: 28, intensity: 0.85 },
        { x: 950, y: 180, size: 25, intensity: 0.8 },
        { x: 1550, y: 200, size: 45, intensity: 1.0 },
        { x: 1600, y: 220, size: 40, intensity: 0.95 },
        { x: 1500, y: 250, size: 35, intensity: 0.9 },
        { x: 1650, y: 280, size: 32, intensity: 0.85 },
        { x: 1480, y: 300, size: 28, intensity: 0.8 },
        { x: 1700, y: 240, size: 25, intensity: 0.75 },
        { x: 1750, y: 260, size: 22, intensity: 0.7 },
        { x: 1780, y: 600, size: 28, intensity: 0.8 },
        { x: 1700, y: 620, size: 22, intensity: 0.7 },
        { x: 550, y: 480, size: 25, intensity: 0.75 },
        { x: 530, y: 520, size: 20, intensity: 0.65 }
      ];

      cities.forEach(city => {
        const x = (city.x / 2048) * canvas.width;
        const y = (city.y / 1024) * canvas.height;

        const gradient = ctx.createRadialGradient(x, y, 0, x, y, city.size);
        gradient.addColorStop(0, `rgba(255, 240, 150, ${city.intensity})`);
        gradient.addColorStop(0.2, `rgba(255, 220, 100, ${city.intensity * 0.8})`);
        gradient.addColorStop(0.5, `rgba(255, 180, 50, ${city.intensity * 0.4})`);
        gradient.addColorStop(1, 'rgba(255, 150, 50, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(x, y, city.size, 0, Math.PI * 2);
        ctx.fill();
      });

      return canvas;
    },

    createStarfieldTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#050510';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      const starCount = 8000;
      for (let i = 0; i < starCount; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        const size = Math.random() * 2 + 0.5;
        const opacity = Math.random() * 0.9 + 0.1;

        ctx.fillStyle = `rgba(255, 255, 255, ${opacity})`;
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }

      const nebulaCount = 15;
      for (let i = 0; i < nebulaCount; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        const radius = Math.random() * 150 + 50;
        const hue = Math.random() * 60 + 200;

        const gradient = ctx.createRadialGradient(x, y, 0, x, y, radius);
        gradient.addColorStop(0, `hsla(${hue}, 60%, 25%, 0.12)`);
        gradient.addColorStop(0.5, `hsla(${hue}, 50%, 20%, 0.06)`);
        gradient.addColorStop(1, 'rgba(0, 0, 0, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(x, y, radius, 0, Math.PI * 2);
        ctx.fill();
      }

      return canvas;
    },

    initChart() {
      const container = this.$refs.globeContainer;
      if (!container) {
        console.error('Globe container not found');
        return;
      }

      if (this.chart) {
        this.chart.dispose();
      }

      this.chart = echarts.init(container);

      const option = {
        backgroundColor: 'transparent',
        globe: {
          baseTexture: this.baseTextureCanvas,
          heightTexture: null,
          displacementScale: 0,
          globeRadius: 100,
          globeOuterRadius: 150,
          environment: this.envTextureCanvas,
          shading: 'color',
          atmosphere: {
            show: true,
            offset: 10,
            color: '#4a90d9'
          },
          light: {
            main: {
              intensity: 2,
              shadow: false,
              alpha: 40,
              beta: -30
            },
            ambient: {
              intensity: 0.4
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
            panSensitivity: 0,
            animation: true,
            animationDurationUpdate: 1000
          },
          layers: [
            {
              type: 'blend',
              blendTo: 'emission',
              texture: this.nightTextureCanvas,
              intensity: 1.5,
              show: true
            }
          ]
        },
        series: [
          {
            type: 'scatter3D',
            coordinateSystem: 'globe',
            symbol: 'circle',
            symbolSize: 10,
            itemStyle: {
              color: '#fff59d',
              opacity: 0.9
            },
            label: {
              show: false
            },
            data: [
              { name: '北京', value: [116.46, 39.92, 2] },
              { name: '上海', value: [121.48, 31.22, 2] },
              { name: '广州', value: [113.23, 23.16, 2] },
              { name: '深圳', value: [114.07, 22.62, 2] },
              { name: '成都', value: [104.07, 30.67, 2] },
              { name: '杭州', value: [120.19, 30.26, 2] },
              { name: '武汉', value: [114.31, 30.52, 2] },
              { name: '西安', value: [108.95, 34.27, 2] },
              { name: '重庆', value: [106.54, 29.59, 2] },
              { name: '南京', value: [118.78, 32.04, 2] },
              { name: '东京', value: [139.69, 35.68, 2] },
              { name: '纽约', value: [-74.00, 40.71, 2] },
              { name: '伦敦', value: [-0.13, 51.51, 2] },
              { name: '巴黎', value: [2.35, 48.86, 2] },
              { name: '悉尼', value: [151.21, -33.87, 2] },
              { name: '迪拜', value: [55.27, 25.20, 2] },
              { name: '新加坡', value: [103.82, 1.35, 2] },
              { name: '莫斯科', value: [37.62, 55.75, 2] }
            ]
          }
        ]
      };

      try {
        this.chart.setOption(option);
      } catch (error) {
        console.error('Error initializing globe chart:', error);
      }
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
  position: fixed;
  top: 0;
  left: 0;
  z-index: 1;
  background-color: #050510;
}
</style>
