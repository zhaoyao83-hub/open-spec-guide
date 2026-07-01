<script setup lang="ts">
import { computed, onMounted, reactive, ref, watch } from 'vue'

type FieldName = 'account' | 'password'

const REMEMBER_ME_KEY = 'authLogin.rememberMe'
const ACCOUNT_KEY = 'authLogin.account'

const account = ref('')
const password = ref('')
const rememberMe = ref(false)

const touched = reactive<Record<FieldName, boolean>>({
  account: false,
  password: false,
})

const fieldErrors = reactive<Partial<Record<FieldName, string>>>({})
const formError = ref('')
const submitting = ref(false)
const loggedIn = ref(false)
const successMessage = ref('')

const welcomeText = computed(() => (account.value ? `欢迎，${account.value}` : '欢迎'))

const accountPattern = /^[A-Za-z][A-Za-z0-9_]{3,31}$/

function isValidPassword(value: string) {
  if (value.length < 8 || value.length > 64) return false
  if (!/[A-Za-z]/.test(value)) return false
  if (!/\d/.test(value)) return false
  return true
}

function validateField(name: FieldName) {
  if (name === 'account') {
    const value = account.value
    if (!value) return '请输入账号'
    if (!accountPattern.test(value)) return '账号格式不正确'
    return undefined
  }

  const value = password.value
  if (!value) return '请输入密码'
  if (!isValidPassword(value)) return '密码格式不正确'
  return undefined
}

function validateAll() {
  fieldErrors.account = validateField('account')
  fieldErrors.password = validateField('password')
  return !fieldErrors.account && !fieldErrors.password
}

function onBlurField(name: FieldName) {
  touched[name] = true
  fieldErrors[name] = validateField(name)
}

function persistRememberMe() {
  if (rememberMe.value) {
    localStorage.setItem(REMEMBER_ME_KEY, 'true')
    localStorage.setItem(ACCOUNT_KEY, account.value)
  } else {
    localStorage.setItem(REMEMBER_ME_KEY, 'false')
    localStorage.removeItem(ACCOUNT_KEY)
  }
}

function loadRememberMe() {
  const remember = localStorage.getItem(REMEMBER_ME_KEY) === 'true'
  rememberMe.value = remember
  if (remember) {
    account.value = localStorage.getItem(ACCOUNT_KEY) ?? ''
  } else {
    account.value = ''
  }
}

async function mockLogin(input: { account: string; password: string }) {
  const delayMs = 400 + Math.floor(Math.random() * 401)
  await new Promise((resolve) => setTimeout(resolve, delayMs))

  const successAccount = 'demo_user'
  const successPassword = 'demo12345'
  return input.account === successAccount && input.password === successPassword
}

async function onSubmit() {
  if (submitting.value) return

  formError.value = ''
  successMessage.value = ''
  touched.account = true
  touched.password = true

  if (!validateAll()) return

  submitting.value = true
  try {
    const ok = await mockLogin({ account: account.value, password: password.value })
    if (ok) {
      loggedIn.value = true
      successMessage.value = '登录成功'
      if (rememberMe.value) persistRememberMe()
      return
    }

    formError.value = '账号或密码错误，请重试'
    password.value = ''
  } finally {
    submitting.value = false
  }
}

onMounted(() => {
  loadRememberMe()
})

watch(
  () => rememberMe.value,
  () => {
    persistRememberMe()
  },
)

watch(
  () => account.value,
  () => {
    if (rememberMe.value) localStorage.setItem(ACCOUNT_KEY, account.value)
    if (touched.account) fieldErrors.account = validateField('account')
  },
)

watch(
  () => password.value,
  () => {
    if (touched.password) fieldErrors.password = validateField('password')
  },
)
</script>

<template>
  <section id="center">
    <div class="card">
      <h1 class="title">登录</h1>

      <div v-if="loggedIn" class="success" role="status">
        <div class="success-title">{{ successMessage || '登录成功' }}</div>
        <div class="success-subtitle">{{ welcomeText }}</div>
      </div>

      <form v-else class="form" @submit.prevent="onSubmit">
        <div class="field">
          <label class="label" for="login-account">账号</label>
          <input
            id="login-account"
            v-model="account"
            class="input"
            type="text"
            inputmode="text"
            autocomplete="username"
            :disabled="submitting"
            :aria-invalid="Boolean(touched.account && fieldErrors.account)"
            @blur="onBlurField('account')"
          />
          <div v-if="touched.account && fieldErrors.account" class="error" role="alert">
            {{ fieldErrors.account }}
          </div>
        </div>

        <div class="field">
          <label class="label" for="login-password">密码</label>
          <input
            id="login-password"
            v-model="password"
            class="input"
            type="password"
            autocomplete="current-password"
            :disabled="submitting"
            :aria-invalid="Boolean(touched.password && fieldErrors.password)"
            @blur="onBlurField('password')"
          />
          <div v-if="touched.password && fieldErrors.password" class="error" role="alert">
            {{ fieldErrors.password }}
          </div>
        </div>

        <label class="remember">
          <input v-model="rememberMe" type="checkbox" :disabled="submitting" />
          记住我
        </label>

        <div v-if="formError" class="form-error" role="alert">{{ formError }}</div>

        <button class="submit" type="submit" :disabled="submitting">
          {{ submitting ? '登录中…' : '登录' }}
        </button>
      </form>
    </div>
  </section>
</template>

<style scoped>
.card {
  width: min(460px, 100%);
  box-sizing: border-box;
  padding: 28px;
  border: 1px solid var(--border);
  border-radius: 16px;
  background: var(--bg);
  box-shadow: var(--shadow);
  text-align: left;
}

.title {
  font-size: 32px;
  margin: 0 0 16px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.label {
  font-size: 14px;
  color: var(--text-h);
}

.input {
  height: 44px;
  padding: 0 12px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: transparent;
  color: var(--text-h);
  outline: none;
}

.input[aria-invalid='true'] {
  border-color: #e11d48;
}

.input:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.remember {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  user-select: none;
  font-size: 14px;
  color: var(--text-h);
}

.error {
  font-size: 13px;
  color: #e11d48;
}

.form-error {
  font-size: 14px;
  color: #e11d48;
  border: 1px solid rgba(225, 29, 72, 0.4);
  background: rgba(225, 29, 72, 0.08);
  padding: 10px 12px;
  border-radius: 10px;
}

.submit {
  width: 100%;
  height: 44px;
  border-radius: 10px;
  border: 1px solid transparent;
  background: var(--accent);
  color: white;
  font-size: 16px;
  cursor: pointer;
}

.submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.success-title {
  font-size: 18px;
  color: var(--text-h);
}

.success-subtitle {
  font-size: 14px;
  color: var(--text);
}

@media (max-width: 480px) {
  .card {
    padding: 20px 16px;
    border-radius: 14px;
  }

  .title {
    font-size: 28px;
  }
}
</style>
