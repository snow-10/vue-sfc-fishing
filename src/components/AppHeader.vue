<script setup>
// Header 目前為純靜態展示，不需特別的 JS 邏輯
</script>

<template>
  <header class="header">
    <div class="header-main">
      <div class="logo">
        <img src="/S__5054467.jpg" alt="Logo" id="logo-img" style="display: block; width: 180px; height: 50px;">
      </div>
      
      <nav class="main-nav">
        <a href="#">寄件</a>
        <span class="divider">|</span>
        <a href="#">查詢</a>
        <span class="divider">|</span>
        <a href="#">客戶服務</a>
        <span class="divider">|</span>
        <a href="#">個人會員</a>
        <span class="divider">|</span>
        <a href="#">契約客戶專區</a>
      </nav>

      <div class="search-container">
        <input type="text" placeholder="站內搜尋">
        <button type="button" class="search-btn">
          <svg viewBox="0 0 24 24" width="18" height="18" stroke="#333" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
    background-color: #ffffff;
    width: 100%;
}

.header-main {
    padding: 20px 5%; 
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo img {
    max-width: 100%;
    height: auto;
}

.main-nav {
    display: flex;
    align-items: center;
    gap: 20px;
}

.main-nav a {
    text-decoration: none;
    color: #000000;
    font-size: 20px;
    transition: color 0.2s;
}

.main-nav a:hover {
    color: #1fa08e;
}

.divider {
    color: #e0e0e0;
    font-weight: 300;
}

.search-container {
    display: flex;
    align-items: center;
    border: 1px solid #ccc;
    border-radius: 25px;
    padding: 5px 15px;
    background-color: #fff;
    width: 200px;
}

.search-container input {
    border: none;
    outline: none;
    font-size: 14px;
    padding: 5px;
    width: 100%;
}

.search-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 5px;
    display: flex;
    align-items: center;
    justify-content: center;
}
</style>