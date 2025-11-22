<template>
  <div class="container py-5">

    <h1 class="text-center mb-4 text-white">Tarea M6AE4 - ABP4</h1>

    
    <div class="mb-3">
      <label class="form-label text-white">Buscar Pokémon por nombre:</label>
      <input
        v-model="busqueda"
        @input="buscarPokemon"
        type="text"
        class="form-control"
        placeholder="Escribe el nombre..."
      />
    </div>

    
    <div
      v-if="busqueda && pokemonesFiltrados.length === 0"
      class="alert alert-danger"
    >
      El pokemon que desea buscar no existe
    </div>

    
    <div class="row g-4">
      <div
        v-for="pokemon in pokemonesFiltrados"
        :key="pokemon.id"
        class="col-12 col-sm-6 col-md-4 col-lg-3"
      >
        <div class="card text-center shadow tarjeta">
          <img
            :src="getPokemonImg(pokemon.id)"
            class="card-img-top p-3"
            alt="pokemon"
          />
          <div class="card-body">
            <h5 class="card-title text-capitalize">{{ pokemon.nombre }}</h5>
            <span class="badge bg-primary">ID: {{ pokemon.id }}</span>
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
      busqueda: "",
      dataPokemones: [
        {
          pokemones: [
            { id: "1", nombre: "pikachu" },
            { id: "2", nombre: "kakuna" },
            { id: "3", nombre: "beedrill" },
            { id: "4", nombre: "metapod" },
            { id: "5", nombre: "rattata" },
          ],
        },
      ],
      pokemonesFiltrados: [],
    };
  },

  mounted() {
   
    this.pokemonesFiltrados = this.dataPokemones[0].pokemones;
  },

  methods: {
    buscarPokemon() {
      const texto = this.busqueda.trim().toLowerCase();

      if (!texto) {
        this.pokemonesFiltrados = this.dataPokemones[0].pokemones;
        return;
      }

      this.pokemonesFiltrados = this.dataPokemones[0].pokemones.filter((p) =>
        p.nombre.toLowerCase().includes(texto)
      );
    },

    getPokemonImg(id) {
      return `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${id}.png`;
    },
  },
};
</script>

<style>
body {
  background-image: url("/img/fondo.jpg");
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
}

.tarjeta {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(4px);
  border-radius: 15px;
  transition: transform 0.2s ease;
}

.tarjeta:hover {
  transform: scale(1.05);
}
</style>
