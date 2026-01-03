<template>
<ProductList :products="products" />
</template>


<script>
import ProductList from '../components/ProductList.vue'


export default {
components: { ProductList },
data() {
return {
products: [
{ id: 1, name: 'Laptop', price: 800 },
{ id: 2, name: 'Phone', price: 500 }
]
}
}
}
</script>