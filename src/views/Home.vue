<template>
<section class="hero">
<h1>Welcome to E-shop</h1>
<p>Your place to buy modern electronics at the best prices.</p>
<router-link to="/products" class="cta">View Products</router-link>
</section>


<section class="features">
<div class="feature">
<h3>Fast delivery</h3>
<p>Get your products quickly and safely.</p>
</div>
<div class="feature">
<h3>Best prices</h3>
<p>We offer competitive prices on all items.</p>
</div>
<div class="feature">
<h3>Secure payment</h3>
<p>Your payments are protected.</p>
</div>
</section>
</template>


<script>
export default {}
</script>


<style scoped>
.hero {
text-align: center;
padding: 60px 20px;
}


.hero p {
margin: 20px 0;
font-size: 18px;
}


.cta {
display: inline-block;
padding: 12px 24px;
background: linear-gradient(135deg, #42b883, #2ecc71);
color: white;
text-decoration: none;
border-radius: 8px;
font-weight: bold;
}


.features {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
gap: 24px;
padding: 40px;
}


.feature {
background: white;
padding: 20px;
border-radius: 14px;
box-shadow: 0 6px 20px rgba(0,0,0,0.1);
text-align: center;
}
</style>