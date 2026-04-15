<template>
  <div class="earth-container" ref="container">
    <canvas ref="canvas" class="earth-canvas"></canvas>
  </div>
</template>

<script>
import * as THREE from 'three';

export default {
  name: 'Earth3D',
  props: {
    visible: {
      type: Boolean,
      default: true
    }
  },
  data() {
    return {
      scene: null,
      camera: null,
      renderer: null,
      earth: null,
      animationId: null,
      rotationSpeed: 0.001,
      isInitialized: false,
      resizeObserver: null
    };
  },
  watch: {
    visible(newVal) {
      if (this.renderer) {
        this.renderer.domElement.style.display = newVal ? 'block' : 'none';
      }
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.init();
      this.animate();
    });
  },
  beforeUnmount() {
    this.dispose();
  },
  methods: {
    init() {
      const container = this.$refs.container;
      const canvas = this.$refs.canvas;
      
      if (!container || !canvas) {
        console.error('Container or canvas not found');
        return;
      }
      
      const width = container.clientWidth || window.innerWidth;
      const height = container.clientHeight || window.innerHeight;
      
      this.scene = new THREE.Scene();
      
      const aspect = width / height;
      this.camera = new THREE.PerspectiveCamera(45, aspect, 0.1, 1000);
      this.camera.position.z = 3.5;
      
      this.renderer = new THREE.WebGLRenderer({
        canvas: canvas,
        antialias: true,
        alpha: true
      });
      this.renderer.setSize(width, height);
      this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      this.renderer.setClearColor(0x000000, 0);
      
      this.createEarth();
      this.createLights();
      this.createStars();
      
      this.setupResizeObserver();
      
      this.isInitialized = true;
    },
    
    setupResizeObserver() {
      const container = this.$refs.container;
      if (!container) return;
      
      if (typeof ResizeObserver !== 'undefined') {
        this.resizeObserver = new ResizeObserver(() => {
          this.onWindowResize();
        });
        this.resizeObserver.observe(container);
      } else {
        window.addEventListener('resize', this.onWindowResize);
      }
    },
    
    createEarth() {
      const earthGeometry = new THREE.SphereGeometry(1, 64, 64);
      
      const dayTexture = this.createDayTexture();
      const nightTexture = this.createNightTexture();
      
      const earthMaterial = new THREE.ShaderMaterial({
        uniforms: {
          dayTexture: { value: dayTexture },
          nightTexture: { value: nightTexture },
          sunDirection: { value: new THREE.Vector3(1, 0, 0).normalize() }
        },
        vertexShader: `
          varying vec2 vUv;
          varying vec3 vNormal;
          varying vec3 vPosition;
          
          void main() {
            vUv = uv;
            vNormal = normalize(normalMatrix * normal);
            vPosition = (modelMatrix * vec4(position, 1.0)).xyz;
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          uniform sampler2D dayTexture;
          uniform sampler2D nightTexture;
          uniform vec3 sunDirection;
          
          varying vec2 vUv;
          varying vec3 vNormal;
          varying vec3 vPosition;
          
          void main() {
            vec3 normal = normalize(vNormal);
            float intensity = dot(normal, sunDirection);
            
            vec4 dayColor = texture2D(dayTexture, vUv);
            vec4 nightColor = texture2D(nightTexture, vUv);
            
            float transition = smoothstep(-0.2, 0.3, intensity);
            
            vec4 finalColor = mix(nightColor, dayColor, transition);
            
            float fresnel = pow(1.0 - max(0.0, dot(normal, vec3(0.0, 0.0, 1.0))), 3.0);
            finalColor.rgb += fresnel * vec3(0.1, 0.15, 0.3);
            
            gl_FragColor = finalColor;
          }
        `
      });
      
      this.earth = new THREE.Mesh(earthGeometry, earthMaterial);
      
      const chinaLongitude = 105;
      const chinaLatitude = 35;
      this.earth.rotation.y = -chinaLongitude * Math.PI / 180;
      this.earth.rotation.x = chinaLatitude * Math.PI / 180 * 0.3;
      
      this.scene.add(this.earth);
      
      const atmosphereGeometry = new THREE.SphereGeometry(1.02, 64, 64);
      const atmosphereMaterial = new THREE.ShaderMaterial({
        vertexShader: `
          varying vec3 vNormal;
          void main() {
            vNormal = normalize(normalMatrix * normal);
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          varying vec3 vNormal;
          void main() {
            float intensity = pow(0.7 - dot(vNormal, vec3(0.0, 0.0, 1.0)), 2.0);
            gl_FragColor = vec4(0.3, 0.6, 1.0, 1.0) * intensity * 0.5;
          }
        `,
        blending: THREE.AdditiveBlending,
        side: THREE.BackSide,
        transparent: true
      });
      
      const atmosphere = new THREE.Mesh(atmosphereGeometry, atmosphereMaterial);
      this.scene.add(atmosphere);
    },
    
    createDayTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');
      
      const gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
      gradient.addColorStop(0, '#1a4a6e');
      gradient.addColorStop(0.3, '#2a5a7e');
      gradient.addColorStop(0.5, '#1a4a6e');
      gradient.addColorStop(0.7, '#2a5a7e');
      gradient.addColorStop(1, '#1a4a6e');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      
      ctx.fillStyle = '#2d5a3d';
      
      this.drawContinent(ctx, 200, 150, 300, 200, '#2d5a3d');
      this.drawContinent(ctx, 150, 400, 200, 300, '#2d5a3d');
      
      this.drawContinent(ctx, 900, 180, 250, 180, '#3d6a4d');
      this.drawContinent(ctx, 950, 450, 180, 350, '#3d6a4d');
      
      this.drawContinent(ctx, 1200, 100, 500, 400, '#4d7a5d');
      
      this.drawContinent(ctx, 1600, 150, 300, 200, '#3d6a4d');
      
      this.drawContinent(ctx, 1600, 700, 200, 150, '#8B7355');
      
      ctx.fillStyle = '#e8e8e8';
      this.drawContinent(ctx, 0, 900, 2048, 124, '#e8e8e8');
      
      ctx.fillStyle = '#f0f0f0';
      this.drawContinent(ctx, 100, 50, 150, 100, '#f0f0f0');
      this.drawContinent(ctx, 1400, 50, 200, 100, '#f0f0f0');
      
      ctx.fillStyle = 'rgba(255, 255, 255, 0.1)';
      for (let i = 0; i < 50; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        const radius = 20 + Math.random() * 60;
        ctx.beginPath();
        ctx.arc(x, y, radius, 0, Math.PI * 2);
        ctx.fill();
      }
      
      const texture = new THREE.CanvasTexture(canvas);
      texture.wrapS = THREE.RepeatWrapping;
      texture.wrapT = THREE.ClampToEdgeWrapping;
      return texture;
    },
    
    createNightTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 2048;
      canvas.height = 1024;
      const ctx = canvas.getContext('2d');
      
      ctx.fillStyle = '#0a0a15';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      
      ctx.fillStyle = '#050510';
      this.drawContinent(ctx, 200, 150, 300, 200, '#050510');
      this.drawContinent(ctx, 150, 400, 200, 300, '#050510');
      this.drawContinent(ctx, 900, 180, 250, 180, '#050510');
      this.drawContinent(ctx, 950, 450, 180, 350, '#050510');
      this.drawContinent(ctx, 1200, 100, 500, 400, '#050510');
      this.drawContinent(ctx, 1600, 150, 300, 200, '#050510');
      
      this.drawCityLights(ctx);
      
      const texture = new THREE.CanvasTexture(canvas);
      texture.wrapS = THREE.RepeatWrapping;
      texture.wrapT = THREE.ClampToEdgeWrapping;
      return texture;
    },
    
    drawCityLights(ctx) {
      const cities = [
        { x: 1400, y: 350, density: 0.8, name: 'China' },
        { x: 1450, y: 320, density: 0.9, name: 'Beijing' },
        { x: 1420, y: 380, density: 0.95, name: 'Shanghai' },
        { x: 1380, y: 400, density: 0.85, name: 'Guangzhou' },
        { x: 1500, y: 350, density: 0.7, name: 'Japan' },
        { x: 1520, y: 340, density: 0.9, name: 'Tokyo' },
        { x: 1000, y: 280, density: 0.85, name: 'Europe' },
        { x: 980, y: 260, density: 0.9, name: 'London' },
        { x: 1020, y: 270, density: 0.9, name: 'Paris' },
        { x: 1050, y: 280, density: 0.85, name: 'Berlin' },
        { x: 1000, y: 300, density: 0.8, name: 'Rome' },
        { x: 350, y: 280, density: 0.8, name: 'North America' },
        { x: 300, y: 300, density: 0.9, name: 'New York' },
        { x: 250, y: 350, density: 0.85, name: 'Los Angeles' },
        { x: 280, y: 320, density: 0.8, name: 'Chicago' },
        { x: 350, y: 500, density: 0.6, name: 'South America' },
        { x: 380, y: 550, density: 0.7, name: 'Sao Paulo' },
        { x: 340, y: 480, density: 0.65, name: 'Bogota' },
        { x: 200, y: 520, density: 0.5, name: 'Mexico City' },
        { x: 1050, y: 550, density: 0.5, name: 'Africa' },
        { x: 1020, y: 520, density: 0.6, name: 'Cairo' },
        { x: 1080, y: 600, density: 0.55, name: 'Nairobi' },
        { x: 1000, y: 650, density: 0.5, name: 'Johannesburg' },
        { x: 1700, y: 380, density: 0.4, name: 'Australia' },
        { x: 1720, y: 420, density: 0.5, name: 'Sydney' },
        { x: 1680, y: 400, density: 0.45, name: 'Melbourne' },
        { x: 1550, y: 280, density: 0.6, name: 'Seoul' },
        { x: 1480, y: 360, density: 0.7, name: 'Mumbai' },
        { x: 1500, y: 340, density: 0.65, name: 'Delhi' },
        { x: 1350, y: 300, density: 0.5, name: 'Moscow' },
        { x: 1100, y: 260, density: 0.6, name: 'Istanbul' },
        { x: 950, y: 250, density: 0.55, name: 'Dublin' },
        { x: 1080, y: 250, density: 0.5, name: 'Stockholm' },
      ];
      
      cities.forEach(city => {
        this.drawCityCluster(ctx, city.x, city.y, city.density);
      });
      
      this.drawRoadNetwork(ctx, 1400, 350, 100, 80);
      this.drawRoadNetwork(ctx, 1000, 280, 80, 60);
      this.drawRoadNetwork(ctx, 300, 300, 90, 70);
      this.drawRoadNetwork(ctx, 1520, 340, 40, 30);
    },
    
    drawCityCluster(ctx, centerX, centerY, density) {
      const baseRadius = 15 + density * 25;
      
      const gradient = ctx.createRadialGradient(
        centerX, centerY, 0,
        centerX, centerY, baseRadius * 2
      );
      gradient.addColorStop(0, `rgba(255, 200, 100, ${0.3 * density})`);
      gradient.addColorStop(0.5, `rgba(255, 180, 80, ${0.15 * density})`);
      gradient.addColorStop(1, 'rgba(255, 150, 50, 0)');
      
      ctx.fillStyle = gradient;
      ctx.beginPath();
      ctx.arc(centerX, centerY, baseRadius * 2, 0, Math.PI * 2);
      ctx.fill();
      
      const lightCount = Math.floor(50 + density * 150);
      
      for (let i = 0; i < lightCount; i++) {
        const angle = Math.random() * Math.PI * 2;
        const distance = Math.random() * baseRadius;
        const x = centerX + Math.cos(angle) * distance;
        const y = centerY + Math.sin(angle) * distance;
        
        const brightness = 0.3 + Math.random() * 0.7;
        const size = 0.5 + Math.random() * 2;
        
        ctx.fillStyle = `rgba(255, ${200 + Math.random() * 55}, ${100 + Math.random() * 55}, ${brightness * density})`;
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }
      
      const majorRoads = Math.floor(3 + density * 5);
      ctx.strokeStyle = `rgba(255, 220, 150, ${0.4 * density})`;
      ctx.lineWidth = 0.5;
      
      for (let i = 0; i < majorRoads; i++) {
        const angle = (i / majorRoads) * Math.PI * 2;
        const length = baseRadius * (0.5 + Math.random() * 0.5);
        
        ctx.beginPath();
        ctx.moveTo(centerX, centerY);
        ctx.lineTo(
          centerX + Math.cos(angle) * length,
          centerY + Math.sin(angle) * length
        );
        ctx.stroke();
      }
    },
    
    drawRoadNetwork(ctx, centerX, centerY, width, height) {
      ctx.strokeStyle = 'rgba(255, 200, 120, 0.15)';
      ctx.lineWidth = 0.3;
      
      const gridSize = 8;
      
      for (let i = 0; i <= gridSize; i++) {
        const x = centerX - width / 2 + (width / gridSize) * i;
        ctx.beginPath();
        ctx.moveTo(x, centerY - height / 2);
        ctx.lineTo(x, centerY + height / 2);
        ctx.stroke();
      }
      
      for (let i = 0; i <= gridSize; i++) {
        const y = centerY - height / 2 + (height / gridSize) * i;
        ctx.beginPath();
        ctx.moveTo(centerX - width / 2, y);
        ctx.lineTo(centerX + width / 2, y);
        ctx.stroke();
      }
    },
    
    drawContinent(ctx, x, y, width, height, color) {
      ctx.fillStyle = color;
      
      ctx.beginPath();
      
      const points = [];
      const segments = 20;
      
      for (let i = 0; i <= segments; i++) {
        const angle = (i / segments) * Math.PI * 2;
        const radiusX = width / 2 * (0.8 + Math.random() * 0.4);
        const radiusY = height / 2 * (0.8 + Math.random() * 0.4);
        
        points.push({
          x: x + width / 2 + Math.cos(angle) * radiusX,
          y: y + height / 2 + Math.sin(angle) * radiusY
        });
      }
      
      ctx.moveTo(points[0].x, points[0].y);
      
      for (let i = 1; i < points.length; i++) {
        const xc = (points[i].x + points[i - 1].x) / 2;
        const yc = (points[i].y + points[i - 1].y) / 2;
        ctx.quadraticCurveTo(points[i - 1].x, points[i - 1].y, xc, yc);
      }
      
      const xc = (points[0].x + points[points.length - 1].x) / 2;
      const yc = (points[0].y + points[points.length - 1].y) / 2;
      ctx.quadraticCurveTo(points[points.length - 1].x, points[points.length - 1].y, xc, yc);
      
      ctx.closePath();
      ctx.fill();
    },
    
    createLights() {
      const ambientLight = new THREE.AmbientLight(0x333333, 0.3);
      this.scene.add(ambientLight);
      
      const sunLight = new THREE.DirectionalLight(0xffffff, 1.5);
      sunLight.position.set(5, 2, 3);
      this.scene.add(sunLight);
      
      const fillLight = new THREE.DirectionalLight(0x4488ff, 0.2);
      fillLight.position.set(-5, 0, -5);
      this.scene.add(fillLight);
    },
    
    createStars() {
      const starGeometry = new THREE.BufferGeometry();
      const starCount = 5000;
      const positions = new Float32Array(starCount * 3);
      const colors = new Float32Array(starCount * 3);
      const sizes = new Float32Array(starCount);
      
      for (let i = 0; i < starCount; i++) {
        const radius = 50 + Math.random() * 50;
        const theta = Math.random() * Math.PI * 2;
        const phi = Math.acos(2 * Math.random() - 1);
        
        positions[i * 3] = radius * Math.sin(phi) * Math.cos(theta);
        positions[i * 3 + 1] = radius * Math.sin(phi) * Math.sin(theta);
        positions[i * 3 + 2] = radius * Math.cos(phi);
        
        const colorChoice = Math.random();
        if (colorChoice < 0.7) {
          colors[i * 3] = 1.0;
          colors[i * 3 + 1] = 1.0;
          colors[i * 3 + 2] = 1.0;
        } else if (colorChoice < 0.85) {
          colors[i * 3] = 1.0;
          colors[i * 3 + 1] = 0.9;
          colors[i * 3 + 2] = 0.8;
        } else {
          colors[i * 3] = 0.8;
          colors[i * 3 + 1] = 0.9;
          colors[i * 3 + 2] = 1.0;
        }
        
        sizes[i] = 0.1 + Math.random() * 0.5;
      }
      
      starGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
      starGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
      starGeometry.setAttribute('size', new THREE.BufferAttribute(sizes, 1));
      
      const starMaterial = new THREE.ShaderMaterial({
        uniforms: {},
        vertexShader: `
          attribute float size;
          attribute vec3 color;
          varying vec3 vColor;
          
          void main() {
            vColor = color;
            vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
            gl_PointSize = size * (300.0 / -mvPosition.z);
            gl_Position = projectionMatrix * mvPosition;
          }
        `,
        fragmentShader: `
          varying vec3 vColor;
          
          void main() {
            float dist = length(gl_PointCoord - vec2(0.5));
            if (dist > 0.5) discard;
            
            float alpha = 1.0 - smoothstep(0.3, 0.5, dist);
            gl_FragColor = vec4(vColor, alpha);
          }
        `,
        transparent: true,
        blending: THREE.AdditiveBlending,
        depthWrite: false
      });
      
      const stars = new THREE.Points(starGeometry, starMaterial);
      this.scene.add(stars);
    },
    
    animate() {
      this.animationId = requestAnimationFrame(() => this.animate());
      
      if (this.earth) {
        this.earth.rotation.y += this.rotationSpeed;
      }
      
      if (this.renderer && this.scene && this.camera) {
        this.renderer.render(this.scene, this.camera);
      }
    },
    
    onWindowResize() {
      const container = this.$refs.container;
      if (!container || !this.camera || !this.renderer) return;
      
      const width = container.clientWidth || window.innerWidth;
      const height = container.clientHeight || window.innerHeight;
      
      this.camera.aspect = width / height;
      this.camera.updateProjectionMatrix();
      this.renderer.setSize(width, height);
    },
    
    dispose() {
      if (this.animationId) {
        cancelAnimationFrame(this.animationId);
      }
      
      if (this.resizeObserver) {
        this.resizeObserver.disconnect();
      } else {
        window.removeEventListener('resize', this.onWindowResize);
      }
      
      if (this.renderer) {
        this.renderer.dispose();
      }
    }
  }
};
</script>

<style scoped>
.earth-container {
  width: 100%;
  height: 100%;
  min-height: 100vh;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  background: radial-gradient(ellipse at center, #1a1a2e 0%, #0a0a15 100%);
  overflow: hidden;
}

.earth-canvas {
  width: 100% !important;
  height: 100% !important;
  display: block;
}
</style>
