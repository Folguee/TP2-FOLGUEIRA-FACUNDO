<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <div class="container-fluid mt-3">
    <!-- Filtros -->
    <input
      type="text"
      class="form-control mb-2"
      v-model="filtroNombre"
      placeholder="Buscar por nombre o apellido..."
    />

    <input
      type="text"
      class="form-control mb-2"
      v-model="filtroDni"
      placeholder="Buscar por DNI..."
    />

    <!-- Advertencia -->
    <div v-if="mostrarAdvertencia" class="alert alert-warning mt-2">
      Ingrese al menos 3 caracteres en el filtro que esté usando.
    </div>

    <!-- Resultados -->
    <div class="card-deck m-0">
      <div class="row">
        <div class="col" v-for="persona in personasFiltradas" :key="persona.dni">
          <div class="card mb-3">
            <div class="card-body">
              <h5 class="card-title">{{ getNombreCompleto(persona) }}</h5>
              <p class="card-text">DNI: {{ persona.dni }}</p>
              <a href="#" class="card-link">{{ persona.correo }}</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      filtroNombre: "",
      filtroDni: "",
      personas: [
        { nombre: "Daniel", apellido: "Sanchez", correo: "daniel@hotmail.com", dni: "20442873" },
        { nombre: "Juan", apellido: "Perez", correo: "juan@gmail.com", dni: "12345678" },
        { nombre: "Ana", apellido: "Suarez", correo: "ana@gmail.com", dni: "87654321" },
      ],
    };
  },
  computed: {
    personasFiltradas() {
      return this.personas.filter((persona) => {
        let coincideNombre = true;
        let coincideDni = true;

        if (this.filtroNombre.length >= 3) {
          const completo = `${persona.nombre} ${persona.apellido}`.toLowerCase();
          coincideNombre = completo.includes(this.filtroNombre.toLowerCase());
        }

        if (this.filtroDni.length >= 3) {
          coincideDni = persona.dni.includes(this.filtroDni);
        }

        return coincideNombre && coincideDni;
      });
    },
    mostrarAdvertencia() {
      return (
        (this.filtroNombre.length > 0 && this.filtroNombre.length < 3) ||
        (this.filtroDni.length > 0 && this.filtroDni.length < 3)
      );
    },
  },
  methods: {
    getNombreCompleto(persona) {
      return `${persona.nombre} ${persona.apellido}`;
    },
  },
};
</script>


<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
