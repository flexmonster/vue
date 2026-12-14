<script setup lang="ts">
import { computed, provide } from 'vue'
import type { IFMStateInputParams } from '@flexmonster/js'
import { FMStateContext } from './FMStateContext'

interface Props {
  state?: IFMStateInputParams
}

const props = defineProps<Props>()

provide(FMStateContext, computed(() => props.state))
</script>

<template>
  <slot />
</template>
