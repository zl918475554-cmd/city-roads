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
      rotationSpeed: 0.0005
    };
  },
  mounted() {
    this._three = {
      scene: null,
      camera: null,
      renderer: null,
      earth: null,
      nightSide: null,
      atmosphere: null,
      cityLights: null,
      stars: null,
      animationId: null,
      controls: null
    };
    
    this._initGlobe();
    this._startAnimation();
    this._onResize = this._handleResize.bind(this);
    window.addEventListener('resize', this._onResize);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this._onResize);
    
    if (this._three && this._three.animationId) {
      cancelAnimationFrame(this._three.animationId);
      this._three.animationId = null;
    }
    
    if (this._three && this._three.renderer) {
      this._three.renderer.dispose();
      this._three.renderer = null;
    }
    
    if (this._three && this._three.scene) {
      this._three.scene.traverse((object) => {
        if (object.geometry) object.geometry.dispose();
        if (object.material) {
          if (Array.isArray(object.material)) {
            object.material.forEach(m => m.dispose());
          } else {
            object.material.dispose();
          }
        }
      });
      this._three.scene = null;
    }
    
    this._three = null;
  },
  methods: {
    _initGlobe() {
      const container = this.$refs.globeContainer;
      const three = this._three;
      
      three.scene = new THREE.Scene();
      
      const aspect = container.clientWidth / container.clientHeight;
      three.camera = new THREE.PerspectiveCamera(45, aspect, 0.1, 1000);
      three.camera.position.z = 3;
      
      three.renderer = new THREE.WebGLRenderer({
        antialias: true,
        alpha: true
      });
      three.renderer.setSize(container.clientWidth, container.clientHeight);
      three.renderer.setPixelRatio(window.devicePixelRatio);
      three.renderer.outputColorSpace = THREE.SRGBColorSpace;
      container.appendChild(three.renderer.domElement);
      
      three.controls = new OrbitControls(three.camera, three.renderer.domElement);
      three.controls.enableDamping = true;
      three.controls.dampingFactor = 0.05;
      three.controls.enableZoom = true;
      three.controls.minDistance = 1.5;
      three.controls.maxDistance = 8;
      three.controls.autoRotate = false;
      
      this._createStars();
      this._createEarth();
      this._createAtmosphere();
      
      const sunLight = new THREE.DirectionalLight(0xffffff, 1.2);
      sunLight.position.set(5, 3, 5);
      three.scene.add(sunLight);
      
      const ambientLight = new THREE.AmbientLight(0x404040, 0.3);
      three.scene.add(ambientLight);
    },
    
    _createStars() {
      const three = this._three;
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
      
      three.stars = new THREE.Points(starGeometry, starMaterial);
      three.scene.add(three.stars);
    },
    
    _createEarth() {
      const three = this._three;
      const earthGeometry = new THREE.SphereGeometry(1, 64, 64);
      
      const earthCanvas = this._createEarthTexture();
      const earthTexture = new THREE.CanvasTexture(earthCanvas);
      
      const earthMaterial = new THREE.MeshPhongMaterial({
        map: earthTexture,
        transparent: true,
        opacity: 1.0,
        shininess: 0.1
      });
      
      three.earth = new THREE.Mesh(earthGeometry, earthMaterial);
      three.earth.rotation.y = -Math.PI / 2;
      three.scene.add(three.earth);
      
      this._createNightSide();
      this._createCityLights();
    },
    
    _createEarthTexture() {
      const canvas = document.createElement('canvas');
      const width = 2048;
      const height = 1024;
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext('2d');
      
      const oceanGradient = ctx.createLinearGradient(0, 0, 0, height);
      oceanGradient.addColorStop(0, '#0c2d48');
      oceanGradient.addColorStop(0.2, '#14507a');
      oceanGradient.addColorStop(0.5, '#1a68a0');
      oceanGradient.addColorStop(0.8, '#14507a');
      oceanGradient.addColorStop(1, '#0c2d48');
      ctx.fillStyle = oceanGradient;
      ctx.fillRect(0, 0, width, height);
      
      const continents = this._getContinentData();
      
      continents.forEach(continent => {
        const points = continent.points;
        const color = continent.color || '#3d6b2e';
        
        if (points.length < 3) return;
        
        ctx.beginPath();
        ctx.moveTo(
          this._lonToX(points[0].lon, width),
          this._latToY(points[0].lat, height)
        );
        
        for (let i = 1; i < points.length; i++) {
          ctx.lineTo(
            this._lonToX(points[i].lon, width),
            this._latToY(points[i].lat, height)
          );
        }
        ctx.closePath();
        
        ctx.fillStyle = color;
        ctx.fill();
        
        ctx.strokeStyle = '#2d5020';
        ctx.lineWidth = 1;
        ctx.stroke();
      });
      
      this._addTerrainAndLakes(ctx, width, height);
      
      return canvas;
    },
    
    _lonToX(lon, width) {
      return (lon + 180) * width / 360;
    },
    
    _latToY(lat, height) {
      return (90 - lat) * height / 180;
    },
    
    _getContinentData() {
      return [
        {
          name: 'North America',
          color: '#4a7c3a',
          points: [
            {lon: -170, lat: 65}, {lon: -168, lat: 60}, {lon: -165, lat: 55},
            {lon: -160, lat: 50}, {lon: -155, lat: 45}, {lon: -150, lat: 40},
            {lon: -145, lat: 35}, {lon: -140, lat: 30}, {lon: -135, lat: 25},
            {lon: -130, lat: 20}, {lon: -125, lat: 15}, {lon: -120, lat: 10},
            {lon: -115, lat: 5}, {lon: -110, lat: 0}, {lon: -105, lat: -5},
            {lon: -100, lat: -10}, {lon: -95, lat: -15}, {lon: -90, lat: -20},
            {lon: -85, lat: -25}, {lon: -80, lat: -30}, {lon: -75, lat: -35},
            {lon: -70, lat: -40}, {lon: -65, lat: -45}, {lon: -60, lat: -50},
            {lon: -55, lat: -55}, {lon: -50, lat: -55}, {lon: -45, lat: -50},
            {lon: -40, lat: -45}, {lon: -35, lat: -40}, {lon: -30, lat: -35},
            {lon: -25, lat: -30}, {lon: -20, lat: -25}, {lon: -15, lat: -20},
            {lon: -10, lat: -15}, {lon: -5, lat: -10}, {lon: 0, lat: -5},
            {lon: 5, lat: 0}, {lon: 10, lat: 5}, {lon: 15, lat: 10},
            {lon: 20, lat: 15}, {lon: 25, lat: 20}, {lon: 30, lat: 25},
            {lon: 35, lat: 30}, {lon: 40, lat: 35}, {lon: 45, lat: 40},
            {lon: 50, lat: 45}, {lon: 55, lat: 50}, {lon: 60, lat: 55},
            {lon: 65, lat: 60}, {lon: 70, lat: 65}, {lon: 75, lat: 70},
            {lon: 80, lat: 75}, {lon: 85, lat: 80}, {lon: 90, lat: 85},
            {lon: -180, lat: 85}, {lon: -175, lat: 80}, {lon: -170, lat: 75},
            {lon: -168, lat: 70}
          ]
        },
        {
          name: 'South America',
          color: '#3d6b2e',
          points: [
            {lon: -80, lat: 12}, {lon: -78, lat: 5}, {lon: -75, lat: 0},
            {lon: -70, lat: -5}, {lon: -68, lat: -10}, {lon: -66, lat: -15},
            {lon: -64, lat: -20}, {lon: -62, lat: -25}, {lon: -60, lat: -30},
            {lon: -58, lat: -35}, {lon: -56, lat: -40}, {lon: -54, lat: -45},
            {lon: -52, lat: -50}, {lon: -50, lat: -55}, {lon: -55, lat: -55},
            {lon: -60, lat: -52}, {lon: -65, lat: -50}, {lon: -70, lat: -48},
            {lon: -75, lat: -45}, {lon: -78, lat: -40}, {lon: -80, lat: -35},
            {lon: -82, lat: -30}, {lon: -84, lat: -25}, {lon: -86, lat: -20},
            {lon: -88, lat: -15}, {lon: -86, lat: -10}, {lon: -84, lat: -5},
            {lon: -82, lat: 0}, {lon: -80, lat: 5}, {lon: -78, lat: 10}
          ]
        },
        {
          name: 'Europe',
          color: '#4a7c3a',
          points: [
            {lon: -10, lat: 36}, {lon: -5, lat: 43}, {lon: 0, lat: 51},
            {lon: 5, lat: 60}, {lon: 10, lat: 65}, {lon: 15, lat: 70},
            {lon: 20, lat: 75}, {lon: 30, lat: 78}, {lon: 40, lat: 75},
            {lon: 50, lat: 72}, {lon: 55, lat: 68}, {lon: 60, lat: 65},
            {lon: 58, lat: 60}, {lon: 55, lat: 55}, {lon: 50, lat: 50},
            {lon: 45, lat: 45}, {lon: 40, lat: 40}, {lon: 35, lat: 36},
            {lon: 30, lat: 32}, {lon: 25, lat: 28}, {lon: 20, lat: 25},
            {lon: 15, lat: 22}, {lon: 10, lat: 20}, {lon: 5, lat: 18},
            {lon: 0, lat: 16}, {lon: -5, lat: 14}, {lon: -8, lat: 20},
            {lon: -10, lat: 28}, {lon: -9, lat: 32}
          ]
        },
        {
          name: 'Africa',
          color: '#3d6b2e',
          points: [
            {lon: -17, lat: 28}, {lon: -15, lat: 20}, {lon: -12, lat: 15},
            {lon: -8, lat: 10}, {lon: -5, lat: 5}, {lon: -2, lat: 0},
            {lon: 3, lat: -5}, {lon: 8, lat: -10}, {lon: 12, lat: -15},
            {lon: 17, lat: -20}, {lon: 22, lat: -25}, {lon: 27, lat: -30},
            {lon: 32, lat: -35}, {lon: 37, lat: -35}, {lon: 42, lat: -30},
            {lon: 47, lat: -25}, {lon: 51, lat: -20}, {lon: 55, lat: -15},
            {lon: 58, lat: -10}, {lon: 62, lat: -5}, {lon: 65, lat: 0},
            {lon: 62, lat: 5}, {lon: 58, lat: 10}, {lon: 55, lat: 12},
            {lon: 52, lat: 15}, {lon: 48, lat: 18}, {lon: 44, lat: 20},
            {lon: 40, lat: 22}, {lon: 36, lat: 25}, {lon: 32, lat: 28},
            {lon: 28, lat: 30}, {lon: 24, lat: 32}, {lon: 20, lat: 34},
            {lon: 16, lat: 36}, {lon: 12, lat: 36}, {lon: 8, lat: 35},
            {lon: 4, lat: 34}, {lon: 0, lat: 32}, {lon: -4, lat: 30},
            {lon: -8, lat: 28}, {lon: -12, lat: 28}
          ]
        },
        {
          name: 'Asia',
          color: '#4a7c3a',
          points: [
            {lon: 25, lat: 40}, {lon: 30, lat: 45}, {lon: 35, lat: 50},
            {lon: 40, lat: 55}, {lon: 45, lat: 60}, {lon: 50, lat: 65},
            {lon: 55, lat: 70}, {lon: 60, lat: 72}, {lon: 70, lat: 75},
            {lon: 80, lat: 78}, {lon: 90, lat: 80}, {lon: 100, lat: 80},
            {lon: 110, lat: 78}, {lon: 120, lat: 75}, {lon: 130, lat: 72},
            {lon: 140, lat: 70}, {lon: 150, lat: 68}, {lon: 160, lat: 65},
            {lon: 170, lat: 62}, {lon: 180, lat: 60}, {lon: 175, lat: 55},
            {lon: 170, lat: 50}, {lon: 165, lat: 45}, {lon: 160, lat: 40},
            {lon: 155, lat: 35}, {lon: 150, lat: 30}, {lon: 145, lat: 25},
            {lon: 140, lat: 20}, {lon: 135, lat: 15}, {lon: 130, lat: 10},
            {lon: 125, lat: 5}, {lon: 120, lat: 0}, {lon: 115, lat: -5},
            {lon: 110, lat: -7}, {lon: 105, lat: -5}, {lon: 100, lat: -2},
            {lon: 95, lat: 2}, {lon: 90, lat: 5}, {lon: 85, lat: 8},
            {lon: 80, lat: 10}, {lon: 75, lat: 12}, {lon: 70, lat: 14},
            {lon: 65, lat: 16}, {lon: 60, lat: 18}, {lon: 55, lat: 20},
            {lon: 50, lat: 22}, {lon: 45, lat: 24}, {lon: 40, lat: 26},
            {lon: 35, lat: 28}, {lon: 30, lat: 30}, {lon: 28, lat: 34},
            {lon: 25, lat: 38}
          ]
        },
        {
          name: 'Arabian Peninsula',
          color: '#8b7355',
          points: [
            {lon: 32, lat: 30}, {lon: 35, lat: 28}, {lon: 40, lat: 26},
            {lon: 45, lat: 24}, {lon: 50, lat: 22}, {lon: 55, lat: 20},
            {lon: 60, lat: 18}, {lon: 65, lat: 16}, {lon: 68, lat: 12},
            {lon: 70, lat: 8}, {lon: 65, lat: 6}, {lon: 60, lat: 8},
            {lon: 55, lat: 10}, {lon: 50, lat: 12}, {lon: 45, lat: 14},
            {lon: 40, lat: 16}, {lon: 35, lat: 18}, {lon: 32, lat: 20},
            {lon: 30, lat: 24}, {lon: 31, lat: 28}
          ]
        },
        {
          name: 'India',
          color: '#4a7c3a',
          points: [
            {lon: 68, lat: 24}, {lon: 72, lat: 22}, {lon: 76, lat: 20},
            {lon: 80, lat: 18}, {lon: 84, lat: 16}, {lon: 88, lat: 14},
            {lon: 92, lat: 12}, {lon: 96, lat: 10}, {lon: 98, lat: 8},
            {lon: 96, lat: 6}, {lon: 92, lat: 8}, {lon: 88, lat: 10},
            {lon: 84, lat: 12}, {lon: 80, lat: 14}, {lon: 76, lat: 16},
            {lon: 72, lat: 18}, {lon: 68, lat: 20}, {lon: 68, lat: 24}
          ]
        },
        {
          name: 'Southeast Asia',
          color: '#4a7c3a',
          points: [
            {lon: 95, lat: 28}, {lon: 100, lat: 26}, {lon: 105, lat: 24},
            {lon: 110, lat: 22}, {lon: 115, lat: 20}, {lon: 120, lat: 18},
            {lon: 124, lat: 14}, {lon: 126, lat: 10}, {lon: 125, lat: 6},
            {lon: 120, lat: 8}, {lon: 115, lat: 10}, {lon: 110, lat: 12},
            {lon: 105, lat: 14}, {lon: 100, lat: 16}, {lon: 98, lat: 18},
            {lon: 96, lat: 22}, {lon: 95, lat: 26}
          ]
        },
        {
          name: 'Japan',
          color: '#4a7c3a',
          points: [
            {lon: 130, lat: 34}, {lon: 133, lat: 33}, {lon: 136, lat: 36},
            {lon: 138, lat: 38}, {lon: 140, lat: 40}, {lon: 141, lat: 42},
            {lon: 142, lat: 45}, {lon: 143, lat: 43}, {lon: 142, lat: 41},
            {lon: 141, lat: 39}, {lon: 140, lat: 37}, {lon: 138, lat: 35},
            {lon: 136, lat: 33}, {lon: 134, lat: 32}, {lon: 132, lat: 33}
          ]
        },
        {
          name: 'Australia',
          color: '#8b7355',
          points: [
            {lon: 113, lat: -18}, {lon: 116, lat: -20}, {lon: 119, lat: -23},
            {lon: 122, lat: -26}, {lon: 125, lat: -29}, {lon: 128, lat: -32},
            {lon: 131, lat: -34}, {lon: 134, lat: -35}, {lon: 137, lat: -36},
            {lon: 140, lat: -37}, {lon: 144, lat: -38}, {lon: 147, lat: -40},
            {lon: 150, lat: -42}, {lon: 152, lat: -43}, {lon: 153, lat: -41},
            {lon: 154, lat: -39}, {lon: 155, lat: -37}, {lon: 156, lat: -35},
            {lon: 157, lat: -33}, {lon: 158, lat: -31}, {lon: 157, lat: -29},
            {lon: 156, lat: -27}, {lon: 154, lat: -25}, {lon: 152, lat: -23},
            {lon: 150, lat: -21}, {lon: 147, lat: -19}, {lon: 144, lat: -17},
            {lon: 141, lat: -15}, {lon: 138, lat: -14}, {lon: 135, lat: -13},
            {lon: 132, lat: -13}, {lon: 129, lat: -14}, {lon: 126, lat: -15},
            {lon: 123, lat: -16}, {lon: 120, lat: -17}, {lon: 117, lat: -18}
          ]
        },
        {
          name: 'New Zealand',
          color: '#4a7c3a',
          points: [
            {lon: 166, lat: -46}, {lon: 168, lat: -44}, {lon: 170, lat: -43},
            {lon: 172, lat: -41}, {lon: 174, lat: -39}, {lon: 176, lat: -37},
            {lon: 178, lat: -36}, {lon: 177, lat: -38}, {lon: 175, lat: -40},
            {lon: 173, lat: -42}, {lon: 171, lat: -44}, {lon: 169, lat: -46}
          ]
        },
        {
          name: 'Greenland',
          color: '#e0e8f0',
          points: [
            {lon: -70, lat: 83}, {lon: -60, lat: 82}, {lon: -50, lat: 81},
            {lon: -40, lat: 80}, {lon: -30, lat: 78}, {lon: -25, lat: 76},
            {lon: -20, lat: 74}, {lon: -15, lat: 72}, {lon: -18, lat: 70},
            {lon: -22, lat: 68}, {lon: -26, lat: 66}, {lon: -30, lat: 65},
            {lon: -35, lat: 63}, {lon: -40, lat: 62}, {lon: -45, lat: 61},
            {lon: -50, lat: 60}, {lon: -55, lat: 62}, {lon: -60, lat: 64},
            {lon: -65, lat: 66}, {lon: -70, lat: 68}, {lon: -72, lat: 70},
            {lon: -74, lat: 72}, {lon: -75, lat: 74}, {lon: -73, lat: 76},
            {lon: -71, lat: 78}, {lon: -70, lat: 80}
          ]
        },
        {
          name: 'Iceland',
          color: '#4a7c3a',
          points: [
            {lon: -24, lat: 66}, {lon: -22, lat: 66}, {lon: -20, lat: 65},
            {lon: -18, lat: 64}, {lon: -16, lat: 63}, {lon: -14, lat: 64},
            {lon: -13, lat: 65}, {lon: -15, lat: 66}, {lon: -18, lat: 66},
            {lon: -20, lat: 66}, {lon: -22, lat: 66}
          ]
        }
      ];
    },
    
    _addTerrainAndLakes(ctx, width, height) {
      ctx.fillStyle = 'rgba(139, 115, 85, 0.3)';
      const mountains = [
        {lon: -117, lat: 40, size: 30},
        {lon: -105, lat: 39, size: 25},
        {lon: -110, lat: 45, size: 20},
        {lon: -90, lat: 35, size: 15},
        {lon: 5, lat: 46, size: 20},
        {lon: 10, lat: 47, size: 18},
        {lon: 15, lat: 46, size: 15},
        {lon: 8, lat: 45, size: 12},
        {lon: 5, lat: 45, size: 10},
        {lon: 38, lat: 2, size: 25},
        {lon: 32, lat: 5, size: 20},
        {lon: 42, lat: 0, size: 18},
        {lon: 25, lat: 15, size: 15},
        {lon: 35, lat: 35, size: 20},
        {lon: 73, lat: 35, size: 30},
        {lon: 80, lat: 28, size: 25},
        {lon: 87, lat: 35, size: 28},
        {lon: 95, lat: 32, size: 20},
        {lon: 105, lat: 30, size: 18},
        {lon: 110, lat: 35, size: 15},
        {lon: 118, lat: 36, size: 12},
        {lon: 120, lat: 32, size: 10},
        {lon: -70, lat: -10, size: 18},
        {lon: -65, lat: -15, size: 15},
        {lon: -60, lat: -20, size: 12},
        {lon: -147, lat: 65, size: 20}
      ];
      
      mountains.forEach(m => {
        const x = this._lonToX(m.lon, width);
        const y = this._latToY(m.lat, height);
        
        for (let i = 0; i < m.size * 3; i++) {
          const offsetX = (Math.random() - 0.5) * m.size * 4;
          const offsetY = (Math.random() - 0.5) * m.size * 3;
          const size = Math.random() * 5 + 2;
          
          ctx.beginPath();
          ctx.arc(x + offsetX, y + offsetY, size, 0, Math.PI * 2);
          ctx.fill();
        }
      });
      
      ctx.fillStyle = '#1a68a0';
      const lakes = [
        {lon: -82, lat: 45, size: 8},
        {lon: -78, lat: 43, size: 10},
        {lon: -74, lat: 44, size: 6},
        {lon: -80, lat: 42, size: 5},
        {lon: -85, lat: 46, size: 4},
        {lon: 5, lat: 47, size: 4},
        {lon: 12, lat: 46, size: 3},
        {lon: 30, lat: 45, size: 5}
      ];
      
      lakes.forEach(l => {
        const x = this._lonToX(l.lon, width);
        const y = this._latToY(l.lat, height);
        
        ctx.beginPath();
        ctx.ellipse(x, y, l.size * 2, l.size, Math.random() * Math.PI, 0, Math.PI * 2);
        ctx.fill();
      });
    },
    
    _createNightSide() {
      const three = this._three;
      const nightGeometry = new THREE.SphereGeometry(1.001, 64, 64);
      
      const nightCanvas = this._createNightTexture();
      const nightTexture = new THREE.CanvasTexture(nightCanvas);
      
      const nightMaterial = new THREE.MeshBasicMaterial({
        map: nightTexture,
        transparent: true,
        opacity: 0.8,
        side: THREE.FrontSide
      });
      
      three.nightSide = new THREE.Mesh(nightGeometry, nightMaterial);
      three.nightSide.rotation.y = -Math.PI / 2;
      three.scene.add(three.nightSide);
    },
    
    _createNightTexture() {
      const canvas = document.createElement('canvas');
      const width = 2048;
      const height = 1024;
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext('2d');
      
      ctx.fillStyle = 'rgba(0, 0, 20, 0.95)';
      ctx.fillRect(0, 0, width, height);
      
      const cities = this._getMajorCities(width, height);
      
      cities.forEach(city => {
        const intensity = city.population;
        const radius = Math.min(intensity * 1.5, 20);
        
        const glowGradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, radius * 4
        );
        glowGradient.addColorStop(0, `rgba(255, 240, 200, ${0.4 + intensity * 0.015})`);
        glowGradient.addColorStop(0.2, `rgba(255, 220, 150, ${0.25 + intensity * 0.01})`);
        glowGradient.addColorStop(0.5, `rgba(255, 200, 100, ${0.15 + intensity * 0.005})`);
        glowGradient.addColorStop(1, 'rgba(255, 180, 50, 0)');
        
        ctx.fillStyle = glowGradient;
        ctx.fillRect(city.x - radius * 4, city.y - radius * 4, radius * 8, radius * 8);
        
        const centerGradient = ctx.createRadialGradient(
          city.x, city.y, 0,
          city.x, city.y, radius
        );
        centerGradient.addColorStop(0, `rgba(255, 255, 220, ${0.7 + intensity * 0.02})`);
        centerGradient.addColorStop(0.4, `rgba(255, 240, 180, ${0.5 + intensity * 0.015})`);
        centerGradient.addColorStop(1, `rgba(255, 220, 120, 0)`);
        
        ctx.fillStyle = centerGradient;
        ctx.beginPath();
        ctx.arc(city.x, city.y, radius, 0, Math.PI * 2);
        ctx.fill();
      });
      
      return canvas;
    },
    
    _getMajorCities(width, height) {
      const toX = lon => (lon + 180) * width / 360;
      const toY = lat => (90 - lat) * height / 180;
      
      return [
        {x: toX(-74), y: toY(40.7), population: 20},
        {x: toX(-118), y: toY(34), population: 18},
        {x: toX(-87), y: toY(41.8), population: 15},
        {x: toX(-95), y: toY(29.7), population: 12},
        {x: toX(-122), y: toY(37.7), population: 14},
        {x: toX(-71), y: toY(42.3), population: 12},
        {x: toX(-79), y: toY(43.6), population: 11},
        {x: toX(-112), y: toY(33.4), population: 10},
        {x: toX(-86), y: toY(39.7), population: 9},
        {x: toX(-96), y: toY(32.7), population: 8},
        
        {x: toX(2.3), y: toY(48.8), population: 18},
        {x: toX(-0.1), y: toY(51.5), population: 19},
        {x: toX(13.4), y: toY(52.5), population: 17},
        {x: toX(12.5), y: toY(41.9), population: 14},
        {x: toX(4.8), y: toY(52.3), population: 12},
        {x: toX(6.1), y: toY(49.6), population: 10},
        {x: toX(2.2), y: toY(48.8), population: 15},
        {x: toX(11.5), y: toY(48.1), population: 9},
        {x: toX(9.1), y: toY(45.4), population: 8},
        {x: toX(3.7), y: toY(51.0), population: 7},
        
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
        {x: toX(106.8), y: toY(10.8), population: 11},
        {x: toX(104.9), y: toY(1.3), population: 10},
        {x: toX(90.4), y: toY(23.8), population: 9},
        {x: toX(113.5), y: toY(22.2), population: 8},
        {x: toX(120.9), y: toY(31.2), population: 7},
        {x: toX(118.7), y: toY(32.0), population: 6},
        
        {x: toX(151.2), y: toY(-33.8), population: 12},
        {x: toX(144.9), y: toY(-37.8), population: 10},
        {x: toX(153.0), y: toY(-27.4), population: 6},
        {x: toX(174.7), y: toY(-36.8), population: 6},
        
        {x: toX(31.2), y: toY(30), population: 15},
        {x: toX(35.5), y: toY(33.5), population: 12},
        {x: toX(46.6), y: toY(24.7), population: 10},
        {x: toX(55.2), y: toY(25.2), population: 8},
        {x: toX(51.5), y: toY(25.3), population: 7},
        {x: toX(58.3), y: toY(23.6), population: 6},
        
        {x: toX(-43.2), y: toY(-22.9), population: 12},
        {x: toX(-46.6), y: toY(-23.5), population: 10},
        {x: toX(-34.9), y: toY(-8), population: 8},
        {x: toX(-74), y: toY(4.6), population: 10},
        {x: toX(-58.3), y: toY(-34.6), population: 11},
        {x: toX(-77), y: toY(-12), population: 9},
        {x: toX(-38.5), y: toY(-12.9), population: 8},
        {x: toX(-79.0), y: toY(-1.8), population: 7},
        
        {x: toX(37.6), y: toY(55.7), population: 18},
        {x: toX(30.5), y: toY(59.9), population: 10},
        {x: toX(49.2), y: toY(55.7), population: 8},
        {x: toX(82.9), y: toY(55), population: 6},
        {x: toX(65.5), y: toY(57.1), population: 5},
        
        {x: toX(28), y: toY(-26.2), population: 8},
        {x: toX(18.4), y: toY(-33.9), population: 7},
        {x: toX(3.3), y: toY(6.4), population: 6},
        {x: toX(2.9), y: toY(6.5), population: 5}
      ];
    },
    
    _createCityLights() {
      const three = this._three;
      const lightGeometry = new THREE.BufferGeometry();
      const lightPositions = [];
      const lightColors = [];
      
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
        {lon: 100.5, lat: 13.7, intensity: 0.75}
      ];
      
      cities.forEach(city => {
        const phi = (90 - city.lat) * (Math.PI / 180);
        const theta = (city.lon + 180) * (Math.PI / 180);
        
        const radius = 1.002;
        const x = -radius * Math.sin(phi) * Math.cos(theta);
        const y = radius * Math.cos(phi);
        const z = radius * Math.sin(phi) * Math.sin(theta);
        
        for (let i = 0; i < 20; i++) {
          const offset = (Math.random() - 0.5) * 0.015;
          lightPositions.push(x + offset, y + offset, z + offset);
          
          const brightness = 0.6 + Math.random() * 0.4;
          lightColors.push(
            brightness * city.intensity,
            brightness * 0.9 * city.intensity,
            brightness * 0.5 * city.intensity
          );
        }
      });
      
      lightGeometry.setAttribute('position', new THREE.Float32BufferAttribute(lightPositions, 3));
      lightGeometry.setAttribute('color', new THREE.Float32BufferAttribute(lightColors, 3));
      
      const lightMaterial = new THREE.PointsMaterial({
        size: 0.02,
        vertexColors: true,
        transparent: true,
        opacity: 0.9,
        blending: THREE.AdditiveBlending,
        sizeAttenuation: true
      });
      
      three.cityLights = new THREE.Points(lightGeometry, lightMaterial);
      three.cityLights.rotation.y = -Math.PI / 2;
      three.scene.add(three.cityLights);
    },
    
    _createAtmosphere() {
      const three = this._three;
      const atmosphereGeometry = new THREE.SphereGeometry(1.015, 64, 64);
      
      const atmosphereMaterial = new THREE.MeshBasicMaterial({
        color: 0x4488ff,
        transparent: true,
        opacity: 0.08,
        side: THREE.BackSide
      });
      
      three.atmosphere = new THREE.Mesh(atmosphereGeometry, atmosphereMaterial);
      three.scene.add(three.atmosphere);
      
      const glowGeometry = new THREE.SphereGeometry(1.03, 64, 64);
      const glowMaterial = new THREE.MeshBasicMaterial({
        color: 0x2266cc,
        transparent: true,
        opacity: 0.04,
        side: THREE.BackSide
      });
      
      const glowMesh = new THREE.Mesh(glowGeometry, glowMaterial);
      three.scene.add(glowMesh);
    },
    
    _updateDayNightCycle() {
      const three = this._three;
      if (!three.earth || !three.nightSide) return;
      
      const rotation = three.earth.rotation.y;
      const dayNightOffset = Math.PI / 2;
      const nightRotation = rotation + dayNightOffset;
      
      three.nightSide.rotation.y = nightRotation;
      
      const time = Date.now() * 0.001;
      const nightOpacity = 0.75 + 0.05 * Math.sin(time);
      if (three.nightSide.material) {
        three.nightSide.material.opacity = nightOpacity;
      }
    },
    
    _startAnimation() {
      const animate = () => {
        if (!this._three) return;
        
        this._three.animationId = requestAnimationFrame(animate);
        
        const three = this._three;
        
        if (three.earth) {
          three.earth.rotation.y += this.rotationSpeed;
        }
        if (three.nightSide) {
          three.nightSide.rotation.y += this.rotationSpeed;
        }
        if (three.cityLights) {
          three.cityLights.rotation.y += this.rotationSpeed;
        }
        
        this._updateDayNightCycle();
        
        if (three.controls) {
          three.controls.update();
        }
        
        if (three.renderer && three.scene && three.camera) {
          three.renderer.render(three.scene, three.camera);
        }
      };
      
      animate();
    },
    
    _handleResize() {
      const container = this.$refs.globeContainer;
      const three = this._three;
      if (!container || !three || !three.camera || !three.renderer) return;
      
      const aspect = container.clientWidth / container.clientHeight;
      three.camera.aspect = aspect;
      three.camera.updateProjectionMatrix();
      
      three.renderer.setSize(container.clientWidth, container.clientHeight);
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
