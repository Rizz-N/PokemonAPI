<script setup>
import { ref, computed } from "vue";

const limit = 20;
const currentPage = ref(1);

const offset = computed(() => {
  return (currentPage.value - 1) * limit;
});

const { data, pending, error } = await useFetch(() =>
  `https://pokeapi.co/api/v2/pokemon/?limit=${limit}&offset=${offset.value}`,
);

const totalPage = computed(() => {
  if (!data.value) return 0;

  return Math.ceil(data.value.count / limit);
});

const nextPage = () => {
  if (currentPage.value < totalPage.value) {
    currentPage.value++;
  }
};

const prevPage = () => {
  if (currentPage.value > 1) {
    currentPage.value--;
  }
};
</script>

<template>
  <div class="container">
    <div class="card">
      <p>Learn API - Programing II tasks - Muhammad Alfarizi Ishaq </p>
      <h1 class="title">Pokemon List</h1>

      <!-- Loading -->
      <p v-if="pending" class="loading">Loading...</p>

      <!-- Error -->
      <p v-else-if="error" class="error">
        Gagal mengambil data.
      </p>

      <!-- Table -->
      <table v-else class="table">
        <thead>
          <tr>
            <th>No</th>
            <th>Pokemon Name</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="(item, index) in data.results"
            :key="item.name"
          >
            <td>
              {{ offset + index + 1 }}
            </td>

            <td class="name">
              {{ item.name }}
            </td>

            <td>
              <NuxtLink
                :to="`/pokemon/${item.name}`"
                class="detail-btn"
              >
                Detail
              </NuxtLink>
            </td>
          </tr>
        </tbody>
      </table>

      <!-- Pagination -->
      <div class="pagination">
        <button
          @click="prevPage"
          :disabled="currentPage === 1"
          class="page-btn"
        >
          Prev
        </button>

        <span class="page-info">
          Page {{ currentPage }} / {{ totalPage }}
        </span>

        <button
          @click="nextPage"
          :disabled="currentPage === totalPage"
          class="page-btn"
        >
          Next
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
*{
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f4f4f5;
  padding: 20px;
}

.card {
  width: 100%;
  max-width: 800px;
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.title {
  font-size: 28px;
  font-weight: bold;
  margin-bottom: 20px;
  color: #111827;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table th {
  background: #111827;
  color: white;
  padding: 14px;
  text-align: left;
}

.table td {
  padding: 14px;
  border-bottom: 1px solid #e5e7eb;
}

.table tr:hover {
  background: #f9fafb;
  transition: 0.2s;
}

.name {
  text-transform: capitalize;
}

.loading,
.error {
  font-size: 16px;
  padding: 10px 0;
}

.error {
  color: red;
}

.detail-btn {
  background: #111827;
  color: white;
  padding: 8px 14px;
  border-radius: 8px;
  text-decoration: none;
  transition: 0.2s;
}

.detail-btn:hover {
  background: #374151;
}

.pagination {
  margin-top: 24px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
}

.page-btn {
  border: none;
  background: #111827;
  color: white;
  padding: 10px 18px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s;
}

.page-btn:hover {
  background: #374151;
}

.page-btn:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}

.page-info {
  font-weight: 600;
}
</style>