<template>
  <div class="card p-3 mb-4 shadow">

    <h4>
      {{ editingContact ? "✏️ Modifier contact" : "➕ Ajouter contact" }}
    </h4>

    <form @submit.prevent="submit">

      <input v-model="form.name" class="form-control mb-2" placeholder="Nom" />
      <input v-model="form.email" class="form-control mb-2" placeholder="Email" />
      <input v-model="form.phone" class="form-control mb-2" placeholder="Téléphone" />

      <button class="btn btn-primary me-2">
        {{ editingContact ? "Modifier" : "Ajouter" }}
      </button>

      <button v-if="editingContact" type="button" class="btn btn-secondary" @click="cancel">
        Annuler
      </button>

    </form>

  </div>
</template>

<script>
import axios from "axios";

export default {
  props: ["editingContact"],

  data() {
    return {
      form: { name: "", email: "", phone: "" }
    };
  },

  watch: {
    editingContact: {
      immediate: true,
      handler(val) {
        this.form = val ? { ...val } : { name: "", email: "", phone: "" };
      }
    }
  },

  methods: {
    async submit() {
      if (!this.form.name || !this.form.email || !this.form.phone) {
        alert("Tous les champs sont obligatoires");
        return;
      }

      if (this.editingContact) {
        await axios.put(`http://localhost:3000/contacts/${this.form.id}`, this.form);
      } else {
        await axios.post("http://localhost:3000/contacts", this.form);
      }

      this.$emit("refresh");
      this.$emit("cancelEdit");
      this.$emit("toast", "Opération réussie ✅");

      this.form = { name: "", email: "", phone: "" };
    },

    cancel() {
      this.$emit("cancelEdit");
    }
  }
};
</script>