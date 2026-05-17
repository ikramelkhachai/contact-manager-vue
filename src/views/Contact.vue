<template>
  <div class="contact">
    <div class="form-box">
      <h2>Formulaire de contact</h2>

      <form @submit.prevent="handleSubmit">
        <label>Nom :</label>
        <input v-model="name" type="text" />
        <span class="error" v-if="errors.name">{{ errors.name }}</span>

        <label>Email :</label>
        <input v-model="email" type="email" />
        <span class="error" v-if="errors.email">{{ errors.email }}</span>

        <label>Message :</label>
        <textarea v-model="message"></textarea>
        <span class="error" v-if="errors.message">{{ errors.message }}</span>

        <button type="submit">Envoyer</button>
      </form>

      <div class="result">
        <p><strong>Nom :</strong> {{ name }}</p>
        <p><strong>Email :</strong> {{ email }}</p>
        <p><strong>Message :</strong> {{ message }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: '',
      email: '',
      message: '',
      errors: {}
    };
  },
  methods: {
    handleSubmit() {
      this.errors = {};

      // Nom
      if (!this.name) {
        this.errors.name = 'Le nom est requis.';
      }

      // Email
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!this.email) {
        this.errors.email = "L'email est requis.";
      } else if (!emailRegex.test(this.email)) {
        this.errors.email = "L'email n'est pas valide.";
      }

      // Message
      if (!this.message) {
        this.errors.message = 'Le message est requis.';
      }

      // Si OK
      if (Object.keys(this.errors).length === 0) {
        alert(`Message envoyé par ${this.name}`);

        this.name = '';
        this.email = '';
        this.message = '';
      }
    }
  }
};
</script>

<style scoped>
.contact {
  background-color: #87ceeb; /* bleu ciel */
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.form-box {
  background: white;
  padding: 25px;
  border-radius: 10px;
  width: 350px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

label {
  font-weight: bold;
}

input,
textarea {
  width: 100%;
  padding: 8px;
  margin-bottom: 5px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

button {
  width: 100%;
  padding: 10px;
  background-color: #00aaff;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #008ecc;
}

.error {
  color: red;
  font-size: 12px;
  margin-bottom: 10px;
  display: block;
}

.result {
  margin-top: 15px;
  font-size: 14px;
}
</style>