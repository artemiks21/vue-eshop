<template>
<CartItem v-for="(i, index) in items" :key="index" :item="i" :index="index" />
<p>Total: {{ total }} €</p>
</template>


<script>
import { useCartStore } from '../stores/cartStore'
import CartItem from '../components/CartItem.vue'


export default {
components: { CartItem },
computed: {
items() { return useCartStore().items },
total() { return useCartStore().total }
}
}
</script>

<style scoped>
p {
  font-size: 22px;
  font-weight: bold;
  margin: 20px;
}
</style>
