<template>
<button class="btn"><slot /></button>
</template>


<script>
export default {}
</script>


<style scoped>
.btn {
  padding: 10px 18px;
  background: linear-gradient(135deg, #42b883, #2ecc71);
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 14px rgba(0,0,0,0.25);
}
</style>
