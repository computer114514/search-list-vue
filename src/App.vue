
<template>
  <div class="bigbox">
    <form id="search">
      Search
      <input name="search" placeholder="search" v-model="searchTerm" >
    </form>
    <SearchList :gridColumns="gridColumns" :gridData="gridData" :searchTerm="searchTerm"
      :isSortNameReverse="isSortNameReverse"></SearchList>
      <p>{{ searchTerm }}</p>
    </div>
</template>

<script setup>
  import SearchList from "@/components/SearchList.vue"
  import { ref} from "vue"
  const gridColumns = ['name', 'power']
  const gridData = ref([])
//searchGridData是真正要传过去的列表数据
const isSortNameReverse=ref(false)
// const isSortPowerBigToLittle=ref(false)
const searchTerm=ref("")

async function getHuiLv(){
  try{
    const response=await fetch("https://api.exchangerate-api.com/v4/latest/USD")
    if(!response.ok){
      throw new Error ("network error")
    }
    const result=await response.json()
    console.log("fetch success")
    gridData.value=result.rates
    return result
  }catch(error){
    console.error("获取失败",error)
    throw new Error("无法获取"+error.message)
  }
}
getHuiLv().then(data=>{
  console.log("汇率数据:",data.rates)
}).catch(err=>{
  console.error("错误",err)
})

//先响应式数据然后computed计算属性会破坏响应式
</script>

<style scoped>
  .bigbox{
    margin:50px auto;
  }
</style>
