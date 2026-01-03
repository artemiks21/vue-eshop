<template>
<div>
<ProductCard v-for="p in products" :key="p.id" :product="p" />
</div>
</template>


<script>
import ProductCard from './ProductCard.vue'


export default {
components: { ProductCard },
props: { products: Array }
}
</script>


<style scoped>
div {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  padding: 20px;
}
</style>
