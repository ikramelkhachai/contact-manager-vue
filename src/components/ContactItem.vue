<template>
  <tr>
    <td>{{ contact.name }}</td>
    <td>{{ contact.email }}</td>
    <td>{{ contact.phone }}</td>

    <td>
      <button class="btn btn-warning btn-sm me-2" @click="$emit('edit', contact)">
        Edit
      </button>

      <button class="btn btn-danger btn-sm" @click="$emit('delete')">
        Delete
      </button>
    </td>
  </tr>
</template>

<script>
export default {
  props: ["contact"]
};
</script>