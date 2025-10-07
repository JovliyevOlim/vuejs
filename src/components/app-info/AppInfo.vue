<template>
  <Box>
    <div class="fs-3 text-uppercase">Barcha kinolar soni: {{ allMoviesCount }} ta</div>
    <div class="fs-4 text-uppercase">Ko'rilgan kinolar soni: {{ favouriteMoviesCount }} ta</div>
  </Box>
</template>

<script>

export default {
  props: {
    allMoviesCount: {
      type: Number,
      required: true
    },
    favouriteMoviesCount: {
      type: Number,
      required: true
    }
  }
}
</script>
<style scoped>
</style>