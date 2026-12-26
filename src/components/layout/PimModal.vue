<template>
    <!-- the library's modal with this app's translations and a language switch in the header -->
    <DefaultModal v-bind="props" :labels="{ cancel: labels?.cancel ?? $t('cancel'), submit: labels?.submit ?? $t('confirm') }">
        <template #header-close-button="{ handleClose }">
            <div class="text-nowrap">
                <LangSelector class="d-none d-sm-inline me-3" :langs="['en', 'fr', 'nl']" />
                <slot name="header-close-button" :handleClose="handleClose">
                    <IconButton icon="close" class="btn-outline-danger" title="close" @click="handleClose" />
                </slot>
            </div>
        </template>
        <template v-for="name in passedSlots" :key="name" #[name]="slotProps">
            <slot :name="name" v-bind="slotProps ?? {}"></slot>
        </template>
    </DefaultModal>
</template>

<script setup lang="ts">
import { computed, useSlots } from "vue"
import { DefaultModal, IconButton, modalDefaults, type ModalProps, type ModalSlots } from "regira_modules/vue/ui"
import { LangSelector } from "regira_modules/vue/lang"

// submit, cancel and close are not declared here: they fall through to the library's modal as listeners
const props = withDefaults(defineProps<ModalProps>(), modalDefaults)

const slots = useSlots()
const passedSlots = computed(() => Object.keys(slots).filter((x) => x !== "header-close-button") as Array<Exclude<keyof ModalSlots, "header-close-button">>)
</script>
