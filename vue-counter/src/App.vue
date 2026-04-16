<script setup>
import { ref } from 'vue'
const num = ref(0);

function decrease(){
  if(num.value > 0){
    num.value --;
  }
}

function increase(){
  num.value ++;
}

function reset(){
  num.value = 0;
}
</script>

<template>
  <div class="main">
      <div>当前值：{{ num }}</div>

  <button @click="decrease">-</button>
  <input type="number" v-model.number="num">
  <button @click="increase">+</button>
  <button @click="reset">重置</button>
  <div v-if="num === 0"> 最小值了 </div>
  <div v-else-if="num > 10"> 有点大了 </div>
    <div v-else> 正常范围 </div>
  </div>
</template>

<style scoped></style>
