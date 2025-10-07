<script>
export default {
  name: 'Pagination',
  props: {
    totalPages: {
      type: Number,
      required: true
    },
    page: {
      type: Number,
      required: true
    },
    changePageHandler: {
      type: Function,
      required: true
    }
  }
}
</script>

<template>
  <nav aria-label="pagination">
    <ul class="pagination pagination-sm">
      <li v-for="pageNumber of totalPages" :key="pageNumber" @click="changePageHandler(pageNumber-1)"
          :class="[page+1 == pageNumber && 'page-item active']"
          aria-current="page">
      <span class="page-link">
        {{ pageNumber }}
      </span>
      </li>
    </ul>
  </nav>
</template>

<style scoped>

</style>