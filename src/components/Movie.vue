<template>
  <div>
    <h2> Movie App</h2>

    <input v-model="newMovie" placeholder="Ajouter un film" />
    <button @click="addMovie">Ajouter</button>

    <ul>
      <li v-for="(movie, index) in movies" :key="index">
        {{ movie }}
        <button @click="deleteMovie(index)">Supprimer</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newMovie: "",
      movies: []
    }
  },
  methods: {
    addMovie() {
      if (this.newMovie !== "") {
        this.movies.push(this.newMovie)
        this.newMovie = ""
      }
    },
    deleteMovie(index) {
      this.movies.splice(index, 1)
    }
  }
}
</script>

<style scoped>

div {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border-radius: 15px;
  background: #f5f7fa;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  text-align: center;
  font-family: Arial, sans-serif;
}


h2 {
  margin-bottom: 20px;
}


input {
  width: 70%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8px;
  outline: none;
  margin-right: 5px;
}


button {
  padding: 10px 15px;
  border: none;
  border-radius: 8px;
  background: #4CAF50;
  color: white;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #45a049;
}


ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}


li {
  background: white;
  margin: 10px 0;
  padding: 10px;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}


li button {
  background: #e74c3c;
}

li button:hover {
  background: #c0392b;
}
</style>