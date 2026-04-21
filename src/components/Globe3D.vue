<template>
  <div class="globe-wrapper" :style="{ display: showGlobe ? 'block' : 'none' }">
    <div class="globe-container">
      <div class="stars"></div>
      <div class="globe-viewport">
        <div class="globe" :style="globeStyle">
          <div class="globe-surface">
            <canvas ref="earthCanvas" class="earth-canvas"></canvas>
          </div>
          <div class="globe-night">
            <canvas ref="nightCanvas" class="night-canvas"></canvas>
          </div>
          <div class="globe-atmosphere"></div>
        </div>
      </div>
      <div class="city-markers">
        <div 
          v-for="city in visibleCities" 
          :key="city.name"
          class="city-marker"
          :style="getCityMarkerStyle(city)"
        >
          <div class="city-light"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Globe3D',
  props: {
    autoRotateSpeed: {
      type: Number,
      default: 0.005
    },
    initialCenter: {
      type: Array,
      default: () => [104.0, 35.0]
    }
  },
  data() {
    return {
      rotationY: 0,
      rotationX: 0.2,
      animationId: null,
      isDragging: false,
      lastMouseX: 0,
      lastMouseY: 0,
      showGlobe: true,
      cities: [
        { name: '北京', lon: 116.46, lat: 39.92, size: 6 },
        { name: '上海', lon: 121.48, lat: 31.22, size: 6 },
        { name: '广州', lon: 113.23, lat: 23.16, size: 5 },
        { name: '深圳', lon: 114.07, lat: 22.62, size: 5 },
        { name: '成都', lon: 104.07, lat: 30.67, size: 5 },
        { name: '杭州', lon: 120.19, lat: 30.26, size: 5 },
        { name: '武汉', lon: 114.31, lat: 30.52, size: 5 },
        { name: '西安', lon: 108.95, lat: 34.27, size: 5 },
        { name: '重庆', lon: 106.54, lat: 29.59, size: 5 },
        { name: '南京', lon: 118.78, lat: 32.04, size: 5 },
        { name: '东京', lon: 139.69, lat: 35.68, size: 6 },
        { name: '纽约', lon: -74.00, lat: 40.71, size: 6 },
        { name: '伦敦', lon: -0.13, lat: 51.51, size: 5 },
        { name: '巴黎', lon: 2.35, lat: 48.86, size: 5 },
        { name: '悉尼', lon: 151.21, lat: -33.87, size: 5 },
        { name: '迪拜', lon: 55.27, lat: 25.20, size: 5 },
        { name: '新加坡', lon: 103.82, lat: 1.35, size: 5 },
        { name: '莫斯科', lon: 37.62, lat: 55.75, size: 5 }
      ]
    };
  },
  computed: {
    globeStyle() {
      return {
        transform: `rotateX(${this.rotationX}rad) rotateY(${this.rotationY}rad)`
      };
    },
    visibleCities() {
      return this.cities.filter(city => {
        const cityRotY = -city.lon * Math.PI / 180;
        let rotDiff = this.rotationY - cityRotY;
        while (rotDiff > Math.PI) rotDiff -= 2 * Math.PI;
        while (rotDiff < -Math.PI) rotDiff += 2 * Math.PI;
        return Math.abs(rotDiff) < Math.PI / 2;
      });
    }
  },
  mounted() {
    this.initializeCanvas();
    this.setInitialRotation();
    this.startAnimation();
    this.addEventListeners();
  },
  beforeUnmount() {
    this.stopAnimation();
    this.removeEventListeners();
  },
  methods: {
    initializeCanvas() {
      this.drawEarthTexture();
      this.drawNightTexture();
    },

    drawEarthTexture() {
      const canvas = this.$refs.earthCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      const width = 1024;
      const height = 512;
      canvas.width = width;
      canvas.height = height;

      const oceanGradient = ctx.createLinearGradient(0, 0, 0, height);
      oceanGradient.addColorStop(0, '#0a2a4a');
      oceanGradient.addColorStop(0.3, '#0d3a5a');
      oceanGradient.addColorStop(0.5, '#104a6a');
      oceanGradient.addColorStop(0.7, '#0d3a5a');
      oceanGradient.addColorStop(1, '#0a2a4a');
      ctx.fillStyle = oceanGradient;
      ctx.fillRect(0, 0, width, height);

      this.drawContinents(ctx, width, height);
      this.drawGridLines(ctx, width, height);
    },

    drawContinents(ctx, width, height) {
      const scaleX = width / 2048;
      const scaleY = height / 1024;

      const continents = [
        {
          color: '#2a5a35',
          points: [
            [100, 100], [200, 80], [300, 100], [350, 150],
            [330, 250], [280, 320], [200, 380], [150, 400],
            [120, 350], [100, 280], [120, 200], [100, 150]
          ]
        },
        {
          color: '#3a6a45',
          points: [
            [520, 160], [600, 150], [640, 180], [630, 260],
            [580, 300], [530, 280], [510, 220], [520, 180]
          ]
        },
        {
          color: '#2a5a35',
          points: [
            [520, 370], [580, 360], [600, 390], [590, 500],
            [560, 620], [520, 640], [500, 580], [505, 480],
            [515, 410]
          ]
        },
        {
          color: '#3a6a45',
          points: [
            [850, 90], [950, 70], [1050, 80], [1150, 100],
            [1200, 150], [1180, 220], [1120, 280], [1020, 300],
            [920, 270], [870, 220], [840, 160], [850, 120]
          ]
        },
        {
          color: '#2a5a35',
          points: [
            [1450, 130], [1550, 100], [1650, 110], [1750, 140],
            [1800, 200], [1780, 300], [1700, 380], [1600, 410],
            [1500, 390], [1450, 340], [1430, 280], [1440, 200],
            [1450, 160]
          ]
        },
        {
          color: '#3a6a45',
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
        ctx.lineWidth = 1.5;
        ctx.beginPath();

        ctx.moveTo(continent.points[0][0] * scaleX, continent.points[0][1] * scaleY);
        for (let i = 1; i < continent.points.length; i++) {
          ctx.lineTo(continent.points[i][0] * scaleX, continent.points[i][1] * scaleY);
        }
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      });
    },

    drawGridLines(ctx, width, height) {
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.05)';
      ctx.lineWidth = 0.5;

      for (let i = 0; i <= 12; i++) {
        const y = (height / 12) * i;
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(width, y);
        ctx.stroke();
      }

      for (let i = 0; i <= 24; i++) {
        const x = (width / 24) * i;
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, height);
        ctx.stroke();
      }
    },

    drawNightTexture() {
      const canvas = this.$refs.nightCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      const width = 1024;
      const height = 512;
      canvas.width = width;
      canvas.height = height;

      ctx.fillStyle = 'rgba(0, 5, 15, 0.95)';
      ctx.fillRect(0, 0, width, height);

      const cities = [
        { x: 180, y: 200, size: 25, intensity: 1.0 },
        { x: 220, y: 220, size: 20, intensity: 0.9 },
        { x: 560, y: 210, size: 22, intensity: 0.9 },
        { x: 1050, y: 160, size: 30, intensity: 1.0 },
        { x: 1100, y: 180, size: 25, intensity: 0.95 },
        { x: 1000, y: 200, size: 22, intensity: 0.9 },
        { x: 950, y: 180, size: 18, intensity: 0.8 },
        { x: 1550, y: 200, size: 35, intensity: 1.0 },
        { x: 1600, y: 220, size: 30, intensity: 0.95 },
        { x: 1500, y: 250, size: 25, intensity: 0.9 },
        { x: 1480, y: 300, size: 20, intensity: 0.8 },
        { x: 1780, y: 600, size: 20, intensity: 0.8 }
      ];

      const scaleX = width / 2048;
      const scaleY = height / 1024;

      cities.forEach(city => {
        const x = city.x * scaleX;
        const y = city.y * scaleY;
        const size = city.size * Math.min(scaleX, scaleY);

        const gradient = ctx.createRadialGradient(x, y, 0, x, y, size * 2);
        gradient.addColorStop(0, `rgba(255, 240, 150, ${city.intensity * 0.8})`);
        gradient.addColorStop(0.3, `rgba(255, 220, 100, ${city.intensity * 0.5})`);
        gradient.addColorStop(0.6, `rgba(255, 180, 50, ${city.intensity * 0.2})`);
        gradient.addColorStop(1, 'rgba(255, 150, 50, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(x, y, size * 2, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = `rgba(255, 255, 200, ${city.intensity})`;
        ctx.beginPath();
        ctx.arc(x, y, size * 0.3, 0, Math.PI * 2);
        ctx.fill();
      });
    },

    setInitialRotation() {
      this.rotationY = -this.initialCenter[0] * Math.PI / 180;
      this.rotationX = (90 - this.initialCenter[1]) * Math.PI / 180;
    },

    startAnimation() {
      const animate = () => {
        if (!this.isDragging) {
          this.rotationY += this.autoRotateSpeed;
        }
        this.animationId = requestAnimationFrame(animate);
      };
      animate();
    },

    stopAnimation() {
      if (this.animationId) {
        cancelAnimationFrame(this.animationId);
        this.animationId = null;
      }
    },

    addEventListeners() {
      const container = document.querySelector('.globe-container');
      if (container) {
        container.addEventListener('mousedown', this.onMouseDown);
        container.addEventListener('wheel', this.onWheel, { passive: true });
      }
      document.addEventListener('mousemove', this.onMouseMove);
      document.addEventListener('mouseup', this.onMouseUp);
    },

    removeEventListeners() {
      const container = document.querySelector('.globe-container');
      if (container) {
        container.removeEventListener('mousedown', this.onMouseDown);
        container.removeEventListener('wheel', this.onWheel);
      }
      document.removeEventListener('mousemove', this.onMouseMove);
      document.removeEventListener('mouseup', this.onMouseUp);
    },

    onMouseDown(e) {
      this.isDragging = true;
      this.lastMouseX = e.clientX;
      this.lastMouseY = e.clientY;
    },

    onMouseMove(e) {
      if (!this.isDragging) return;
      const deltaX = e.clientX - this.lastMouseX;
      const deltaY = e.clientY - this.lastMouseY;
      this.rotationY += deltaX * 0.005;
      this.rotationX += deltaY * 0.005;
      this.rotationX = Math.max(-Math.PI / 3, Math.min(Math.PI / 3, this.rotationX));
      this.lastMouseX = e.clientX;
      this.lastMouseY = e.clientY;
    },

    onMouseUp() {
      this.isDragging = false;
    },

    onWheel(e) {
      const delta = e.deltaY > 0 ? 0.1 : -0.1;
      this.rotationX = Math.max(-Math.PI / 3, Math.min(Math.PI / 3, this.rotationX + delta));
    },

    getCityMarkerStyle(city) {
      const latRad = city.lat * Math.PI / 180;
      const lonRad = -city.lon * Math.PI / 180;

      const cosLat = Math.cos(latRad);
      const x = cosLat * Math.cos(lonRad + this.rotationY);
      const y = Math.sin(latRad);
      const z = cosLat * Math.sin(lonRad + this.rotationY);

      const rotatedY = y * Math.cos(this.rotationX) - z * Math.sin(this.rotationX);
      const rotatedZ = y * Math.sin(this.rotationX) + z * Math.cos(this.rotationX);

      const scale = 150;
      const perspective = 500;

      const visible = rotatedZ > -0.3;
      const opacity = visible ? Math.max(0.3, (rotatedZ + 1) / 2) : 0;

      return {
        left: `${50 + (x * scale * 100) / (perspective + rotatedZ * scale)}%`,
        top: `${50 + (rotatedY * scale * 100) / (perspective + rotatedZ * scale)}%`,
        opacity: opacity,
        transform: `scale(${0.5 + (rotatedZ + 1) / 4})`,
        zIndex: Math.floor((rotatedZ + 1) * 100)
      };
    }
  }
};
</script>

