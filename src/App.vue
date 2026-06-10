<script setup>
import Header from './components/Header.vue'
import LoginTabs from './components/LoginTabs.vue'
import LoginForm from './components/LoginForm.vue'
import BottomLinks from './components/BottomLinks.vue'
</script>

<template>
  <Header />

  <main class="main-content">

    <h1 class="title">
      CUBE 網路銀行
    </h1>

    <div class="login-card">

      <LoginTabs />

      <LoginForm />

    </div>

    <BottomLinks />

  </main>
</template>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:"Microsoft JhengHei",sans-serif;
}

body{
  background:linear-gradient(
    135deg,
    #e8f5e9 0%,
    #ffffff 100%
  );
  min-height:100vh;
}

.main-content{
  display:flex;
  flex-direction:column;
  align-items:center;
  margin-top:20px;
}

.title{
  margin-bottom:30px;
}

.login-card{
  background:white;
  width:90%;
  max-width:450px;
  border-radius:12px;
  overflow:hidden;
  box-shadow:0 10px 25px rgba(0,0,0,.05);
}
</style>