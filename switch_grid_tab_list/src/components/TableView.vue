<script setup>
defineProps({
    list:Array
})
</script>

<template>
    <div>
    <table>
        <tr v-for="(tab, id) in list" :key="id">
            <td>
                {{ tab }}
            </td>
        </tr>
    </table>
    </div>
</template>

<style scoped>
td{
    border: 1px solid;
  
}
table{
    border-collapse: collapse;
}
</style>