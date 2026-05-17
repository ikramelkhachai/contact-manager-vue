<template>
  <div>
    <h2>Liste des étudiants</h2>

    <button @click="fetchStudents">Charger les étudiants</button>

    <ul v-if="students.length">
      <li v-for="student in students" :key="student.id">
        {{ student.name }} - {{ student.age }} ans
      </li>
    </ul>

    <p v-else>Aucun étudiant chargé</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      students: [],
    };
  },
  methods: {
    async fetchStudents() {
      try {
        const response = await fetch("http://localhost:3001/students");
        const data = await response.json();

        // Important : accéder à "students" dans le JSON
        this.students = data;

      } catch (error) {
        console.error("Erreur lors du fetch :", error);
      }
    },
  },
};
</script>