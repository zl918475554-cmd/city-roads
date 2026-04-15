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
      isInitialized: false
    };
  },
  mounted() {
    this.initScene();
  },
  beforeUnmount() {
    this.dispose();
  },
  methods: {
    initScene() {
      try {
        const container = this.$refs.container;
        const canvas = this.$refs.canvas;
        
        if (!container || !canvas) {
          console.error('Container or canvas not found');
          return;
        }
        
        const width = window.innerWidth;
        const height = window.innerHeight;
        
        this.scene = new THREE.Scene();
        
        this.camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 1000);
        this.camera.position.z = 3;
        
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
        
        window.addEventListener('resize', this.onWindowResize);
        
        this.isInitialized = true;
        this.animate();
        
        console.log('Earth3D initialized successfully');
      } catch (error) {
        console.error('Error initializing Earth3D:', error);
      }
    },
    
    createEarth() {
      const geometry = new THREE.SphereGeometry(1, 64, 64);
      
      const dayTexture = this.createDayTexture();
      const nightTexture = this.createNightTexture();
      
      const material = new THREE.ShaderMaterial({
        uniforms: {
          dayTexture: { value: dayTexture },
          nightTexture: { value: nightTexture },
          sunDirection: { value: new THREE.Vector3(1, 0.3, 0.5).normalize() }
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
            
            float transition = smoothstep(-0.15, 0.25, intensity);
            
            vec4 finalColor = mix(nightColor, dayColor, transition);
            
            float fresnel = pow(1.0 - max(0.0, dot(normal, vec3(0.0, 0.0, 1.0))), 3.0);
            finalColor.rgb += fresnel * vec3(0.1, 0.15, 0.3);
            
            gl_FragColor = finalColor;
          }
        `
      });
      
      this.earth = new THREE.Mesh(geometry, material);
      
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
      canvas.width = 1024;
      canvas.height = 512;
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
      this.drawContinentSimple(ctx, 100, 75, 150, 100, '#2d5a3d');
      this.drawContinentSimple(ctx, 75, 200, 100, 150, '#2d5a3d');
      
      ctx.fillStyle = '#3d6a4d';
      this.drawContinentSimple(ctx, 450, 90, 125, 90, '#3d6a4d');
      this.drawContinentSimple(ctx, 475, 225, 90, 175, '#3d6a4d');
      
      ctx.fillStyle = '#4d7a5d';
      this.drawContinentSimple(ctx, 600, 50, 250, 200, '#4d7a5d');
      
      ctx.fillStyle = '#3d6a4d';
      this.drawContinentSimple(ctx, 800, 75, 150, 100, '#3d6a4d');
      
      ctx.fillStyle = '#8B7355';
      this.drawContinentSimple(ctx, 800, 350, 100, 75, '#8B7355');
      
      ctx.fillStyle = '#e8e8e8';
      ctx.fillRect(0, 450, canvas.width, 62);
      
      const texture = new THREE.CanvasTexture(canvas);
      texture.wrapS = THREE.RepeatWrapping;
      texture.wrapT = THREE.ClampToEdgeWrapping;
      return texture;
    },
    
    createNightTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 1024;
      canvas.height = 512;
      const ctx = canvas.getContext('2d');
      
      ctx.fillStyle = '#0a0a15';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      
      ctx.fillStyle = '#050510';
      this.drawContinentSimple(ctx, 100, 75, 150, 100, '#050510');
      this.drawContinentSimple(ctx, 75, 200, 100, 150, '#050510');
      this.drawContinentSimple(ctx, 450, 90, 125, 90, '#050510');
      this.drawContinentSimple(ctx, 475, 225, 90, 175, '#050510');
      this.drawContinentSimple(ctx, 600, 50, 250, 200, '#050510');
      this.drawContinentSimple(ctx, 800, 75, 150, 100, '#050510');
      
      this.drawCityLights(ctx);
      
      const texture = new THREE.CanvasTexture(canvas);
      texture.wrapS = THREE.RepeatWrapping;
      texture.wrapT = THREE.ClampToEdgeWrapping;
      return texture;
    },
    
    drawContinentSimple(ctx, x, y, width, height, color) {
      ctx.fillStyle = color;
      ctx.beginPath();
      
      const centerX = x + width / 2;
      const centerY = y + height / 2;
      const segments = 12;
      
      for (let i = 0; i <= segments; i++) {
        const angle = (i / segments) * Math.PI * 2;
        const radiusX = width / 2 * (0.85 + Math.sin(i * 0.7) * 0.15);
        const radiusY = height / 2 * (0.85 + Math.cos(i * 0.5) * 0.15);
        
        const px = centerX + Math.cos(angle) * radiusX;
        const py = centerY + Math.sin(angle) * radiusY;
        
        if (i === 0) {
          ctx.moveTo(px, py);
        } else {
          ctx.lineTo(px, py);
        }
      }
      
      ctx.closePath();
      ctx.fill();
    },
    
    drawCityLights(ctx) {
      const cities = [
        { x: 700, y: 175, density: 0.9, name: 'China' },
        { x: 725, y: 160, density: 0.95, name: 'Beijing' },
        { x: 710, y: 190, density: 0.98, name: 'Shanghai' },
        { x: 690, y: 200, density: 0.9, name: 'Guangzhou' },
        { x: 750, y: 175, density: 0.8, name: 'Japan' },
        { x: 760, y: 170, density: 0.95, name: 'Tokyo' },
        { x: 500, y: 140, density: 0.9, name: 'Europe' },
        { x: 490, y: 130, density: 0.95, name: 'London' },
        { x: 510, y: 135, density: 0.95, name: 'Paris' },
        { x: 525, y: 140, density: 0.9, name: 'Berlin' },
        { x: 150, y: 150, density: 0.9, name: 'North America' },
        { x: 150, y: 150, density: 0.95, name: 'New York' },
        { x: 125, y: 175, density: 0.9, name: 'Los Angeles' },
      ];
      
      cities.forEach(city => {
        this.drawCityCluster(ctx, city.x, city.y, city.density);
      });
    },
    
    drawCityCluster(ctx, centerX, centerY, density) {
      const baseRadius = 8 + density * 15;
      
      const gradient = ctx.createRadialGradient(
        centerX, centerY, 0,
        centerX, centerY, baseRadius * 2
      );
      gradient.addColorStop(0, `rgba(255, 200, 100, ${0.4 * density})`);
      gradient.addColorStop(0.5, `rgba(255, 180, 80, ${0.2 * density})`);
      gradient.addColorStop(1, 'rgba(255, 150, 50, 0)');
      
      ctx.fillStyle = gradient;
      ctx.beginPath();
      ctx.arc(centerX, centerY, baseRadius * 2, 0, Math.PI * 2);
      ctx.fill();
      
      const lightCount = Math.floor(30 + density * 80);
      
      for (let i = 0; i < lightCount; i++) {
        const angle = Math.random() * Math.PI * 2;
        const distance = Math.random() * baseRadius;
        const x = centerX + Math.cos(angle) * distance;
        const y = centerY + Math.sin(angle) * distance;
        
        const brightness = 0.4 + Math.random() * 0.6;
        const size = 0.5 + Math.random() * 1.5;
        
        ctx.fillStyle = `rgba(255, 220, 150, ${brightness * density})`;
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }
    },
    
    createLights() {
      const ambientLight = new THREE.AmbientLight(0x444444, 0.5);
      this.scene.add(ambientLight);
      
      const sunLight = new THREE.DirectionalLight(0xffffff, 1.2);
      sunLight.position.set(5, 2, 3);
      this.scene.add(sunLight);
      
      const fillLight = new THREE.DirectionalLight(0x4488ff, 0.3);
      fillLight.position.set(-5, 0, -5);
      this.scene.add(fillLight);
    },
    
    createStars() {
      const starGeometry = new THREE.BufferGeometry();
      const starCount = 2000;
      const positions = new Float32Array(starCount * 3);
      const colors = new Float32Array(starCount * 3);
      const sizes = new Float32Array(starCount);
      
      for (let i = 0; i < starCount; i++) {
        const radius = 30 + Math.random() * 30;
        const theta = Math.random() * Math.PI * 2;
        const phi = Math.acos(2 * Math.random() - 1);
        
        positions[i * 3] = radius * Math.sin(phi) * Math.cos(theta);
        positions[i * 3 + 1] = radius * Math.sin(phi) * Math.sin(theta);
        positions[i * 3 + 2] = radius * Math.cos(phi);
        
        colors[i * 3] = 1.0;
        colors[i * 3 + 1] = 1.0;
        colors[i * 3 + 2] = 1.0;
        
        sizes[i] = 0.1 + Math.random() * 0.3;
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
      if (!this.camera || !this.renderer) return;
      
      const width = window.innerWidth;
      const height = window.innerHeight;
      
      this.camera.aspect = width / height;
      this.camera.updateProjectionMatrix();
      this.renderer.setSize(width, height);
    },
    
    dispose() {
      if (this.animationId) {
        cancelAnimationFrame(this.animationId);
      }
      
      window.removeEventListener('resize', this.onWindowResize);
      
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
