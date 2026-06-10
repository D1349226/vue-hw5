<template>
  <div class="tabs">
    <div class="tab active">
      一般登入
    </div>

    <div class="tab">
      QR Code 登入
    </div>
  </div>
</template>

<style scoped>
.tabs{
  display:flex;
}

.tab{
  flex:1;
  text-align:center;
  padding:15px;
  background:#f5f5f5;
  cursor:pointer;
}

.active{
  background:white;
  color:#008230;
  border-top:4px solid #008230;
  font-weight:bold;
}
</style>