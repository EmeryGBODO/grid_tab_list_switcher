<script setup>
defineProps({
    list:Array
})
</script>

<template>
    <div class="containeer">
    <span v-for="(tab, index) in list" key="index">
        {{ tab }}
    </span>
    </div>
</template>

<style scoped>
div{
    display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2px;
  text-align: center;
}
span{
    border: 1px solid;
border-radius: 5pxw;
}
</style>