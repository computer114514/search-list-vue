<template>
    <table>
      <thead>
          <tr>
            <!-- <th v-for="item in props.gridColumns" :key="item"
            @click="changeSortMethods(item)">{{ item }}{{ isSortNameReverse?"▲":"▼" }}
            我终于明白了，使用key啊，这样就能特殊化了！！！！！！！！！！！！
          </th> -->
          <th @click="changeSortMethods()">代号{{ isSortNameReverse?"▲":"▼" }}</th>
          <th @click="changeSortMethods()">汇率{{ isSortNameReverse?"▲":"▼" }}</th>
          </tr>
      </thead>
      <tbody>
        <tr v-for="item in searchedGridData" :key="item">
          <td >{{ item.key }}</td>
          <td>{{ item.value }}</td>
        </tr>
      </tbody>
    </table>
</template>

<script lang="js" setup>
    import {ref,computed} from "vue"
    const props=defineProps({
      isSortNameReverse:Boolean,
      gridColumns:Array,
      gridData:Object,
      searchTerm:String
      // filterKey:String
    })
    // const sortNameReverse=ref(false)
    // console.log("Array",Object.entries(props.gridData).map(([key,value])=>({key,value})))
//entries作用于对象，对象的键值对转换为数组里的一个个二维数组，第一个是键第二个是值
const gridData=computed(()=>Object.entries(props.gridData).map(([key,value])=>({key,value})).sort((a,b)=>a.value-b.value))
// map(([key,value])=>({key:key,value:value}))等价于结构赋值[key,value],再返回{key:key,value:value}
console.log("grid data after process",gridData.value)
    // const gridData=computed(()=>Array.from(props.gridData).sort((a,b)=>a-b))
    //仅仅传入一次，gridData只改变一次
    const isSortNameReverse=ref(props.isSortNameReverse)
    // props.isSortNameReverse=![...props.isSortNameReverse];

    //12.17展开运算符，可以拿出来并用[]接住，这样是一片新空间不改变原始值。
    //a-b从小到大
    //12.17,sort里面的a，b就是元素参数，不能把元素的属性拆出来当做参数
    function changeSortMethods(){
      console.log("gridData is",gridData)
      gridData.value=gridData.value.reverse()//翻转
      isSortNameReverse.value=!isSortNameReverse.value
    }
    const searchedGridData=computed(
    ()=>{
      if(props.searchTerm===""){
        return gridData.value
      }
      console.log("去除空格",props.searchTerm.replace(/[ .]/g,""))
      return gridData.value.filter((item)=>
      item.key.replace(/ +/g,"").toLowerCase().includes(props.searchTerm.replace(/[ .]/g,"").toLowerCase())
      ||item.value.toString().replace(/[ .]/g,"").includes(props.searchTerm.replace(/[ .]/g,"")
      .replace(/\D+/g,"")||false))//输入不是数字，会变成空，12.18includes里包含false吗？都不包含
    }
)
</script>

<style scoped>

  table{
    background-color: white;
    border:2px solid #42b983;
    border-radius:3px;
  }
  th{
    background-color: #42b983;
  }
  th,td{
    min-width:120px;
  }
</style>
