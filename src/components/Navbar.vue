<template>
<nav class="navbar">
<div class="logo">Vue E‑shop</div>
<div class="links">
<router-link to="/">Home</router-link>
<router-link to="/products">Products</router-link>
<router-link to="/cart">Cart</router-link>
<router-link to="/about">About</router-link>
</div>
</nav>
</template>


<script>
export default {}
</script>


<style scoped>
.navbar {
display: flex;
justify-content: space-between;
align-items: center;
padding: 16px 32px;
background: linear-gradient(90deg, #1e3c72, #2a5298);
box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}


.logo {
color: white;
font-size: 22px;
font-weight: bold;
}


.links {
display: flex;
gap: 24px;
}


.links a {
color: white;
text-decoration: none;
font-weight: 600;
padding: 6px 12px;
border-radius: 6px;
transition: background 0.3s, transform 0.2s;
}


.links a:hover {
background: rgba(255,255,255,0.2);
transform: translateY(-2px);
}


.links a.router-link-active {
background: rgba(255,255,255,0.35);
}
</style>