<template>
  <header class="app-header d-flex align-items-center px-4 py-2">
    <!-- TODO: Add the ACA-Py or DCF logo here when one is available. -->
    <h1 class="fw-bold mb-0">VC-AuthN OIDC Demo</h1>
    <div class="ms-auto">
      <button
        v-if="!loggedIn"
        class="btn btn-primary btn-sm"
        @click="doLogin"
      >
        Login
      </button>
      <button
        v-else
        class="btn btn-outline-secondary btn-sm"
        @click="logout('keycloak')"
      >
        Logout
      </button>
    </div>
  </header>
</template>

<script setup>
const { loggedIn, login, logout } = useOidcAuth()
const { presReqConfId } = useRuntimeConfig().public

function doLogin() {
  login('keycloak', { pres_req_conf_id: presReqConfId })
}
</script>