<style lang="stylus" scoped>
.globe-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  overflow: hidden;
}

.globe-container {
  position: relative;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, #000510, #0a0a20, #050515);
  overflow: hidden;
  cursor: grab;
}

.globe-container:active {
  cursor: grabbing;
}

.stars {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(2px 2px at 20px 30px, white, rgba(0,0,0,0)),
    radial-gradient(2px 2px at 40px 70px, rgba(255,255,255,0.8), rgba(0,0,0,0)),
    radial-gradient(1px 1px at 90px 40px, white, rgba(0,0,0,0)),
    radial-gradient(2px 2px at 130px 80px, rgba(255,255,255,0.6), rgba(0,0,0,0)),
    radial-gradient(1px 1px at 160px 120px, white, rgba(0,0,0,0));
  background-size: 200px 200px;
  animation: twinkle 5s infinite alternate;
}

@keyframes twinkle {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.8; }
}

.globe-viewport {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 400px;
  perspective: 800px;
}

.globe {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.1s ease-out;
}

.globe-surface {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  overflow: hidden;
  backface-visibility: visible;
  box-shadow: 
    inset -30px -30px 60px rgba(0, 0, 0, 0.6),
    inset 20px 20px 40px rgba(100, 150, 255, 0.1),
    0 0 50px rgba(60, 100, 200, 0.3);
}

