<script>
export default {
  name: 'Box',
}
</script>

<template>
  <div class="box">
    <slot/>
  </div>
</template>

<style>
.box {
  margin-top: 1.5rem;
  padding: 1.5rem;
  border-radius: 4px;
  background-color: #fcfaf5;
  box-shadow: 15px 15px 15px 0 rgba(0, 0, 0, 0.15);
}
</style>