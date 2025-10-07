<script>
export default {
  name: "Input",
  props: {
    modelValue: [Number, String],
  },
  methods: {
    updateInput(e) {
      this.$emit('update:modelValue', e.target.value)
    }
  }
}
</script>

<template>
  <input type="text" class="form-control" :value="modelValue" @input="updateInput">
</template>

<style>

</style>