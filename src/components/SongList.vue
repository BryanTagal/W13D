<template>
  <section>
    <h2>Song List</h2>

    <button
      v-for="song in songs"
      :key="song.song_id"
      class="song"
      @click="$emit('add-song', song)"
    >
      <img :src="song.image_url" :alt="song.title">
      <div>
        <strong>{{ song.title }}</strong>
        <p>{{ song.artist }}</p>
      </div>
      <span class="action">+</span>
    </button>
  </section>
</template>

<script>
export default {
  name: 'SongList',
  props: ['songs'],
  emits: ['add-song']
}
</script>