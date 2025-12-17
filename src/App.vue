
<template>
  <form id="search">
    Search
    <input name="search" placeholder="search">
  </form>
  <SearchList :gridColumns="gridColumns" :gridData="gridData"
   :isSortNameReverse="isSortNameReverse" :isSortPowerBigToLittle="isSortPowerBigToLittle"></SearchList>
</template>

<script setup>
  import SearchList from "@/components/SearchList.vue"
  import {ref} from "vue"
  const gridColumns = ['name', 'power']
  const gridData = [
  { name: 'Chuck Norris', power: Infinity },
  { name: 'Bruce Lee', power: 9000 },
  { name: 'Jackie Chan', power: 7000 },
  { name: 'Jet Li', power: 8000 }
]
const isSortNameReverse=ref(false)
const isSortPowerBigToLittle=ref(false)

</script>

<style scoped>

</style>
