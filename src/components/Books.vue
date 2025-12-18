<template>
  <div class="container">
    <h1>📚 Library Books</h1>

    <p v-if="loading">Loading books...</p>
    <p v-if="error" class="error">{{ error }}</p>

    <table v-if="books.length">
      <thead>
        <tr>
          <th>SI.NO</th>
          <th>Book Name</th>
          <th>Author</th>
          <th>Genre</th>
          <th>Year Published</th>
          <th>Quantity</th>
          <th>Student Name</th>
          <th>Borrowed Time</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="book in books" :key="book['SI.NO']">
          <td>{{ book['SI.NO'] }}</td>
          <td>{{ book['Book Name'] }}</td>
          <td>{{ book['Author'] }}</td>
          <td>{{ book['Genre'] }}</td>
          <td>{{ book['Year Published'] }}</td>
          <td>{{ book['Quantity'] }}</td>
          <td>{{ book['Student Name'] }}</td>
          <td>{{ book['Borrowed Time'] }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"

const books = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const response = await fetch(
      "https://aspirin.pythonanywhere.com/api/books"
    )

    const result = await response.json()
    books.value = result.data
  } catch (e) {
    alert(e);
    error.value = "Failed to load books";
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: auto;
  padding: 20px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 10px;
  border: 1px solid #ccc;
}

th {
  background-color: #f5f5f5;
}

.error {
  color: red;
}
</style>
