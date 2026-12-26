<template>
    <!-- the library's form with this app's translations; its props and events fall through -->
    <LoginForm
        :labels="{
            username: $t('auth.username'),
            password: $t('auth.password'),
            signIn: $t('auth.signIn'),
            signingIn: $t('auth.signingIn'),
            forgotPassword: $t('auth.forgotPassword'),
            failed: $t('auth.signInErrorMsg'),
            lockedOut: $t('auth.tryAgainInMin', { minutes: 5 }),
            notConfirmed: $t('auth.notConfirmed'),
        }"
    />
</template>

<script setup lang="ts">
import { LoginForm } from "regira_modules/vue/auth"
</script>
