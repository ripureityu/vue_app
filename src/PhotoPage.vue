<script setup lang="ts">
import Photo from './components/photo.vue'
import { ref,onMounted} from 'vue'

const photos = ref<Array<{ url: string; title: string; text: string }>>([])
onMounted(async () => {
    const resp = await fetch('https://jsonplaceholder.typicode.com/photos?_limit=10')
    const data = await resp.json()
    photos.value = data;
})
</script>

<template>
    <div v-for ="photo in photos":key="photo.url">
        <Photo 
            :url="photo.url"
            :title="photo.title" 
            :text="photo.text"
        />
    </div>
    <Photo 
        url="https://placehold.jp/10x10.png"
        title="Hero Image" 
        text="This is a hero image"
    />
    <Photo 
        url="https://placehold.jp/100x100.png" 
        title="Hero Image" 
        text="This is a hero image"
    />
    <Photo 
        url="https://placehold.jp/150x100.png" 
        title="Hero Image" 
        text="This is a hero image"
    />
</template>