<script setup lang="ts">
defineProps<{
    name: string
    email: string
}>()
</script>

<style scoped>
div {
    border: 1px solid #ccc;
    padding: 10px;
    margin: 10px;}
img {
    width: 20%;
    height: auto;
}

</style>

<template>
    <div>
        <h1>{{ name }}</h1>
        <p>{{ email }}</p>
    </div>
</template>