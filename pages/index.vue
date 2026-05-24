<template>
  <div class="container">
    
    <!-- HEADER -->
    <header class="header">
      <h1>Ancestra<span>AR</span></h1>
      <p>Explora nuestro patrimonio cultural por regiones</p>
    </header>

    <!-- ÁLBUMES -->
    <div class="albums">

      <div 
        v-for="(region, index) in regions" 
        :key="index" 
        class="album"
      >
        <h2>{{ region.name }}</h2>

        <div class="album-grid">
          <div 
            v-for="(img, i) in region.images" 
            :key="i" 
            class="mini-card"
            @click="openImage(img)"
          >
            <img :src="img.src" :alt="img.title" />
          </div>
        </div>

      </div>

    </div>

    <!-- MODAL -->
    <div v-if="selectedImage" class="modal" @click="closeImage">
      <img :src="selectedImage.src" class="modal-img" />
      <p class="modal-title">{{ selectedImage.title }}</p>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const selectedImage = ref(null)

const openImage = (img) => {
  selectedImage.value = img
}

const closeImage = () => {
  selectedImage.value = null
}

/* REGIONES REALES */
const regions = [
  {
    name: "Cultura Teotihuacana",
    images: [
      { src: "/img/img1.jpg", title: "Pirámide del Sol" },
      { src: "/img/img2.jpg", title: "Ciudad de Teotihuacán" },
      { src: "/img/img3.jpg", title: "Chalchiuhtlicue" }
    ]
  },
  {
    name: "Cultura Maya",
    images: [
      { src: "/img/img4.jpg", title: "Kukulcán" },
      { src: "/img/img5.jpg", title: "Chichén Itzá" },
      { src: "/img/img6.jpg", title: "Chac Mool" }
    ]
  },
  {
    name: "Cultura Zapoteca",
    images: [
      { src: "/img/img7.jpg", title: "Edificio J" },
      { src: "/img/img8.jpg", title: "Monte Albán" },
      { src: "/img/img9.jpg", title: "Dios Murciélago" }
    ]
  },
  {
    name: "Cultura Mexica (Azteca)",
    images: [
      { src: "/img/img10.jpg", title: "Templo Mayor" },
      { src: "/img/img11.jpg", title: "Tenochtitlan" },
      { src: "/img/img12.jpg", title: "Monolito" }
    ]
  },
  {
    name: "Zona Maya – Palenque",
    images: [
      { src: "/img/img13.jpg", title: "Templo de las Inscripciones" },
      { src: "/img/img14.jpg", title: "Palenque" },
      { src: "/img/img15.jpg", title: "Escultura de Palenque" }
    ]
  },
  {
    name: "Cultura Tolteca (Tula)",
    images: [
      { src: "/img/img16.jpg", title: "Templo de Tlahuizcalpantecuhtli" },
      { src: "/img/img17.jpg", title: "Ciudad de Tula" },
      { src: "/img/img18.jpg", title: "Atlantes de Tula" }
    ]
  }
]
</script>

<style scoped>

/* FONDO */
.container {
  min-height: 100vh;
  padding: 30px;
  background: linear-gradient(135deg, #2b1a12, #4a2c1d);
  font-family: 'Segoe UI', sans-serif;
  color: white;
}

/* HEADER */
.header {
  text-align: center;
  margin-bottom: 40px;
}

.header h1 {
  font-size: 3rem;
}

.header span {
  color: #ff7a18;
}

.header p {
  color: #ddd;
}

/* ÁLBUMES */
.albums {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

/* TARJETA REGIÓN */
.album {
  background: #3b2317;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 0 20px rgba(255,122,24,0.2);
  transition: 0.3s;
}

.album:hover {
  transform: translateY(-5px);
}

/* TÍTULO */
.album h2 {
  margin-bottom: 15px;
  color: #ff7a18;
}

/* GRID */
.album-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

/* MINI CARDS */
.mini-card {
  overflow: hidden;
  border-radius: 10px;
  cursor: pointer;
}

.mini-card img {
  width: 100%;
  height: 160px;
  object-fit: contain;
  background: #2b1a12;
  padding: 5px;
}

.mini-card {
  background: #2b1a12;
  border-radius: 12px;
  padding: 5px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.5);
}

.mini-card:hover img {
  transform: scale(1.1);
}

/* MODAL */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.9);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-img {
  max-width: 90%;
  max-height: 80%;
  border-radius: 15px;
  box-shadow: 0 0 25px rgba(255,122,24,0.5);
}

.modal-title {
  margin-top: 15px;
  font-size: 1.5rem;
  color: #ff7a18;
}

</style>