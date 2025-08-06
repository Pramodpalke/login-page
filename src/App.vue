<template>
  <v-app>
    <v-main>
      <!-- Fixed Company Logo Top Left -->
      <v-img
        src="public/noaxs_logo_full (1).png"
        alt="Company Logo"
        class="company-logo"
        max-width="170"
        contain
      />
      <!-- Main Flex Parent -->
      <v-container
        fluid
        class="d-flex align-center justify-center login-container"
        style="height: 80vh; padding-top: 60px; width: fit-content"
        ;
      >
        <!-- Horizontal Flex row: Card + Poster -->
        <div
          style="
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 480px;
            width: 100%;
            max-width: 900px;
          "
        >
          <!-- Login Card column -->
          <div style="width: 100%; max-width: 400px">
            <v-card elevation="6" class="pa-8 rounded-lg login-card" style="width: 100%">
              <div class="text-center mb-8">
                <div class="reconx-title mb-2">RECONX</div>
              </div>
              <!-- Login Form -->
              <v-alert v-if="loginError" v-model="loginError" type="error" class="mb-4">
                {{ loginError }}
              </v-alert>
              <v-form @submit.prevent="login">
                <v-text-field
                  v-model="username"
                  label="Email or phone"
                  outlined
                  required
                  class="mb-4 login-field"
                  background-color="#fff"
                  density="comfortable"
                  style="border-radius: 7px"
                ></v-text-field>
                <v-text-field
                  v-model="password"
                  :type="showPassword ? 'text' : 'password'"
                  label="Password"
                  :append-inner-icon="showPassword ? 'mdi-eye-off' : 'mdi-eye'"
                  @click:append="showPassword = !showPassword"
                  outlined
                  required
                  class="mb-4 login-field"
                  style="border-radius: 7px"
                  background-color="#fff"
                  density="comfortable"
                ></v-text-field>
                <div class="forgot-password-row">
                  <a href="#" class="forgot-password-link" @click.prevent="forgotPassword"
                    >Forgot Password?</a
                  >
                </div>
                <v-checkbox
                  v-model="keepMeLoggedIn"
                  label="Keep me logged in"
                  density="compact"
                  hide-details
                  :ripple="false"
                  class="keep-logged-in-checkbox"
                ></v-checkbox>
                <v-btn type="submit" color="primary" block large class="login-btn"> Sign in </v-btn>
                <div class="or-divider my-5">
                  <span>or</span>
                </div>
                <!-- Google Sign In Button -->
                <v-btn block outlined class="signin-btn mb-10">
                  <v-img src="/google_logo.png" />
                  Sign in with Google
                </v-btn>
                <!-- Apple Sign In Button -->
                <v-btn block outlined class="signin-btn">
                  <v-icon class="mr-3" size="20">mdi-apple</v-icon>
                  Sign in with Apple
                </v-btn>
              </v-form>
            </v-card>
            <div class="new-to-reconx mt-2">
              New to RECONX? <a href="#" class="join-now-link">Join Now</a>
            </div>
          </div>

          <!-- Poster (image on the right). Will hide on xs/sm screens -->
          <img
            src="C:\Users\Admin\Desktop\Login-RECONX\public\right-Img-removebg-preview.png"
            alt="welcome poster"
            class="d-none d-md-block welcome-image"
            style="max-width: 350px; width: 100%; border-radius: 12px"
          />
          <!-- If you want a Vuetify <v-img> instead, just swap above img for:
          <v-img
            src="public/right-Img-removebg-preview.png"
            alt="welcome poster"
            max-width="350"
            class="d-none d-md-block"
            style="width: 100%; border-radius: 12px;"
          /> -->
        </div>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

const username = ref('')
const password = ref('')
const showPassword = ref(false)
const loginError = ref('')
const keepMeLoggedIn = ref(false)

function login() {
  if (!username.value || !password.value) {
    loginError.value = 'Both fields are required!'
    return
  }
  loginError.value = ''
  alert(`Logged in as ${username.value}`)
}

