<template>
  <section>
    <h2>My Playlist</h2>

    <p v-if="playlist.length === 0">
      Pick a song to add to your playlist!
    </p>

    <button
      v-for="song in playlist"
      :key="song.song_id"
      class="song"
      @click="$emit('play-song', song)"
    >
      <img :src="song.image_url" :alt="song.title">
      <div>
        <strong>{{ song.title }}</strong>
        <p>{{ song.artist }}</p>
      </div>
      <span class="action">▶</span>
    </button>
  </section>
</template>

<script>
export default {
  name: 'PlayList',
  props: ['playlist'],
  emits: ['play-song']
}
</script>