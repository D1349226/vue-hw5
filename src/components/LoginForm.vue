<script setup>
const handleSubmit = (e) => {
  e.preventDefault()

  alert(
    "⚠️ 安全警示：這是一個資訊安全教學模擬網頁！\n\n您剛才輸入的資料已被攔截。在現實中，請務必確認網址為 cathaybk.com.tw 才能輸入個資。"
  )

  window.location.href =
    "https://165.npa.gov.tw/"
}
</script>

<template>
  <form class="form-body" @submit="handleSubmit">

    <div class="input-group">
      <div class="label-row">
        <label>身分證字號</label>

        <div class="remember-me">
          <input type="checkbox">
          <label>記住我</label>
        </div>
      </div>

      <input
        type="text"
        placeholder="請輸入身分證字號"
        required
      >
    </div>

    <div class="input-group">
      <label>用戶代號</label>

      <input
        type="text"
        placeholder="請輸入6至12位用戶代號英數混合"
        required
      >
    </div>

    <div class="input-group">
      <label>網銀密碼</label>

      <input
        type="password"
        placeholder="請輸入6至16位密碼英數混合"
        required
      >

      <div class="forgot-pw">
        申請/重設網銀密碼
      </div>
    </div>

    <button type="submit" class="login-btn">
      登入
    </button>

    <div class="divider">
      或
    </div>

    <div class="card-login">
      晶片金融卡登入 〉
    </div>

  </form>
</template>

<style scoped>
.form-body{
  padding:30px;
  display:flex;
  flex-direction:column;
  gap:20px;
}

.label-row{
  display:flex;
  justify-content:space-between;
  margin-bottom:8px;
}

input{
  width:100%;
  padding:12px;
  border:1px solid #ddd;
  border-radius:4px;
}

.login-btn{
  background:#002233;
  color:white;
  padding:15px;
  border:none;
  border-radius:4px;
}
</style>