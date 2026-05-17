<template>
  <table class="table table-striped shadow">

    <thead>
      <tr>
        <th>Nom</th>
        <th>Email</th>
        <th>Téléphone</th>
        <th>Actions</th>
      </tr>
    </thead>

    <tbody>
      <ContactItem
        v-for="c in contacts"
        :key="c.id"
        :contact="c"
        @delete="$emit('delete', c.id)"
        @edit="$emit('edit', c)"
      />
    </tbody>

  </table>
</template>

<script>
import ContactItem from "./ContactItem.vue";

export default {
  components: { ContactItem },
  props: ["contacts"]
};
</script>