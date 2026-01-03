<template>
<div class="card">
<h3>{{ product.name }}</h3>
<p>{{ product.price }} €</p>
<BaseButton @click="add">Add</BaseButton>
</div>
</template>


<script>
import BaseButton from './BaseButton.vue'
import { useCartStore } from '../stores/cartStore'


export default {
components: { BaseButton },
props: { product: Object },
methods: {
add() {
useCartStore().add(this.product)
}
}
}
</script>

<style scoped>
.card {
  background: white;
  border-radius: 16px;
  padding: 20px;
  width: 220px;
  text-align: center;
  box-shadow: 0 8px 24px rgba(0,0,0,0.12);
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 40px rgba(0,0,0,0.18);
}

.card h3 {
  margin-bottom: 10px;
}

.card p {
  margin-bottom: 15px;
  font-size: 18px;
}
</style>