.earth-canvas {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.globe-night {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  overflow: hidden;
  opacity: 0.7;
  mix-blend-mode: screen;
  animation: nightPulse 8s infinite ease-in-out;
}

@keyframes nightPulse {
  0%, 100% { opacity: 0.6; }
  50% { opacity: 0.8; }
}

.night-canvas {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.globe-atmosphere {
  position: absolute;
  width: 110%;
  height: 110%;
  top: -5%;
  left: -5%;
  border-radius: 50%;
  background: radial-gradient(
    circle at 30% 30%,
    rgba(100, 180, 255, 0.3),
    rgba(50, 120, 200, 0.1) 50%,
    transparent 70%
  );
  pointer-events: none;
  animation: atmosphereGlow 4s infinite ease-in-out;
}

@keyframes atmosphereGlow {
  0%, 100% { 
    background: radial-gradient(
      circle at 30% 30%,
      rgba(100, 180, 255, 0.3),
      rgba(50, 120, 200, 0.1) 50%,
      transparent 70%
    );
  }
  50% { 
    background: radial-gradient(
      circle at 35% 35%,
      rgba(100, 180, 255, 0.4),
      rgba(50, 120, 200, 0.15) 50%,
      transparent 70%
    );
  }
}

.city-markers {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.city-marker {
  position: absolute;
  width: 20px;
  height: 20px;
  transform: translate(-50%, -50%);
}

.city-light {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 240, 150, 1) 0%,
    rgba(255, 200, 100, 0.6) 30%,
    rgba(255, 150, 50, 0.2) 60%,
    transparent 100%
  );
  box-shadow: 0 0 10px rgba(255, 220, 100, 0.8);
  animation: cityPulse 2s infinite ease-in-out;
}

@keyframes cityPulse {
  0%, 100% { 
    transform: scale(1);
    opacity: 1;
  }
  50% { 
    transform: scale(1.3);
    opacity: 0.8;
  }
}

@media (max-width: 768px) {
  .globe-viewport {
    width: 300px;
    height: 300px;
  }
}
</style>
