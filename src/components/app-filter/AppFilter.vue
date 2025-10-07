<template>
  <div class="btn-group">
    <PrimaryButton class="btn"
                   type="button"
                   @click="filterHandler(btn.name)"
                   :class="[filterName === btn.name ? 'btn-dark' : 'btn-outline-dark']"
                   v-for="btn in filterButtons" :key="btn.name"
    >{{ btn.title }}
    </PrimaryButton>
  </div>
</template>


<script>
import MovieListItem from "@/components/movie-list-item/MovieListItem.vue";
import PrimaryButton from "@/ui-components/PrimaryButton.vue";

export default {
  components: {PrimaryButton, MovieListItem},
  props: {
    updateFilterHandler: {
      type: Function,
      required: true
    },
    filterName: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      filterButtons: [
        {
          title: "Barcha kinolar",
          name: "all"
        },
        {
          title: "Mashhur kinolar",
          name: "popular"
        },
        {
          title: "Eng ko'p ko'rilgan",
          name: "mostViewers"
        }
      ],
      filter: "all"
    }
  },
  methods: {
    filterHandler(filter) {
      this.filter = filter
      this.updateFilterHandler(filter)
    }
  }
}
</script>

<style scoped>

</style>