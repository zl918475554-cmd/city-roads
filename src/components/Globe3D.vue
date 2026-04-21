<template>
  <div class="globe-wrapper">
    <div class="stars"></div>
    <div class="globe-container">
      <div class="globe">
        <div class="globe-surface">
          <canvas ref="earthCanvas" class="earth-canvas"></canvas>
        </div>
        <div class="globe-night">
          <canvas ref="nightCanvas" class="night-canvas"></canvas>
        </div>
        <div class="atmosphere"></div>
        <div class="rotation-mask"></div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Globe3D',
  data() {
    return {
      rotationOffset: 0
    };
  },
  mounted() {
    this.$nextTick(() => {
      this.initialize();
    });
  },
  methods: {
    initialize() {
      this.drawEarth();
      this.drawNight();
    },

    drawEarth() {
      const canvas = this.$refs.earthCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      const width = 512;
      const height = 256;
      canvas.width = width;
      canvas.height = height;

      const gradient = ctx.createLinearGradient(0, 0, 0, height);
      gradient.addColorStop(0, '#0a2a4a');
      gradient.addColorStop(0.5, '#0d3a5a');
      gradient.addColorStop(1, '#0a2a4a');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, width, height);

      this.drawContinents(ctx, width, height);
    },

    drawContinents(ctx, width, height) {
      const continents = [
        { color: '#2a5a35', x: width * 0.05, y: height * 0.1, w: width * 0.12, h: height * 0.3 },
        { color: '#3a6a45', x: width * 0.25, y: height * 0.15, w: width * 0.08, h: height * 0.12 },
        { color: '#2a5a35', x: width * 0.25, y: height * 0.35, w: width * 0.06, h: height * 0.25 },
        { color: '#3a6a45', x: width * 0.42, y: height * 0.08, w: width * 0.18, h: height * 0.25 },
        { color: '#2a5a35', x: width * 0.7, y: height * 0.12, w: width * 0.18, h: height * 0.28 },
        { color: '#3a6a45', x: width * 0.8, y: height * 0.52, w: width * 0.12, h: height * 0.12 }
      ];

      continents.forEach(cont => {
        ctx.fillStyle = cont.color;
        ctx.strokeStyle = '#1a3a25';
        ctx.lineWidth = 1;

        ctx.beginPath();
        ctx.ellipse(
          cont.x + cont.w / 2,
          cont.y + cont.h / 2,
          cont.w / 2,
          cont.h / 2,
          0, 0, Math.PI * 2
        );
        ctx.fill();
        ctx.stroke();
      });

      for (let i = 0; i < 15; i++) {
        const x = (width * 0.65) + (i * 30);
        const y = height * 0.35 + Math.sin(i * 0.5) * 20;
        ctx.fillStyle = '#2a5a35';
        ctx.fillRect(x, y, 25, 25);
      }
    },

    drawNight() {
      const canvas = this.$refs.nightCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      const width = 512;
      const height = 256;
      canvas.width = width;
      canvas.height = height;

      ctx.fillStyle = 'rgba(0, 5, 15, 0.95)';
      ctx.fillRect(0, 0, width, height);

      const cities = [
        { x: width * 0.75, y: height * 0.35, size: 18, intensity: 1 },
        { x: width * 0.78, y: height * 0.38, size: 15, intensity: 0.9 },
        { x: width * 0.72, y: height * 0.40, size: 12, intensity: 0.8 },
        { x: width * 0.45, y: height * 0.32, size: 16, intensity: 0.95 },
        { x: width * 0.48, y: height * 0.35, size: 12, intensity: 0.8 },
        { x: width * 0.22, y: height * 0.3, size: 14, intensity: 0.85 },
        { x: width * 0.25, y: height * 0.32, size: 10, intensity: 0.8 },
        { x: width * 0.08, y: height * 0.25, size: 8, intensity: 0.7 },
        { x: width * 0.60, y: height * 0.20, size: 10, intensity: 0.75 }
      ];

      cities.forEach(city => {
        const gradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, city.size * 2.5
        );
        gradient.addColorStop(0, `rgba(255, 250, 200, ${city.intensity})`);
        gradient.addColorStop(0.2, `rgba(255, 230, 150, ${city.intensity * 0.7})`);
        gradient.addColorStop(0.5, `rgba(255, 200, 100, ${city.intensity * 0.3})`);
        gradient.addColorStop(1, 'rgba(255, 150, 50, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(city.x, city.y, city.size * 2.5, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = `rgba(255, 255, 220, ${city.intensity})`;
        ctx.beginPath();
        ctx.arc(city.x, city.y, city.size * 0.4, 0, Math.PI * 2);
        ctx.fill();
      });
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
  background: linear-gradient(to bottom, #000510, #0a0a20, #050515);
  z-index: 1;
  overflow: hidden;
}

.stars {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: radial-gradient(2px 2px at 20px 30px, white, transparent);
  background-size: 200px 200px;
  animation: twinkle 3s infinite alternate;
}

@keyframes twinkle {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.globe-container {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 400px;
}

.globe {
  width: 300px;
  height: 300px;
  position: relative;
  margin: 50px auto;
  border-radius: 50%;
  overflow: hidden;
  box-shadow: 
    inset -25px -25px 50px rgba(0, 0, 0, 0.7),
    inset 15px 15px 30px rgba(100, 150, 255, 0.15),
    0 0 60px rgba(60, 100, 200, 0.4);
}

.globe-surface {
  position: absolute;
  width: 200%;
  height: 100%;
  animation: rotateGlobe 60s linear infinite;
}

@keyframes rotateGlobe {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

.earth-canvas {
  width: 50%;
  height: 100%;
  object-fit: cover;
  float: left;
}

.globe-night {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  animation: nightPulse 8s ease-in-out infinite;
}

.night-canvas {
  width: 100%;
  height: 100%;
  object-fit: cover;
  mix-blend-mode: screen;
  opacity: 0.6;
}

@keyframes nightPulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 0.7; }
}

.atmosphere {
  position: absolute;
  top: -10%;
  left: -10%;
  width: 120%;
  height: 120%;
  border-radius: 50%;
  background: radial-gradient(
    circle at 35% 30%,
    rgba(100, 180, 255, 0.3),
    rgba(50, 120, 200, 0.1) 50%,
    transparent 70%
  );
  pointer-events: none;
  animation: atmosphereGlow 4s ease-in-out infinite;
}

@keyframes atmosphereGlow {
  0%, 100% { 
    background: radial-gradient(
      circle at 35% 30%,
      rgba(100, 180, 255, 0.3),
      rgba(50, 120, 200, 0.1) 50%,
      transparent 70%
    );
  }
  50% { 
    background: radial-gradient(
      circle at 38% 32%,
      rgba(100, 180, 255, 0.35),
      rgba(50, 120, 200, 0.15) 50%,
      transparent 70%
    );
  }
}

.rotation-mask {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  box-shadow: 
    inset -30px -30px 60px rgba(0, 0, 0, 0.8),
    inset 20px 20px 40px rgba(100, 150, 255, 0.1);
  pointer-events: none;
}

@media (max-width: 768px) {
  .globe-container {
    width: 300px;
    height: 300px;
  }
  .globe {
    width: 250px;
    height: 250px;
    margin: 25px auto;
  }
}
</style>
