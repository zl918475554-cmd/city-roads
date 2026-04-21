<template>
  <div ref="globeContainer" class="globe-container"></div>
</template>

<script>
import * as THREE from 'three';
import {OrbitControls} from 'three/examples/jsm/controls/OrbitControls.js';

export default {
  name: 'Globe',
  data() {
    return {
      scene: null,
      camera: null,
      renderer: null,
      earth: null,
      nightSide: null,
      atmosphere: null,
      cityLights: null,
      stars: null,
      animationId: null,
      controls: null,
      rotationSpeed: 0.0005
    };
  },
  mounted() {
    this.initGlobe();
    this.animate();
    window.addEventListener('resize', this.onWindowResize);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.onWindowResize);
    if (this.animationId) {
      cancelAnimationFrame(this.animationId);
    }
    if (this.renderer) {
      this.renderer.dispose();
    }
    if (this.scene) {
      this.scene.traverse((object) => {
        if (object.geometry) object.geometry.dispose();
        if (object.material) {
          if (Array.isArray(object.material)) {
            object.material.forEach(m => m.dispose());
          } else {
            object.material.dispose();
          }
        }
      });
    }
  },
  methods: {
    initGlobe() {
      const container = this.$refs.globeContainer;
      
      this.scene = new THREE.Scene();
      
      const aspect = container.clientWidth / container.clientHeight;
      this.camera = new THREE.PerspectiveCamera(45, aspect, 0.1, 1000);
      this.camera.position.z = 3;
      
      this.renderer = new THREE.WebGLRenderer({
        antialias: true,
        alpha: true
      });
      this.renderer.setSize(container.clientWidth, container.clientHeight);
      this.renderer.setPixelRatio(window.devicePixelRatio);
      this.renderer.outputColorSpace = THREE.SRGBColorSpace;
      container.appendChild(this.renderer.domElement);
      
      this.controls = new OrbitControls(this.camera, this.renderer.domElement);
      this.controls.enableDamping = true;
      this.controls.dampingFactor = 0.05;
      this.controls.enableZoom = true;
      this.controls.minDistance = 1.5;
      this.controls.maxDistance = 8;
      this.controls.autoRotate = false;
      
      this.createStars();
      this.createEarth();
      this.createAtmosphere();
      
      const sunLight = new THREE.DirectionalLight(0xffffff, 1.2);
      sunLight.position.set(5, 3, 5);
      this.scene.add(sunLight);
      
      const ambientLight = new THREE.AmbientLight(0x404040, 0.3);
      this.scene.add(ambientLight);
    },
    
    createStars() {
      const starGeometry = new THREE.BufferGeometry();
      const starVertices = [];
      const starColors = [];
      
      for (let i = 0; i < 10000; i++) {
        const x = (Math.random() - 0.5) * 2000;
        const y = (Math.random() - 0.5) * 2000;
        const z = (Math.random() - 0.5) * 2000;
        starVertices.push(x, y, z);
        
        const brightness = 0.5 + Math.random() * 0.5;
        starColors.push(brightness, brightness, brightness);
      }
      
      starGeometry.setAttribute('position', new THREE.Float32BufferAttribute(starVertices, 3));
      starGeometry.setAttribute('color', new THREE.Float32BufferAttribute(starColors, 3));
      
      const starMaterial = new THREE.PointsMaterial({
        size: 1.5,
        vertexColors: true,
        transparent: true,
        opacity: 0.8
      });
      
      this.stars = new THREE.Points(starGeometry, starMaterial);
      this.scene.add(this.stars);
    },
    
    createEarth() {
      const earthGeometry = new THREE.SphereGeometry(1, 64, 64);
      
      const earthCanvas = this.createEarthTexture();
      const earthTexture = new THREE.CanvasTexture(earthCanvas);
      
      const earthMaterial = new THREE.MeshPhongMaterial({
        map: earthTexture,
        transparent: true,
        opacity: 1.0,
        shininess: 0.1
      });
      
      this.earth = new THREE.Mesh(earthGeometry, earthMaterial);
      this.earth.rotation.y = -Math.PI / 2;
      this.scene.add(this.earth);
      
      this.createNightSide();
      this.createCityLights();
    },
    
    createEarthTexture() {
      const canvas = document.createElement('canvas');
      const width = 2048;
      const height = 1024;
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext('2d');
      
      const gradient = ctx.createLinearGradient(0, 0, 0, height);
      gradient.addColorStop(0, '#1a4a6e');
      gradient.addColorStop(0.3, '#2d6a9a');
      gradient.addColorStop(0.5, '#3498db');
      gradient.addColorStop(0.7, '#2d6a9a');
      gradient.addColorStop(1, '#1a4a6e');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, width, height);
      
      const continents = this.getContinentsPath(width, height);
      ctx.fillStyle = '#5d7a3d';
      ctx.fill(continents);
      
      ctx.strokeStyle = '#4a6230';
      ctx.lineWidth = 2;
      ctx.stroke(continents);
      
      this.addTerrainDetails(ctx, width, height);
      
      return canvas;
    },
    
    getContinentsPath(width, height) {
      const path = new Path2D();
      
      const toX = lon => (lon + 180) * width / 360;
      const toY = lat => (90 - lat) * height / 180;
      
      path.moveTo(toX(-170), toY(70));
      path.lineTo(toX(-168), toY(65));
      path.lineTo(toX(-165), toY(60));
      path.lineTo(toX(-160), toY(55));
      path.lineTo(toX(-155), toY(52));
      path.lineTo(toX(-150), toY(50));
      path.lineTo(toX(-145), toY(48));
      path.lineTo(toX(-140), toY(45));
      path.lineTo(toX(-135), toY(42));
      path.lineTo(toX(-130), toY(40));
      path.lineTo(toX(-125), toY(35));
      path.lineTo(toX(-120), toY(30));
      path.lineTo(toX(-115), toY(25));
      path.lineTo(toX(-110), toY(20));
      path.lineTo(toX(-105), toY(15));
      path.lineTo(toX(-100), toY(10));
      path.lineTo(toX(-95), toY(5));
      path.lineTo(toX(-90), toY(0));
      path.lineTo(toX(-85), toY(-5));
      path.lineTo(toX(-80), toY(-10));
      path.lineTo(toX(-75), toY(-15));
      path.lineTo(toX(-70), toY(-20));
      path.lineTo(toX(-65), toY(-25));
      path.lineTo(toX(-60), toY(-30));
      path.lineTo(toX(-55), toY(-35));
      path.lineTo(toX(-50), toY(-40));
      path.lineTo(toX(-45), toY(-45));
      path.lineTo(toX(-50), toY(-50));
      path.lineTo(toX(-55), toY(-52));
      path.lineTo(toX(-60), toY(-54));
      path.lineTo(toX(-65), toY(-56));
      path.lineTo(toX(-70), toY(-55));
      path.lineTo(toX(-72), toY(-50));
      path.lineTo(toX(-75), toY(-45));
      path.lineTo(toX(-70), toY(-40));
      path.lineTo(toX(-65), toY(-35));
      path.lineTo(toX(-60), toY(-30));
      path.lineTo(toX(-55), toY(-25));
      path.lineTo(toX(-50), toY(-20));
      path.lineTo(toX(-45), toY(-15));
      path.lineTo(toX(-40), toY(-10));
      path.lineTo(toX(-35), toY(-5));
      path.lineTo(toX(-34), toY(0));
      path.lineTo(toX(-35), toY(5));
      path.lineTo(toX(-40), toY(10));
      path.lineTo(toX(-45), toY(15));
      path.lineTo(toX(-50), toY(20));
      path.lineTo(toX(-55), toY(25));
      path.lineTo(toX(-60), toY(30));
      path.lineTo(toX(-65), toY(35));
      path.lineTo(toX(-70), toY(40));
      path.lineTo(toX(-75), toY(45));
      path.lineTo(toX(-80), toY(50));
      path.lineTo(toX(-85), toY(55));
      path.lineTo(toX(-90), toY(60));
      path.lineTo(toX(-95), toY(65));
      path.lineTo(toX(-100), toY(70));
      path.lineTo(toX(-105), toY(72));
      path.lineTo(toX(-110), toY(70));
      path.lineTo(toX(-115), toY(68));
      path.lineTo(toX(-120), toY(65));
      path.lineTo(toX(-125), toY(62));
      path.lineTo(toX(-130), toY(60));
      path.lineTo(toX(-135), toY(58));
      path.lineTo(toX(-140), toY(60));
      path.lineTo(toX(-145), toY(62));
      path.lineTo(toX(-150), toY(65));
      path.lineTo(toX(-155), toY(68));
      path.lineTo(toX(-160), toY(70));
      path.lineTo(toX(-165), toY(72));
      path.closePath();
      
      path.moveTo(toX(-10), toY(36));
      path.lineTo(toX(-8), toY(43));
      path.lineTo(toX(-5), toY(51));
      path.lineTo(toX(0), toY(60));
      path.lineTo(toX(5), toY(65));
      path.lineTo(toX(10), toY(70));
      path.lineTo(toX(15), toY(68));
      path.lineTo(toX(20), toY(65));
      path.lineTo(toX(25), toY(60));
      path.lineTo(toX(30), toY(55));
      path.lineTo(toX(35), toY(50));
      path.lineTo(toX(30), toY(45));
      path.lineTo(toX(25), toY(40));
      path.lineTo(toX(20), toY(35));
      path.lineTo(toX(15), toY(30));
      path.lineTo(toX(10), toY(25));
      path.lineTo(toX(5), toY(20));
      path.lineTo(toX(0), toY(15));
      path.lineTo(toX(-5), toY(10));
      path.lineTo(toX(-10), toY(5));
      path.lineTo(toX(-15), toY(0));
      path.lineTo(toX(-17), toY(5));
      path.lineTo(toX(-15), toY(10));
      path.lineTo(toX(-13), toY(15));
      path.lineTo(toX(-12), toY(20));
      path.lineTo(toX(-11), toY(25));
      path.lineTo(toX(-10), toY(30));
      path.closePath();
      
      path.moveTo(toX(-10), toY(5));
      path.lineTo(toX(-8), toY(0));
      path.lineTo(toX(-5), toY(-5));
      path.lineTo(toX(-3), toY(-10));
      path.lineTo(toX(0), toY(-15));
      path.lineTo(toX(3), toY(-20));
      path.lineTo(toX(5), toY(-25));
      path.lineTo(toX(8), toY(-30));
      path.lineTo(toX(10), toY(-35));
      path.lineTo(toX(15), toY(-35));
      path.lineTo(toX(18), toY(-30));
      path.lineTo(toX(20), toY(-25));
      path.lineTo(toX(22), toY(-20));
      path.lineTo(toX(25), toY(-15));
      path.lineTo(toX(27), toY(-10));
      path.lineTo(toX(30), toY(-5));
      path.lineTo(toX(32), toY(0));
      path.lineTo(toX(35), toY(5));
      path.lineTo(toX(33), toY(10));
      path.lineTo(toX(30), toY(15));
      path.lineTo(toX(27), toY(20));
      path.lineTo(toX(25), toY(25));
      path.lineTo(toX(23), toY(30));
      path.lineTo(toX(20), toY(35));
      path.lineTo(toX(18), toY(40));
      path.lineTo(toX(15), toY(45));
      path.lineTo(toX(13), toY(50));
      path.lineTo(toX(15), toY(55));
      path.lineTo(toX(20), toY(55));
      path.lineTo(toX(25), toY(50));
      path.lineTo(toX(30), toY(50));
      path.lineTo(toX(35), toY(50));
      path.lineTo(toX(40), toY(45));
      path.lineTo(toX(45), toY(40));
      path.lineTo(toX(50), toY(35));
      path.lineTo(toX(55), toY(30));
      path.lineTo(toX(60), toY(25));
      path.lineTo(toX(65), toY(20));
      path.lineTo(toX(70), toY(15));
      path.lineTo(toX(75), toY(10));
      path.lineTo(toX(80), toY(5));
      path.lineTo(toX(85), toY(0));
      path.lineTo(toX(90), toY(-5));
      path.lineTo(toX(95), toY(-10));
      path.lineTo(toX(100), toY(-15));
      path.lineTo(toX(105), toY(-20));
      path.lineTo(toX(110), toY(-25));
      path.lineTo(toX(115), toY(-30));
      path.lineTo(toX(120), toY(-35));
      path.lineTo(toX(125), toY(-40));
      path.lineTo(toX(130), toY(-35));
      path.lineTo(toX(135), toY(-30));
      path.lineTo(toX(140), toY(-25));
      path.lineTo(toX(145), toY(-20));
      path.lineTo(toX(150), toY(-15));
      path.lineTo(toX(155), toY(-10));
      path.lineTo(toX(160), toY(-5));
      path.lineTo(toX(165), toY(0));
      path.lineTo(toX(170), toY(5));
      path.lineTo(toX(175), toY(10));
      path.lineTo(toX(175), toY(15));
      path.lineTo(toX(170), toY(20));
      path.lineTo(toX(165), toY(25));
      path.lineTo(toX(160), toY(30));
      path.lineTo(toX(155), toY(35));
      path.lineTo(toX(150), toY(40));
      path.lineTo(toX(145), toY(45));
      path.lineTo(toX(140), toY(50));
      path.lineTo(toX(135), toY(55));
      path.lineTo(toX(130), toY(60));
      path.lineTo(toX(125), toY(65));
      path.lineTo(toX(120), toY(70));
      path.lineTo(toX(115), toY(75));
      path.lineTo(toX(110), toY(72));
      path.lineTo(toX(105), toY(70));
      path.lineTo(toX(100), toY(68));
      path.lineTo(toX(95), toY(65));
      path.lineTo(toX(90), toY(62));
      path.lineTo(toX(85), toY(60));
      path.lineTo(toX(80), toY(58));
      path.lineTo(toX(75), toY(56));
      path.lineTo(toX(70), toY(54));
      path.lineTo(toX(65), toY(52));
      path.lineTo(toX(60), toY(50));
      path.lineTo(toX(55), toY(48));
      path.lineTo(toX(50), toY(46));
      path.lineTo(toX(45), toY(44));
      path.lineTo(toX(40), toY(42));
      path.lineTo(toX(35), toY(40));
      path.lineTo(toX(30), toY(38));
      path.lineTo(toX(25), toY(36));
      path.lineTo(toX(20), toY(34));
      path.lineTo(toX(15), toY(32));
      path.lineTo(toX(10), toY(30));
      path.lineTo(toX(5), toY(28));
      path.lineTo(toX(0), toY(26));
      path.lineTo(toX(-5), toY(24));
      path.lineTo(toX(-10), toY(22));
      path.lineTo(toX(-15), toY(20));
      path.lineTo(toX(-17), toY(15));
      path.lineTo(toX(-15), toY(10));
      path.lineTo(toX(-10), toY(5));
      path.closePath();
      
      return path;
    },
    
    addTerrainDetails(ctx, width, height) {
      ctx.fillStyle = 'rgba(255, 255, 255, 0.05)';
      
      for (let i = 0; i < 500; i++) {
        const x = Math.random() * width;
        const y = Math.random() * height;
        const size = Math.random() * 3 + 1;
        
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }
      
      ctx.fillStyle = 'rgba(100, 150, 200, 0.1)';
      for (let i = 0; i < 200; i++) {
        const x = Math.random() * width;
        const y = Math.random() * height;
        const size = Math.random() * 8 + 2;
        
        ctx.beginPath();
        ctx.arc(x, y, size, 0, Math.PI * 2);
        ctx.fill();
      }
    },
    
    createNightSide() {
      const nightGeometry = new THREE.SphereGeometry(1.001, 64, 64);
      
      const nightCanvas = this.createNightTexture();
      const nightTexture = new THREE.CanvasTexture(nightCanvas);
      
      const nightMaterial = new THREE.MeshBasicMaterial({
        map: nightTexture,
        transparent: true,
        opacity: 0.8,
        side: THREE.FrontSide
      });
      
      this.nightSide = new THREE.Mesh(nightGeometry, nightMaterial);
      this.nightSide.rotation.y = -Math.PI / 2;
      this.scene.add(this.nightSide);
    },
    
    createNightTexture() {
      const canvas = document.createElement('canvas');
      const width = 2048;
      const height = 1024;
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext('2d');
      
      ctx.fillStyle = 'rgba(0, 0, 30, 0.9)';
      ctx.fillRect(0, 0, width, height);
      
      const cities = this.getCityLocations(width, height);
      
      cities.forEach(city => {
        const intensity = city.population / 20;
        const radius = Math.min(intensity * 2, 15);
        
        const glowGradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, radius * 3
        );
        glowGradient.addColorStop(0, `rgba(255, 230, 150, ${0.3 + intensity * 0.02})`);
        glowGradient.addColorStop(0.3, `rgba(255, 200, 100, ${0.15 + intensity * 0.01})`);
        glowGradient.addColorStop(1, 'rgba(255, 180, 50, 0)');
        
        ctx.fillStyle = glowGradient;
        ctx.fillRect(city.x - radius * 3, city.y - radius * 3, radius * 6, radius * 6);
        
        const centerGradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, radius
        );
        centerGradient.addColorStop(0, `rgba(255, 255, 200, ${0.6 + intensity * 0.03})`);
        centerGradient.addColorStop(0.5, `rgba(255, 230, 150, ${0.4 + intensity * 0.02})`);
        centerGradient.addColorStop(1, `rgba(255, 200, 100, 0)`);
        
        ctx.fillStyle = centerGradient;
        ctx.beginPath();
        ctx.arc(city.x, city.y, radius, 0, Math.PI * 2);
        ctx.fill();
      });
      
      return canvas;
    },
    
    getCityLocations(width, height) {
      const toX = lon => (lon + 180) * width / 360;
      const toY = lat => (90 - lat) * height / 180;
      
      return [
        {x: toX(-74), y: toY(40.7), population: 20},
        {x: toX(-118), y: toY(34), population: 18},
        {x: toX(-87), y: toY(41.8), population: 15},
        {x: toX(-95), y: toY(29.7), population: 12},
        {x: toX(-122), y: toY(37.7), population: 14},
        {x: toX(-71), y: toY(42.3), population: 12},
        
        {x: toX(2.3), y: toY(48.8), population: 18},
        {x: toX(-0.1), y: toY(51.5), population: 19},
        {x: toX(13.4), y: toY(52.5), population: 17},
        {x: toX(12.5), y: toY(41.9), population: 14},
        {x: toX(2.2), y: toY(48.8), population: 15},
        {x: toX(4.8), y: toY(52.3), population: 12},
        {x: toX(6.1), y: toY(49.6), population: 10},
        
        {x: toX(116.4), y: toY(39.9), population: 25},
        {x: toX(121.4), y: toY(31.2), population: 28},
        {x: toX(139.7), y: toY(35.7), population: 30},
        {x: toX(127), y: toY(37.5), population: 22},
        {x: toX(114), y: toY(22.3), population: 18},
        {x: toX(113), y: toY(23.1), population: 16},
        {x: toX(126.9), y: toY(33.4), population: 14},
        {x: toX(100.5), y: toY(13.7), population: 13},
        {x: toX(77.2), y: toY(28.6), population: 20},
        {x: toX(72.8), y: toY(19), population: 18},
        {x: toX(88.3), y: toY(22.5), population: 12},
        
        {x: toX(151.2), y: toY(-33.8), population: 12},
        {x: toX(144.9), y: toY(-37.8), population: 10},
        {x: toX(174.7), y: toY(-36.8), population: 6},
        
        {x: toX(31.2), y: toY(30), population: 15},
        {x: toX(35.5), y: toY(33.5), population: 12},
        {x: toX(46.6), y: toY(24.7), population: 10},
        {x: toX(55.2), y: toY(25.2), population: 8},
        
        {x: toX(-43.2), y: toY(-22.9), population: 12},
        {x: toX(-46.6), y: toY(-23.5), population: 10},
        {x: toX(-34.9), y: toY(-8), population: 8},
        {x: toX(-74), y: toY(4.6), population: 10},
        {x: toX(-58.3), y: toY(-34.6), population: 11},
        {x: toX(-77), y: toY(-12), population: 9},
        
        {x: toX(37.6), y: toY(55.7), population: 18},
        {x: toX(30.5), y: toY(59.9), population: 10},
        {x: toX(49.2), y: toY(55.7), population: 8},
        {x: toX(82.9), y: toY(55), population: 6},
        
        {x: toX(28), y: toY(-26.2), population: 8},
        {x: toX(18.4), y: toY(-33.9), population: 7},
        {x: toX(3.3), y: toY(6.4), population: 6},
      ];
    },
    
    createCityLights() {
      const lightGeometry = new THREE.BufferGeometry();
      const lightPositions = [];
      const lightColors = [];
      const lightSizes = [];
      
      const cities = [
        {lon: -74, lat: 40.7, intensity: 1.0},
        {lon: -118, lat: 34, intensity: 0.9},
        {lon: 2.3, lat: 48.8, intensity: 0.95},
        {lon: -0.1, lat: 51.5, intensity: 0.98},
        {lon: 13.4, lat: 52.5, intensity: 0.85},
        {lon: 116.4, lat: 39.9, intensity: 1.0},
        {lon: 121.4, lat: 31.2, intensity: 1.0},
        {lon: 139.7, lat: 35.7, intensity: 1.0},
        {lon: 127, lat: 37.5, intensity: 0.95},
        {lon: 77.2, lat: 28.6, intensity: 0.85},
        {lon: 37.6, lat: 55.7, intensity: 0.9},
        {lon: 151.2, lat: -33.8, intensity: 0.75},
        {lon: -43.2, lat: -22.9, intensity: 0.85},
        {lon: 31.2, lat: 30, intensity: 0.8},
        {lon: 100.5, lat: 13.7, intensity: 0.75},
        {lon: 4.8, lat: 52.3, intensity: 0.7},
        {lon: 12.5, lat: 41.9, intensity: 0.75},
        {lon: 28, lat: -26.2, intensity: 0.65},
      ];
      
      cities.forEach(city => {
        const phi = (90 - city.lat) * (Math.PI / 180);
        const theta = (city.lon + 180) * (Math.PI / 180);
        
        const radius = 1.002;
        const x = -radius * Math.sin(phi) * Math.cos(theta);
        const y = radius * Math.cos(phi);
        const z = radius * Math.sin(phi) * Math.sin(theta);
        
        for (let i = 0; i < 10; i++) {
          const offset = (Math.random() - 0.5) * 0.01;
          lightPositions.push(x + offset, y + offset, z + offset);
          
          const brightness = 0.7 + Math.random() * 0.3;
          lightColors.push(
            brightness * city.intensity,
            brightness * 0.9 * city.intensity,
            brightness * 0.6 * city.intensity
          );
          lightSizes.push(0.005 + Math.random() * 0.01);
        }
      });
      
      lightGeometry.setAttribute('position', new THREE.Float32BufferAttribute(lightPositions, 3));
      lightGeometry.setAttribute('color', new THREE.Float32BufferAttribute(lightColors, 3));
      lightGeometry.setAttribute('size', new THREE.Float32BufferAttribute(lightSizes, 1));
      
      const lightMaterial = new THREE.ShaderMaterial({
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
            float alpha = 1.0 - smoothstep(0.0, 0.5, dist);
            gl_FragColor = vec4(vColor, alpha * 0.8);
          }
        `,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending
      });
      
      this.cityLights = new THREE.Points(lightGeometry, lightMaterial);
      this.cityLights.rotation.y = -Math.PI / 2;
      this.scene.add(this.cityLights);
    },
    
    createAtmosphere() {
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
      
      this.atmosphere = new THREE.Mesh(atmosphereGeometry, atmosphereMaterial);
      this.scene.add(this.atmosphere);
    },
    
    updateDayNightCycle() {
      if (!this.earth || !this.nightSide) return;
      
      const rotation = this.earth.rotation.y;
      const dayNightOffset = Math.PI / 2;
      const nightRotation = rotation + dayNightOffset;
      
      this.nightSide.rotation.y = nightRotation;
      
      const nightOpacity = 0.7 + 0.1 * Math.sin(Date.now() * 0.001);
      if (this.nightSide.material) {
        this.nightSide.material.opacity = nightOpacity;
      }
    },
    
    animate() {
      this.animationId = requestAnimationFrame(() => this.animate());
      
      if (this.earth) {
        this.earth.rotation.y += this.rotationSpeed;
      }
      if (this.nightSide) {
        this.nightSide.rotation.y += this.rotationSpeed;
      }
      if (this.cityLights) {
        this.cityLights.rotation.y += this.rotationSpeed;
      }
      
      this.updateDayNightCycle();
      
      if (this.controls) {
        this.controls.update();
      }
      
      if (this.renderer && this.scene && this.camera) {
        this.renderer.render(this.scene, this.camera);
      }
    },
    
    onWindowResize() {
      const container = this.$refs.globeContainer;
      if (!container || !this.camera || !this.renderer) return;
      
      const aspect = container.clientWidth / container.clientHeight;
      this.camera.aspect = aspect;
      this.camera.updateProjectionMatrix();
      
      this.renderer.setSize(container.clientWidth, container.clientHeight);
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
  background: radial-gradient(ellipse at center, #1a1a2e 0%, #0f0f1a 50%, #000000 100%);
  
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
}
</style>
