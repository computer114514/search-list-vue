<template>
    <table>
      <thead>
          <tr>
            <th v-for="item in props.gridColumns" :key="item"
            @click="changeSortMethods(item)">{{ item }}{{ isSortNameReverse?"▲":"▼" }}
            <!-- 我终于明白了，使用key啊，这样就能特殊化了！！！！！！！！！！！！ -->
          </th>
          </tr>
      </thead>
      <tbody>
        <tr v-for="item in gridData" :key="item">
          <td >{{ item.name }}</td>
          <td>{{ item.power }}</td>
        </tr>
      </tbody>
    </table>
</template>

<script lang="js" setup>
    import {ref} from "vue"
    const props=defineProps({
      isSortNameReverse:Boolean,
      gridColumns:Array,
      gridData:Array,
      // filterKey:String
    })
    // const sortNameReverse=ref(false)
    const gridData=ref([...props.gridData].sort((a,b)=>a.power-b.power))
    const isSortNameReverse=ref(props.isSortNameReverse)
    // props.isSortNameReverse=![...props.isSortNameReverse];

    //12.17展开运算符，可以拿出来并用[]接住，这样是一片新空间不改变原始值。
    //a-b从小到大
    //12.17,sort里面的a，b就是元素参数，不能把元素的属性拆出来当做参数
    function changeSortMethods(item){
      if(item==="name"){
        console.log("name");
        gridData.value=gridData.value.reverse()//翻转
        isSortNameReverse.value=!isSortNameReverse.value
      }
      else{
        console.log("power");
        gridData.value=gridData.value.reverse()//翻转
        isSortNameReverse.value=!isSortNameReverse.value
      }
    }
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
