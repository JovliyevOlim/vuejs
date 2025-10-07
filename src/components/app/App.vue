<template>
  <div class="app font-monospace">
    <div class="content">
      <AppInfo :allMoviesCount="movies.length"
               :favouriteMoviesCount="movies.filter((movie) =>movie.favourite).length"
      />
      <div class="search-panel">
        <SearchPanel :updateTermHandler="updateTermHandler"/>
        <AppFilter :updateFilterHandler="updateFilterHandler" :filterName="filter"/>
      </div>
      <!--      <MovieList  :movies="movies" @onLike="onLikeHandler" @onFavourite="onFavouriteHandler"/>-->
      <Box v-if="!movies.length && !isLoading"><p class="text-center text-danger fs-3">Kinolar yo'q</p></Box>
      <Box v-else-if="isLoading" class="d-flex justify-content-center">
        <Loader/>
      </Box>
      <MovieList v-else :movies="onFilterHandler(onSearchHandler(movies,term),filter)" @onToggle="onToggleHandler"
                 @onRemove="onRemoveHandler"/>
      <Box class="d-flex justify-content-center">
        <Pagination :totalPages="totalPages" :page="page" :changePageHandler="changePageHandler"/>
      </Box>
      <MovieAddForm @addMovie="addMovie" v-if="filter === 'all'"/>
    </div>
  </div>
</template>

<script>
import AppInfo from "@/components/app-info/AppInfo.vue";
import SearchPanel from "@/components/search-panel/SearchPanel.vue";
import AppFilter from "@/components/app-filter/AppFilter.vue";
import MovieList from "@/components/movie-list/MovieList.vue";
import MovieAddForm from "@/components/MovieAddForm/MovieAddForm.vue";
import axios from "axios";

export default {
  components: {MovieAddForm, MovieList, AppFilter, SearchPanel, AppInfo},
  data() {
    return {
      movies: [],
      term: '',
      filter: "all",
      isLoading: false,
      limit: 10,
      page: 0,
      totalPages: 0,
    }
  },
  methods: {
    async addMovie(item) {
      try {
        const response = await axios.post("https://jsonplaceholder.typicode.com/posts", item);
        this.movies.push(response.data);
      } catch (error) {
        alert(error.message);
      }
    },
    onToggleHandler({id, prop}) {
      this.movies = this.movies.map((item) => {
        if (item.id === id) {
          return {...item, [prop]: !item[prop]};
        }
        return item;
      })
    },
    async onRemoveHandler(id) {
      try {
        const response = await axios.delete(`https://jsonplaceholder.typicode.com/posts/${id}`);
        this.movies = this.movies.filter(item => item.id !== id)

      } catch (error) {
        alert(error.message);
      }
    },
    onSearchHandler(arr, term) {
      if (term.length === 0) {
        return arr;
      } else {
        return arr.filter((item) => item.name.toLowerCase().includes(term.toLowerCase()));
      }
    },
    onFilterHandler(arr, filter) {
      switch (filter) {
        case "popular":
          return arr.filter((item) => item.like);
        case "mostViewers":
          return arr.filter((item) => item.viewers > 500);
        default:
          return arr
      }
    },
    updateTermHandler(term) {
      this.term = term;
    },
    updateFilterHandler(filter) {
      this.filter = filter;
    },
    mountedLog() {
      console.log('Mounted')
    },
    updatedLog() {
      console.log('Updated')
    },
    async fetchMovies() {
      try {
        this.isLoading = true;
        const response = await axios.get("https://jsonplaceholder.typicode.com/posts", {
          params: {
            _limit: this.limit,
            _page: this.page,
          }
        });
        const newArr = response.data.map((item) => ({
          id: item.id,
          name: item.title,
          like: false,
          favourite: false,
          viewers: item.id = 20
        }))
        this.totalPages = Math.ceil(response.headers['x-total-count'] / this.limit)
        this.movies = newArr;
      } catch (error) {
        console.log(error);
      } finally {
        this.isLoading = false;
      }
    },
    changePageHandler(pageNumber) {
      this.page = pageNumber;
    }
  },
  mounted() {
    this.mountedLog();
    this.fetchMovies();

  },
  updated() {
    this.updatedLog();
  },
  watch: {
    page() {
      this.fetchMovies();
    }
  }
}
</script>

<style>
.app {
  height: 100vh;
  color: #000;
}

.content {
  width: 1000px;
  min-height: 700px;
  background: #fff;
  margin: 0 auto;
  padding: 5rem 0;
}

.search-panel {
  margin-top: 2rem;
  padding: 1.5rem;
  background-color: #fcfaf5;
  border-radius: 4px;
  box-shadow: 15px 15px 15px rgba(0, 0, 0, 0.2);
}
</style>