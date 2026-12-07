<script setup lang="ts">
import user from './components/user.vue'
import { ref,onMounted} from 'vue'

const users = ref<Array<{ name: string; email: string }>>([])
onMounted(async () => {
    const resp = await fetch('https://jsonplaceholder.typicode.com/users')
    const data = await resp.json()
    users.value = data;
})
</script>

<template>
    <div v-for ="user in users":key="user.email">
        <user 
            :name="user.name"
            :email="user.email"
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