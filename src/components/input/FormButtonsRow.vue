<template>
    <!-- an archived item only offers Restore; everything else is the library's row with this app's translations -->
    <div v-if="isArchived">
        <IconButton icon="restore" class="btn-warning" :disabled="busy" @click="emit('restore')">
            <span class="d-none d-md-inline ms-1">{{ $t("restore") }}</span>
        </IconButton>
    </div>
    <LibFormButtonsRow
        v-else
        :item="item"
        :readonly="readonly"
        :feedback="feedback"
        :show-delete="showDelete"
        :labels="{ save: $t('save'), cancel: $t('reset'), delete: $t('delete') }"
        :modal-title="$t('removeItem?')"
        @cancel="emit('cancel')"
        @remove="emit('remove')"
    >
        <template #delete>
            <slot name="delete">{{ $t("deleteItem", { title: item?.$title }) }}</slot>
        </template>
    </LibFormButtonsRow>
</template>

<script setup lang="ts">
import { computed } from "vue"
import { FormButtonsRow as LibFormButtonsRow, FeedbackStatus, IconButton, type FeedbackOut } from "regira_modules/vue/ui"
import type { IEntity } from "regira_modules/vue/entities"

const emit = defineEmits<{ cancel: []; remove: []; restore: [] }>()
const props = withDefaults(
    defineProps<{
        item?: IEntity
        readonly?: boolean
        feedback: FeedbackOut
        showDelete?: boolean
    }>(),
    { showDelete: true }
)

// truthy check: soft-delete flags may arrive as 0/1 instead of booleans
const isArchived = computed(() => !!(props.item as { isArchived?: number | boolean } | undefined)?.isArchived)
const busy = computed(() => props.feedback.status !== FeedbackStatus.none && props.feedback.status !== FeedbackStatus.failed)
</script>
