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
      atmosphereGlow: null,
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
      
      this._drawContinents(ctx, width, height);
      
      this._addTerrainDetails(ctx, width, height);
      
      return canvas;
    },
    
    _drawContinents(ctx, width, height) {
      const continents = this._getContinentData();
      
      continents.forEach(continent => {
        if (continent.points.length < 3) return;
        
        ctx.beginPath();
        ctx.moveTo(
          this._lonToX(continent.points[0].lon, width),
          this._latToY(continent.points[0].lat, height)
        );
        
        for (let i = 1; i < continent.points.length; i++) {
          ctx.lineTo(
            this._lonToX(continent.points[i].lon, width),
            this._latToY(continent.points[i].lat, height)
          );
        }
        ctx.closePath();
        
        ctx.fillStyle = continent.color || '#3d6b2e';
        ctx.fill();
        
        ctx.strokeStyle = '#2d5020';
        ctx.lineWidth = 1;
        ctx.stroke();
      });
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
            {lon: -170, lat: 68}, {lon: -165, lat: 65}, {lon: -160, lat: 62},
            {lon: -155, lat: 59}, {lon: -150, lat: 56}, {lon: -145, lat: 53},
            {lon: -140, lat: 50}, {lon: -135, lat: 48}, {lon: -130, lat: 46},
            {lon: -125, lat: 48}, {lon: -123, lat: 40}, {lon: -118, lat: 34},
            {lon: -114, lat: 32}, {lon: -111, lat: 31}, {lon: -107, lat: 31},
            {lon: -104, lat: 29}, {lon: -100, lat: 25}, {lon: -97, lat: 26},
            {lon: -95, lat: 29}, {lon: -94, lat: 29}, {lon: -88, lat: 30},
            {lon: -83, lat: 25}, {lon: -81, lat: 25}, {lon: -80, lat: 30},
            {lon: -70, lat: 40}, {lon: -65, lat: 45}, {lon: -60, lat: 50},
            {lon: -55, lat: 55}, {lon: -50, lat: 60}, {lon: -45, lat: 62},
            {lon: -45, lat: 65}, {lon: -50, lat: 68}, {lon: -55, lat: 70},
            {lon: -60, lat: 72}, {lon: -65, lat: 74}, {lon: -70, lat: 75},
            {lon: -75, lat: 76}, {lon: -80, lat: 77}, {lon: -85, lat: 78},
            {lon: -90, lat: 79}, {lon: -95, lat: 80}, {lon: -100, lat: 80},
            {lon: -105, lat: 79}, {lon: -110, lat: 78}, {lon: -115, lat: 77},
            {lon: -120, lat: 76}, {lon: -125, lat: 75}, {lon: -130, lat: 74},
            {lon: -135, lat: 73}, {lon: -140, lat: 72}, {lon: -145, lat: 71},
            {lon: -150, lat: 70}, {lon: -155, lat: 69}, {lon: -160, lat: 68},
            {lon: -165, lat: 68}
          ]
        },
        {
          name: 'Central America',
          color: '#3d6b2e',
          points: [
            {lon: -117, lat: 32}, {lon: -114, lat: 32}, {lon: -111, lat: 31},
            {lon: -107, lat: 31}, {lon: -104, lat: 29}, {lon: -100, lat: 25},
            {lon: -97, lat: 26}, {lon: -95, lat: 29}, {lon: -94, lat: 29},
            {lon: -88, lat: 30}, {lon: -83, lat: 25}, {lon: -81, lat: 25},
            {lon: -77, lat: 22}, {lon: -72, lat: 12}, {lon: -70, lat: 8},
            {lon: -75, lat: 10}, {lon: -78, lat: 12}, {lon: -82, lat: 14},
            {lon: -85, lat: 10}, {lon: -88, lat: 13}, {lon: -90, lat: 15},
            {lon: -92, lat: 16}, {lon: -95, lat: 18}, {lon: -98, lat: 20},
            {lon: -100, lat: 22}, {lon: -103, lat: 25}, {lon: -106, lat: 28},
            {lon: -109, lat: 31}, {lon: -112, lat: 32}, {lon: -115, lat: 32}
          ]
        },
        {
          name: 'South America',
          color: '#3d6b2e',
          points: [
            {lon: -82, lat: 12}, {lon: -80, lat: 8}, {lon: -78, lat: 5},
            {lon: -75, lat: 2}, {lon: -72, lat: 0}, {lon: -70, lat: -2},
            {lon: -68, lat: -5}, {lon: -66, lat: -8}, {lon: -64, lat: -12},
            {lon: -62, lat: -15}, {lon: -60, lat: -18}, {lon: -58, lat: -22},
            {lon: -56, lat: -26}, {lon: -54, lat: -30}, {lon: -53, lat: -34},
            {lon: -52, lat: -38}, {lon: -53, lat: -42}, {lon: -55, lat: -46},
            {lon: -58, lat: -50}, {lon: -62, lat: -52}, {lon: -65, lat: -54},
            {lon: -68, lat: -55}, {lon: -70, lat: -53}, {lon: -72, lat: -50},
            {lon: -74, lat: -47}, {lon: -76, lat: -44}, {lon: -75, lat: -40},
            {lon: -74, lat: -36}, {lon: -73, lat: -32}, {lon: -72, lat: -28},
            {lon: -71, lat: -24}, {lon: -70, lat: -20}, {lon: -71, lat: -16},
            {lon: -73, lat: -12}, {lon: -75, lat: -8}, {lon: -77, lat: -5},
            {lon: -79, lat: -2}, {lon: -80, lat: 2}, {lon: -81, lat: 5},
            {lon: -82, lat: 8}
          ]
        },
        {
          name: 'Europe',
          color: '#4a7c3a',
          points: [
            {lon: -10, lat: 36}, {lon: -5, lat: 43}, {lon: 0, lat: 51},
            {lon: 3, lat: 61}, {lon: 10, lat: 64}, {lon: 15, lat: 68},
            {lon: 20, lat: 71}, {lon: 25, lat: 74}, {lon: 30, lat: 76},
            {lon: 35, lat: 75}, {lon: 40, lat: 74}, {lon: 45, lat: 72},
            {lon: 50, lat: 70}, {lon: 55, lat: 68}, {lon: 60, lat: 66},
            {lon: 58, lat: 62}, {lon: 55, lat: 58}, {lon: 50, lat: 54},
            {lon: 45, lat: 50}, {lon: 40, lat: 46}, {lon: 36, lat: 42},
            {lon: 32, lat: 38}, {lon: 28, lat: 34}, {lon: 23, lat: 32},
            {lon: 18, lat: 30}, {lon: 13, lat: 28}, {lon: 8, lat: 28},
            {lon: 3, lat: 30}, {lon: -2, lat: 32}, {lon: -5, lat: 34},
            {lon: -8, lat: 36}
          ]
        },
        {
          name: 'British Isles',
          color: '#4a7c3a',
          points: [
            {lon: -10, lat: 54}, {lon: -8, lat: 56}, {lon: -5, lat: 58},
            {lon: -2, lat: 60}, {lon: -1, lat: 58}, {lon: -3, lat: 56},
            {lon: -5, lat: 54}, {lon: -7, lat: 52}, {lon: -10, lat: 53}
          ]
        },
        {
          name: 'Africa',
          color: '#3d6b2e',
          points: [
            {lon: -17, lat: 21}, {lon: -15, lat: 15}, {lon: -12, lat: 10},
            {lon: -8, lat: 6}, {lon: -5, lat: 2}, {lon: -2, lat: -2},
            {lon: 3, lat: -5}, {lon: 8, lat: -10}, {lon: 12, lat: -15},
            {lon: 17, lat: -20}, {lon: 22, lat: -25}, {lon: 25, lat: -28},
            {lon: 28, lat: -32}, {lon: 30, lat: -34}, {lon: 32, lat: -35},
            {lon: 34, lat: -34}, {lon: 36, lat: -32}, {lon: 38, lat: -30},
            {lon: 40, lat: -26}, {lon: 42, lat: -22}, {lon: 44, lat: -18},
            {lon: 46, lat: -14}, {lon: 48, lat: -10}, {lon: 50, lat: -6},
            {lon: 51, lat: -2}, {lon: 50, lat: 2}, {lon: 48, lat: 6},
            {lon: 45, lat: 10}, {lon: 42, lat: 14}, {lon: 38, lat: 18},
            {lon: 35, lat: 22}, {lon: 32, lat: 26}, {lon: 28, lat: 28},
            {lon: 24, lat: 30}, {lon: 20, lat: 32}, {lon: 16, lat: 33},
            {lon: 12, lat: 34}, {lon: 8, lat: 35}, {lon: 5, lat: 34},
            {lon: 2, lat: 32}, {lon: -2, lat: 30}, {lon: -5, lat: 28},
            {lon: -8, lat: 26}, {lon: -10, lat: 24}, {lon: -15, lat: 22}
          ]
        },
        {
          name: 'Madagascar',
          color: '#3d6b2e',
          points: [
            {lon: 43, lat: -12}, {lon: 45, lat: -15}, {lon: 47, lat: -18},
            {lon: 48, lat: -22}, {lon: 47, lat: -25}, {lon: 45, lat: -26},
            {lon: 43, lat: -23}, {lon: 42, lat: -20}, {lon: 42, lat: -17},
            {lon: 43, lat: -14}
          ]
        },
        {
          name: 'Asia',
          color: '#4a7c3a',
          points: [
            {lon: 26, lat: 41}, {lon: 30, lat: 46}, {lon: 35, lat: 50},
            {lon: 40, lat: 55}, {lon: 45, lat: 60}, {lon: 50, lat: 65},
            {lon: 55, lat: 69}, {lon: 60, lat: 70}, {lon: 70, lat: 72},
            {lon: 80, lat: 75}, {lon: 90, lat: 78}, {lon: 100, lat: 78},
            {lon: 110, lat: 76}, {lon: 120, lat: 73}, {lon: 130, lat: 70},
            {lon: 140, lat: 68}, {lon: 150, lat: 66}, {lon: 160, lat: 64},
            {lon: 170, lat: 62}, {lon: 178, lat: 60}, {lon: 175, lat: 55},
            {lon: 170, lat: 50}, {lon: 165, lat: 45}, {lon: 160, lat: 40},
            {lon: 155, lat: 35}, {lon: 150, lat: 30}, {lon: 145, lat: 25},
            {lon: 140, lat: 20}, {lon: 135, lat: 15}, {lon: 130, lat: 10},
            {lon: 125, lat: 5}, {lon: 120, lat: 0}, {lon: 115, lat: -5},
            {lon: 110, lat: -7}, {lon: 105, lat: -5}, {lon: 100, lat: -2},
            {lon: 95, lat: 2}, {lon: 90, lat: 5}, {lon: 85, lat: 8},
            {lon: 80, lat: 10}, {lon: 75, lat: 12}, {lon: 70, lat: 14},
            {lon: 65, lat: 16}, {lon: 60, lat: 18}, {lon: 55, lat: 20},
            {lon: 50, lat: 22}, {lon: 45, lat: 24}, {lon: 40, lat: 26},
            {lon: 35, lat: 28}, {lon: 32, lat: 30}, {lon: 30, lat: 32},
            {lon: 28, lat: 34}, {lon: 26, lat: 38}
          ]
        },
        {
          name: 'Arabian Peninsula',
          color: '#8b7355',
          points: [
            {lon: 34, lat: 31}, {lon: 37, lat: 29}, {lon: 42, lat: 27},
            {lon: 47, lat: 25}, {lon: 52, lat: 23}, {lon: 57, lat: 21},
            {lon: 62, lat: 19}, {lon: 65, lat: 16}, {lon: 67, lat: 13},
            {lon: 68, lat: 9}, {lon: 65, lat: 7}, {lon: 60, lat: 8},
            {lon: 55, lat: 10}, {lon: 50, lat: 12}, {lon: 45, lat: 14},
            {lon: 40, lat: 16}, {lon: 35, lat: 18}, {lon: 32, lat: 20},
            {lon: 31, lat: 24}, {lon: 32, lat: 28}, {lon: 33, lat: 31}
          ]
        },
        {
          name: 'India',
          color: '#4a7c3a',
          points: [
            {lon: 68, lat: 24}, {lon: 72, lat: 22}, {lon: 76, lat: 20},
            {lon: 80, lat: 18}, {lon: 84, lat: 16}, {lon: 88, lat: 14},
            {lon: 91, lat: 12}, {lon: 94, lat: 10}, {lon: 96, lat: 8},
            {lon: 97, lat: 6}, {lon: 94, lat: 6}, {lon: 90, lat: 8},
            {lon: 86, lat: 10}, {lon: 82, lat: 12}, {lon: 78, lat: 14},
            {lon: 74, lat: 16}, {lon: 70, lat: 18}, {lon: 68, lat: 20},
            {lon: 68, lat: 24}
          ]
        },
        {
          name: 'Southeast Asia',
          color: '#4a7c3a',
          points: [
            {lon: 95, lat: 28}, {lon: 100, lat: 26}, {lon: 105, lat: 24},
            {lon: 109, lat: 22}, {lon: 114, lat: 20}, {lon: 118, lat: 18},
            {lon: 120, lat: 14}, {lon: 121, lat: 10}, {lon: 122, lat: 6},
            {lon: 120, lat: 6}, {lon: 115, lat: 8}, {lon: 110, lat: 10},
            {lon: 105, lat: 12}, {lon: 100, lat: 14}, {lon: 98, lat: 16},
            {lon: 97, lat: 20}, {lon: 96, lat: 24}, {lon: 95, lat: 28}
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
            {lon: 114, lat: -17}, {lon: 117, lat: -20}, {lon: 120, lat: -23},
            {lon: 123, lat: -26}, {lon: 126, lat: -29}, {lon: 129, lat: -32},
            {lon: 132, lat: -34}, {lon: 135, lat: -35}, {lon: 138, lat: -36},
            {lon: 141, lat: -37}, {lon: 145, lat: -38}, {lon: 148, lat: -40},
            {lon: 151, lat: -42}, {lon: 153, lat: -43}, {lon: 154, lat: -41},
            {lon: 155, lat: -39}, {lon: 156, lat: -37}, {lon: 157, lat: -35},
            {lon: 158, lat: -33}, {lon: 157, lat: -31}, {lon: 156, lat: -29},
            {lon: 154, lat: -27}, {lon: 152, lat: -25}, {lon: 150, lat: -23},
            {lon: 147, lat: -21}, {lon: 144, lat: -19}, {lon: 141, lat: -17},
            {lon: 138, lat: -15}, {lon: 135, lat: -14}, {lon: 132, lat: -13},
            {lon: 129, lat: -13}, {lon: 126, lat: -14}, {lon: 123, lat: -15},
            {lon: 120, lat: -16}, {lon: 117, lat: -17}, {lon: 114, lat: -17}
          ]
        },
        {
          name: 'New Zealand',
          color: '#4a7c3a',
          points: [
            {lon: 166, lat: -34}, {lon: 168, lat: -35}, {lon: 170, lat: -37},
            {lon: 172, lat: -39}, {lon: 174, lat: -41}, {lon: 176, lat: -43},
            {lon: 178, lat: -46}, {lon: 177, lat: -47}, {lon: 175, lat: -45},
            {lon: 173, lat: -43}, {lon: 171, lat: -41}, {lon: 169, lat: -39},
            {lon: 167, lat: -37}, {lon: 166, lat: -34}
          ]
        },
        {
          name: 'Greenland',
          color: '#e0e8f0',
          points: [
            {lon: -70, lat: 83}, {lon: -65, lat: 82}, {lon: -60, lat: 81},
            {lon: -55, lat: 80}, {lon: -50, lat: 79}, {lon: -45, lat: 78},
            {lon: -40, lat: 77}, {lon: -35, lat: 76}, {lon: -30, lat: 74},
            {lon: -25, lat: 72}, {lon: -20, lat: 70}, {lon: -18, lat: 68},
            {lon: -20, lat: 66}, {lon: -25, lat: 65}, {lon: -30, lat: 63},
            {lon: -35, lat: 62}, {lon: -40, lat: 61}, {lon: -45, lat: 60},
            {lon: -50, lat: 60}, {lon: -55, lat: 62}, {lon: -60, lat: 64},
            {lon: -65, lat: 66}, {lon: -68, lat: 68}, {lon: -70, lat: 70},
            {lon: -72, lat: 72}, {lon: -73, lat: 74}, {lon: -72, lat: 76},
            {lon: -71, lat: 78}, {lon: -70, lat: 80}, {lon: -70, lat: 83}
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
        },
        {
          name: 'Kamchatka',
          color: '#4a7c3a',
          points: [
            {lon: 156, lat: 56}, {lon: 159, lat: 54}, {lon: 162, lat: 52},
            {lon: 165, lat: 50}, {lon: 168, lat: 48}, {lon: 170, lat: 46},
            {lon: 172, lat: 44}, {lon: 174, lat: 42}, {lon: 176, lat: 40},
            {lon: 175, lat: 38}, {lon: 172, lat: 36}, {lon: 169, lat: 38},
            {lon: 166, lat: 40}, {lon: 163, lat: 42}, {lon: 160, lat: 44},
            {lon: 157, lat: 46}, {lon: 155, lat: 48}, {lon: 154, lat: 50},
            {lon: 155, lat: 52}, {lon: 156, lat: 54}
          ]
        },
        {
          name: 'Taiwan',
          color: '#4a7c3a',
          points: [
            {lon: 120, lat: 25}, {lon: 121, lat: 24}, {lon: 122, lat: 23},
            {lon: 121, lat: 22}, {lon: 120, lat: 23}, {lon: 120, lat: 24}
          ]
        },
        {
          name: 'Sri Lanka',
          color: '#3d6b2e',
          points: [
            {lon: 79, lat: 7}, {lon: 80, lat: 6}, {lon: 81, lat: 5},
            {lon: 80, lat: 4}, {lon: 79, lat: 5}, {lon: 79, lat: 6}
          ]
        },
        {
          name: 'Cuba',
          color: '#3d6b2e',
          points: [
            {lon: -85, lat: 23}, {lon: -82, lat: 22}, {lon: -79, lat: 21},
            {lon: -76, lat: 20}, {lon: -74, lat: 19}, {lon: -73, lat: 20},
            {lon: -75, lat: 21}, {lon: -78, lat: 22}, {lon: -81, lat: 23}
          ]
        },
        {
          name: 'Hispaniola',
          color: '#3d6b2e',
          points: [
            {lon: -74, lat: 20}, {lon: -72, lat: 19}, {lon: -70, lat: 18},
            {lon: -68, lat: 17}, {lon: -69, lat: 18}, {lon: -71, lat: 19},
            {lon: -73, lat: 20}
          ]
        }
      ];
    },
    
    _addTerrainDetails(ctx, width, height) {
      ctx.fillStyle = 'rgba(139, 115, 85, 0.3)';
      const mountains = [
        {lon: -117, lat: 40, size: 30},
        {lon: -105, lat: 39, size: 25},
        {lon: 5, lat: 46, size: 20},
        {lon: 38, lat: 2, size: 25},
        {lon: 73, lat: 35, size: 30}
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
        {x: toX(2.3), y: toY(48.8), population: 18},
        {x: toX(-0.1), y: toY(51.5), population: 19},
        {x: toX(13.4), y: toY(52.5), population: 17},
        {x: toX(116.4), y: toY(39.9), population: 25},
        {x: toX(121.4), y: toY(31.2), population: 28},
        {x: toX(139.7), y: toY(35.7), population: 30},
        {x: toX(127), y: toY(37.5), population: 22},
        {x: toX(77.2), y: toY(28.6), population: 20},
        {x: toX(151.2), y: toY(-33.8), population: 12},
        {x: toX(31.2), y: toY(30), population: 15},
        {x: toX(-43.2), y: toY(-22.9), population: 12},
        {x: toX(37.6), y: toY(55.7), population: 18}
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
        {lon: 77.2, lat: 28.6, intensity: 0.85}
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
      
      three.atmosphereGlow = new THREE.Mesh(glowGeometry, glowMaterial);
      three.scene.add(three.atmosphereGlow);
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