function forgotPassword() {
  alert('Forgot password flow (not implemented)')
}
</script>

<style>
/* Ensure ancestors fill the height for vertical centering reliability */
html,
body,
#app {
  height: 100%;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.company-logo {
  position: fixed;
  top: 30px;
  left: 30px;
  max-width: 140px;
  height: auto;
  z-index: 100;
}
@media (max-width: 600px) {
  .company-logo {
    top: 10px;
    left: 10px;
    max-width: 90px;
  }
}

.login-card {
  max-width: 500px;
  padding: 24px;
  margin: 0 auto;
  width: 100%;
  text-align: center;
}

.login-field {
  max-width: 400px !important;
  width: 100% !important;
  margin: 0 auto;
  box-sizing: border-box;
  font-size: 1rem;
  padding: 3%;
}

.forgot-password-row {
  margin-bottom: 0.5rem !important;
  margin-top: -0.5rem;
  justify-content: flex-end;
  display: flex;
  padding-right: 1rem;
}
.forgot-password-link {
  margin-left: 0 !important;
}
.login-btn {
  margin-top: 0.8rem !important;
}
.keep-logged-in-checkbox :deep(.v-selection-control__input),
.keep-logged-in-checkbox :deep(.v-checkbox .v-selection-control__input),
.keep-logged-in-checkbox :deep(.v-checkbox-btn),
.keep-logged-in-checkbox :deep(.v-icon),
.keep-logged-in-checkbox :deep(.v-selection-control__ripple) {
  border-radius: 0 !important;
  background: #fff !important;
  box-shadow: none !important;
}
.keep-logged-in-checkbox :deep(.v-selection-control__input),
.keep-logged-in-checkbox :deep(.v-checkbox .v-selection-control__input) {
  min-width: 22px !important;
  min-height: 22px !important;
  width: 22px !important;
  height: 22px !important;
  border: 2px solid #1976d2 !important;
}
.keep-logged-in-checkbox :deep(.v-selection-control__ripple) {
  background: transparent !important;
}
.or-divider {
  display: flex;
  align-items: center;
  text-align: center;
  width: 100%;
  margin-top: 1rem;
  margin-bottom: 1rem;
}
.or-divider::before,
.or-divider::after {
  content: ' ';
  flex: 1;
  border-bottom: 1px solid #c7c6c6;
}
.or-divider:not(:empty)::before {
  margin-right: 0.75em;
}
.or-divider:not(:empty)::after {
  margin-left: 0.75em;
}
.or-divider span {
  color: #888;
  font-weight: 500;
  font-size: 0.95rem;
  white-space: nowrap;
}
.signin-btn {
  text-transform: none !important;
  justify-content: center;
  font-weight: 600;
  color: #000;
  border-color: #ddd !important;
  border-radius: 4px !important;
  background: #fff !important;
  margin-bottom: 15px;
  max-width: 400px;
}
.signin-btn:hover {
  background-color: #e2dcdcff !important;
}
.signin-btn .v-icon,
.signin-btn .v-img {
  margin-right: 12px !important;
}
.new-to-reconx {
  text-align: center;
  margin-top: 5px;
}
.reconx-title {
  font-size: 2.7rem;
  font-weight: 900;
  font-family: 'Roboto', sans-serif;
  letter-spacing: 1px;
}

/* Responsive: hide the poster on mobile */
@media (max-width: 960px) {
  .d-none.d-md-block {
    display: none !important;
  }
}
.welcome-image {
  margin-right: -100%;
}
.login-container {
  margin-right: -10%;

  border-radius: 20px;
  border: 1px solid black;
  box-shadow: 2px 2px lightgrey;
  transition: 0.3s;
}
.login-container::hover {
  border-radius: 20px;
  border: 2px solid black;
  box-shadow: 4px 4px grey;
  transition: 0.3s;
}
</style>
