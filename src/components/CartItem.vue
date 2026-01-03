<template>
<div>
{{ item.name }} - {{ item.price }} €
<button @click="remove">X</button>
</div>
</template>


<script>
import { useCartStore } from '../stores/cartStore'


export default {
props: { item: Object, index: Number },
methods: {
remove() {
useCartStore().remove(this.index)
}
}
}
</script>

<style scoped>
div {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
  padding: 14px 20px;
  margin: 12px 20px;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

button {
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 6px 12px;
  cursor: pointer;
}

button:hover {
  background: #c0392b;
}
</style>

