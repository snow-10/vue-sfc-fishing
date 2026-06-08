<script setup>
</script>

<template>
  <div class="breadcrumb-bar">
    <div class="breadcrumb-container">
      <a href="#">首頁</a> &gt; 
      <a href="#">查詢</a> &gt; 
      <a href="#">包裹查詢</a> &gt; 
      <span class="current-page">一般包裹查詢</span>
    </div>
  </div>
</template>

<style scoped>
.breadcrumb-bar {
    border-top: 1px solid #f0f0f0;
    border-bottom: 1px solid #e0e0e0;
    background-color: #ffffff;
    padding: 15px 5%;
    margin-bottom: 40px;
    text-align: left;
}

.breadcrumb-container {
    font-size: 14px;
    color: #888;
}

.breadcrumb-container a {
    color: #888;
    text-decoration: none;
}

.breadcrumb-container a:hover {
    text-decoration: underline;
}

.current-page {
    color: #888;
}
</style>