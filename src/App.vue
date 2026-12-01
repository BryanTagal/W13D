
<template>
  <main>
    <h1>My Music Playlist</h1>

    <div class="container">
      <SongList
        :songs="songs"
        @add-song="addSong"
      />

      <PlayList
        :playlist="playlist"
        @play-song="playSong"
      />

      <NowPlaying :song="currentSong" />
    </div>
  </main>
</template>

<script>
import SongList from './components/SongList.vue'
import PlayList from './components/PlayList.vue'
import NowPlaying from './components/NowPlaying.vue'

export default {
  name: 'App',

  components: {
    SongList,
    PlayList,
    NowPlaying
  },

  data() {
    return {
      songs: [
        {
          title: 'Blinding Lights',
          artist: 'The Weeknd',
          song_id: 1,
          image_url: 'https://placehold.co/150x150/991b1b/white?text=BL'
        },
        {
          title: 'Sunflower',
          artist: 'Post Malone & Swae Lee',
          song_id: 2,
          image_url: 'https://placehold.co/150x150/ca8a04/white?text=SF'
        },
        {
          title: 'Stay',
          artist: 'The Kid LAROI & Justin Bieber',
          song_id: 3,
          image_url: 'https://placehold.co/150x150/2563eb/white?text=ST'
        },
        {
          title: 'As It Was',
          artist: 'Harry Styles',
          song_id: 4,
          image_url: 'https://placehold.co/150x150/15803d/white?text=AW'
        },
        {
          title: 'Heat Waves',
          artist: 'Glass Animals',
          song_id: 5,
          image_url: 'https://placehold.co/150x150/9333ea/white?text=HW'
        }
      ],

      playlist: [],
      currentSong: null
    }
  },

  methods: {
    addSong(song) {
      if (!this.playlist.some(
        item => item.song_id === song.song_id
      )) {
        this.playlist.push(song)
      }
    },

    playSong(song) {
      this.currentSong = song
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #121212;
  color: white;
  font-family: Arial, sans-serif;
}

main {
  max-width: 1200px;
  margin: auto;
  padding: 30px;
}

h1 {
  text-align: center;
  color: #1ed760;
  margin-bottom: 35px;
}

.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

section {
  background: #212121;
  border-radius: 12px;
  padding: 20px;
}

h2 {
  margin-top: 0;
}

.song {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 12px;
  margin-bottom: 10px;
  border: none;
  border-radius: 8px;
  background: #303030;
  color: white;
  text-align: left;
  cursor: pointer;
}

.song:hover {
  background: #414141;
}

.song img {
  width: 50px;
  height: 50px;
  border-radius: 6px;
}

p {
  color: #b3b3b3;
  font-size: 14px;
}

.action {
  margin-left: auto;
  color: #1ed760;
  font-size: 22px;
}

.now-playing {
  text-align: center;
}

.now-playing img {
  width: 100%;
  max-width: 220px;
  border-radius: 10px;
}

@media (max-width: 800px) {
  .container {
    grid-template-columns: 1fr;
  }
}
</style>
