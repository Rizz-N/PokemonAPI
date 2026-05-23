<script setup>
const route = useRoute();

const { data, pending, error } = await useFetch(
  `https://pokeapi.co/api/v2/pokemon/${route.params.name}`
);

const getTypeColor = (type) => {
  const colors = {
    fire: "#F08030",
    water: "#6890F0",
    grass: "#78C850",
    electric: "#F8D030",
    psychic: "#F85888",
    ice: "#98D8D8",
    dragon: "#7038F8",
    dark: "#705848",
    fairy: "#EE99AC",
    fighting: "#C03028",
    poison: "#A040A0",
    ground: "#E0C068",
    flying: "#A890F0",
    bug: "#A8B820",
    rock: "#B8A038",
    ghost: "#705898",
    steel: "#B8B8D0",
    normal: "#A8A878",
  };

  return colors[type] || "#777";
};
</script>

<template>
  <div class="detail-container">
    <p v-if="pending" class="status">
      Loading...
    </p>

    <p v-else-if="error" class="status">
      Pokemon tidak ditemukan
    </p>

    <div
      v-else
      class="pokemon-card"
      :style="{
        background: `linear-gradient(
          180deg,
          ${getTypeColor(data.types[0].type.name)},
          #f7d02c
        )`,
      }"
    >
      <!-- Top -->
      <div class="card-top">
        <h1>
          {{ data.name }}
        </h1>

        <span class="hp">
          HP {{ data.stats[0].base_stat }}
        </span>
      </div>

      <!-- Image -->
      <div class="image-box">
        <img
          :src="data.sprites.other['official-artwork'].front_default"
          :alt="data.name"
        />
      </div>

      <!-- Types -->
      <div class="types">
        <span
          v-for="item in data.types"
          :key="item.type.name"
          class="type-badge"
        >
          {{ item.type.name }}
        </span>
      </div>

      <!-- Info -->
      <div class="info">
        <h3>Abilities</h3>

        <ul>
          <li
            v-for="item in data.abilities"
            :key="item.ability.name"
          >
            {{ item.ability.name }}
          </li>
        </ul>
      </div>

      <!-- Footer -->
      <NuxtLink to="/" class="back-btn">
        Back
      </NuxtLink>
    </div>
  </div>
</template>

<style scoped>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
  text-decoration: none;
  list-style: none;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.detail-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #1e293b;
  padding: 20px;
}

/* Pokemon Card */
.pokemon-card {
  width: 360px;
  border-radius: 20px;
  padding: 14px;
  border: 10px solid #ffd700;
  box-shadow:
    0 10px 25px rgba(0,0,0,0.4),
    inset 0 0 10px rgba(255,255,255,0.3);
}

/* Top */
.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.card-top h1 {
  text-transform: capitalize;
  font-size: 28px;
  color: #111;
  font-weight: 800;
}

.hp {
  font-weight: bold;
  background: rgba(255,255,255,0.7);
  padding: 6px 12px;
  border-radius: 999px;
}

/* Image */
.image-box {
  background:
    linear-gradient(
      135deg,
      rgba(255,255,255,0.8),
      rgba(255,255,255,0.3)
    );
  border: 5px solid #f8e16c;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  justify-content: center;
  margin-bottom: 16px;
}

.image-box img {
  width: 220px;
  height: 220px;
  object-fit: contain;
  filter: drop-shadow(0 10px 10px rgba(0,0,0,0.3));
}

/* Types */
.types {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 18px;
}

.type-badge {
  background: rgba(255,255,255,0.8);
  padding: 6px 14px;
  border-radius: 999px;
  font-weight: bold;
  text-transform: capitalize;
}

/* Info */
.info {
  background: rgba(255,255,255,0.75);
  border-radius: 12px;
  padding: 16px;
}

.info h3 {
  margin-bottom: 10px;
  font-size: 20px;
}

.info li {
  margin-bottom: 8px;
  text-transform: capitalize;
  font-weight: 500;
}

/* Button */
.back-btn {
  display: block;
  margin-top: 18px;
  text-align: center;
  background: #111827;
  color: white;
  padding: 12px;
  border-radius: 10px;
  font-weight: bold;
  transition: 0.2s;
}

.back-btn:hover {
  background: #374151;
}

/* Status */
.status {
  color: white;
  font-size: 20px;
}
</style>