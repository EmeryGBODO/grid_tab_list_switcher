<script setup>
defineProps({
    list:Array
})
</script>

<template>
    <div>
    <ul>
        <li  v-for="(tab, index) in list" key="index">
        {{ tab }}
        </li>
    </ul>
    </div>
</template>

<style scoped>

</style>