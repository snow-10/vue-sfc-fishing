<script setup>
import { ref } from 'vue'

// 建立一個長度為 10 的響應式陣列，用來存放輸入的追蹤碼
const trackingNumbers = ref(Array(10).fill(''))

// 過濾非數字的輸入
const filterNumbers = (index) => {
  trackingNumbers.value[index] = trackingNumbers.value[index].replace(/[^0-9]/g, '')
}

// 清除重填
const clearInputs = () => {
  trackingNumbers.value = Array(10).fill('')
}

// 確認送出
const submitForm = () => {
  // 過濾掉空白的輸入框
  const validNumbers = trackingNumbers.value.filter(num => num.trim() !== '')

  if (validNumbers.length === 0) {
    alert("請至少輸入一筆包裹查詢號碼！")
  } else {
    alert("送出的包裹號碼有：\n" + validNumbers.join("\n"))
  }
}
</script>

<template>
  <div class="container">
    <h2 class="page-title">一般包裹查詢</h2>

    <div class="form-wrapper">
      <ul class="instructions">
        <li>輸入包裹查詢號碼時請勿輸入「-」或國字或是全形數字等符號。</li>
        <li>資料保留時間僅為三個月，您將無法查詢三個月之前的資料。</li>
      </ul>

      <h3 class="form-title">包裹查詢號碼</h3>

      <div class="input-container">
        <div class="input-row" v-for="(item, index) in trackingNumbers" :key="index">
          <label>{{ index + 1 }}.</label>
          <input 
            type="text" 
            class="tracking-input" 
            maxlength="12"
            v-model="trackingNumbers[index]"
            @input="filterNumbers(index)"
          >
        </div>
      </div>

      <div class="button-group">
        <button type="button" @click="clearInputs" class="btn">清除重填</button>
        <button type="button" @click="submitForm" class="btn">確認送出</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
    max-width: 800px;
    margin: 0 auto;
    text-align: center;
    padding: 0 20px 40px 20px;
}

.page-title {
    font-size: 22px;
    margin-bottom: 20px;
    font-weight: bold;
}

.form-wrapper {
    background-color: #ffffff;
    border: 6px solid #20A783;
    border-radius: 20px;
    padding: 40px;
    margin: 0 auto;
    max-width: 600px;
}

.instructions {
    text-align: left;
    color: #666;
    font-size: 16px;
    margin-bottom: 30px;
    padding-left: 20px;
    line-height: 1.6;
}

.form-title {
    font-size: 18px;
    margin-bottom: 20px;
    font-weight: bold;
}

.input-row {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 15px;
}

.input-row label {
    font-size: 16px;
    width: 30px;
    text-align: right;
    margin-right: 15px;
    font-weight: bold;
}

.input-row input {
    width: 250px;
    padding: 10px 15px;
    border: 1px solid #ccc;
    border-radius: 25px;
    font-size: 16px;
    outline: none;
    transition: border-color 0.3s;
}

.input-row input:focus {
    border-color: #20A783;
}

.button-group {
    margin-top: 30px;
    display: flex;
    justify-content: center;
    gap: 20px;
}

.btn {
    background-color: #20A783;
    color: white;
    border: none;
    padding: 10px 30px;
    font-size: 16px;
    border-radius: 25px;
    cursor: pointer;
    transition: background-color 0.3s;
}

.btn:hover {
    background-color: #178a6c;
}
</style>