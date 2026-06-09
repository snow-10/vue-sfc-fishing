<script setup>
import AppHeader from './components/AppHeader.vue'
import AppBreadcrumb from './components/AppBreadcrumb.vue'
import PackageTracker from './components/PackageTracker.vue'
</script>

<template>
  <AppHeader />
  <AppBreadcrumb />
  <PackageTracker />
</template>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: "微軟正黑體", "Microsoft JhengHei", Arial, sans-serif;
    background-color: #f9f9f9;
    color: #000000;
}
</style>