<template>
  <div class="globe-wrapper">
    <div class="stars"></div>
    <div class="globe-container">
      <div class="globe-perspective">
        <div class="globe" :style="globeTransform">
          <canvas ref="earthCanvas" class="earth-surface"></canvas>
          <canvas ref="nightCanvas" class="night-surface"></canvas>
          <div class="atmosphere"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Globe3D',
  data() {
    return {
      rotationY: 0,
      rotationX: 0.3,
      animationId: null
    };
  },
  computed: {
    globeTransform() {
      return {
        transform: `rotateX(${this.rotationX}rad) rotateY(${this.rotationY}rad)`
      };
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.initialize();
      this.startAnimation();
    });
  },
  beforeUnmount() {
    this.stopAnimation();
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

      this.drawSimpleContinents(ctx, width, height);
    },

    drawSimpleContinents(ctx, width, height) {
      const continents = [
        {
          color: '#2a5a35',
          x: width * 0.05,
          y: height * 0.1,
          w: width * 0.12,
          h: height * 0.3
        },
        {
          color: '#3a6a45',
          x: width * 0.25,
          y: height * 0.15,
          w: width * 0.08,
          h: height * 0.12
        },
        {
          color: '#2a5a35',
          x: width * 0.25,
          y: height * 0.35,
          w: width * 0.06,
          h: height * 0.25
        },
        {
          color: '#3a6a45',
          x: width * 0.42,
          y: height * 0.08,
          w: width * 0.18,
          h: height * 0.25
        },
        {
          color: '#2a5a35',
          x: width * 0.7,
          y: height * 0.12,
          w: width * 0.18,
          h: height * 0.28
        },
        {
          color: '#3a6a45',
          x: width * 0.8,
          y: height * 0.52,
          w: width * 0.12,
          h: height * 0.12
        }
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
    },

    drawNight() {
      const canvas = this.$refs.nightCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      const width = 512;
      const height = 256;
      canvas.width = width;
      canvas.height = height;

      ctx.fillStyle = 'rgba(0, 5, 15, 0.9)';
      ctx.fillRect(0, 0, width, height);

      const cities = [
        { x: width * 0.75, y: height * 0.35, size: 15, intensity: 1 },
        { x: width * 0.78, y: height * 0.38, size: 12, intensity: 0.9 },
        { x: width * 0.45, y: height * 0.32, size: 14, intensity: 0.95 },
        { x: width * 0.48, y: height * 0.35, size: 10, intensity: 0.8 },
        { x: width * 0.22, y: height * 0.3, size: 12, intensity: 0.85 },
        { x: width * 0.25, y: height * 0.32, size: 10, intensity: 0.8 },
        { x: width * 0.08, y: height * 0.25, size: 8, intensity: 0.7 }
      ];

      cities.forEach(city => {
        const gradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, city.size * 2
        );
        gradient.addColorStop(0, `rgba(255, 240, 150, ${city.intensity})`);
        gradient.addColorStop(0.3, `rgba(255, 200, 100, ${city.intensity * 0.6})`);
        gradient.addColorStop(0.6, `rgba(255, 150, 50, ${city.intensity * 0.2})`);
        gradient.addColorStop(1, 'rgba(255, 100, 50, 0)');

        ctx.fillStyle = gradient;
        ctx.beginPath();
        ctx.arc(city.x, city.y, city.size * 2, 0, Math.PI * 2);
        ctx.fill();
      });
    },

    startAnimation() {
      const animate = () => {
        this.rotationY += 0.003;
        this.animationId = requestAnimationFrame(animate);
      };
      animate();
    },

    stopAnimation() {
      if (this.animationId) {
        cancelAnimationFrame(this.animationId);
        this.animationId = null;
      }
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
  background-color: transparent;
}

.globe-container {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 400px;
}

.globe-perspective {
  width: 100%;
  height: 100%;
  perspective: 800px;
}

.globe {
  width: 300px;
  height: 300px;
  position: relative;
  margin: 50px auto;
  transform-style: preserve-3d;
}

.earth-surface {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 
    inset -20px -20px 40px rgba(0, 0, 0, 0.6),
    inset 10px 10px 25px rgba(100, 150, 255, 0.15),
    0 0 40px rgba(60, 100, 200, 0.3);
}

.night-surface {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  mix-blend-mode: screen;
  opacity: 0.7;
}

.atmosphere {
  position: absolute;
  width: 110%;
  height: 110%;
  top: -5%;
  left: -5%;
  border-radius: 50%;
  background: radial-gradient(
    circle at 30% 30%,
    rgba(100, 180, 255, 0.25),
    rgba(50, 120, 200, 0.08) 50%,
    transparent 70%
  );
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
  }
}
</style>
