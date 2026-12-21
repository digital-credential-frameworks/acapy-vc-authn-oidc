<template>
  <div class="container py-5 text-center">
    <div class="card mx-auto" style="max-width: 500px">
      <div class="card-body py-5">
        <!-- TODO: Add the ACA-Py or DCF logo here when one is available. -->
        <h2 class="card-title mb-3">ACA-Py VC-AuthN OIDC Demo</h2>
        <p class="card-text text-muted mb-4">
          Demonstrates OpenID Connect authentication with Keycloak
          using Verifiable Credentials.
        </p>
        <button class="btn btn-primary btn-lg" @click="doLogin">
          Login with Keycloak
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
definePageMeta({ oidcAuth: { enabled: false } })

const { loggedIn, login } = useOidcAuth()
const { presReqConfId } = useRuntimeConfig().public

function doLogin() {
  login('keycloak', { pres_req_conf_id: presReqConfId })
}

// Redirect to dashboard if already logged in
if (loggedIn.value) {
  navigateTo('/dashboard')
}
</script>
