
<template>
  <section>
    <h2>Now Playing</h2>

    <div v-if="song" class="now-playing">
      <img :src="song.image_url" :alt="song.title">
      <h3>{{ song.title }}</h3>
      <p>{{ song.artist }}</p>
    </div>

    <p v-else>
      Select a song from your playlist.
    </p>
  </section>
</template>

<script>
export default {
  name: 'NowPlaying',
  props: ['song']
}
</script>
