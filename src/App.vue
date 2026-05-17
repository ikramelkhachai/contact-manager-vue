<template>
  <div class="container py-5">

    <h1 class="text-center mb-4">📒 Contact Manager</h1>

    <!-- SEARCH -->
    <input v-model="search" class="form-control mb-3" placeholder="🔍 Rechercher contact..." />

    <!-- FORM -->
    <ContactForm
      :editingContact="editingContact"
      @refresh="getContacts"
      @cancelEdit="editingContact = null"
      @toast="showToast"
    />

    <!-- LOADING -->
    <div v-if="loading" class="text-center">⏳ Loading...</div>

    <!-- LIST -->
    <ContactList
      v-if="!loading"
      :contacts="filteredContacts"
      @delete="deleteContact"
      @edit="editContact"
    />

    <!-- EMPTY -->
    <div v-if="!loading && filteredContacts.length === 0" class="alert alert-info mt-3">
      Aucun contact trouvé 😢
    </div>

    <!-- TOAST -->
    <div v-if="toast" class="alert alert-success mt-3">
      {{ toast }}
    </div>

  </div>
</template>

<script>
import axios from "axios";
import ContactForm from "./components/ContactForm.vue";
import ContactList from "./components/ContactList.vue";

export default {
  components: { ContactForm, ContactList },

  data() {
    return {
      contacts: [],
      editingContact: null,
      loading: false,
      search: "",
      toast: ""
    };
  },

  computed: {
    filteredContacts() {
      return this.contacts.filter(c =>
        c.name.toLowerCase().includes(this.search.toLowerCase())
      );
    }
  },

  mounted() {
    this.getContacts();
  },

  methods: {
    async getContacts() {
      this.loading = true;
      try {
        const res = await axios.get("http://localhost:3000/contacts");
        this.contacts = res.data;
      } catch (e) {
        alert("Erreur chargement");
      } finally {
        this.loading = false;
      }
    },

    async deleteContact(id) {
      if (!confirm("Supprimer ce contact ?")) return;

      await axios.delete(`http://localhost:3000/contacts/${id}`);
      this.getContacts();
      this.toastMessage("Contact supprimé ✅");
    },

    editContact(contact) {
      this.editingContact = contact;
    },

    toastMessage(msg) {
      this.toast = msg;
      setTimeout(() => this.toast = "", 2000);
    }
  }
};
</script>