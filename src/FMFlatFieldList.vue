<script setup lang="ts">
import { computed, inject, ref, shallowRef, markRaw, onMounted, onUnmounted } from 'vue'
import { FlatFieldList, type IFMFlatFieldList, type IFMFlatFieldListOptionsInputParams, type IFMStateInputParams } from '@flexmonster/js'
import { FMStateContext } from './FMStateContext'

interface Props {
  state?: IFMStateInputParams
  options?: IFMFlatFieldListOptionsInputParams
}

const props = defineProps<Props>()

const groupState = inject(FMStateContext, undefined)
const state = computed(() => props.state ?? groupState?.value)

const wrapperRef = ref<HTMLElement | null>(null)
const flatFieldList = shallowRef<IFMFlatFieldList | null>(null)

onMounted(() => {
  flatFieldList.value = markRaw(FlatFieldList(wrapperRef.value!, {
    state: state.value,
    options: props.options,
  }));
})

onUnmounted(() => {
  if (flatFieldList.value) {
    flatFieldList.value.dispose()
    flatFieldList.value = null
  }
})

const methodCache = new Map<string | symbol, (...args: any[]) => any>()

const handler: ProxyHandler<IFMFlatFieldList> = {
  get(_, prop) {
    const instance = flatFieldList.value
    if (!instance || !(prop in instance)) return undefined

    const value = (instance as any)[prop]
    if (typeof value !== 'function') return value

    if (!methodCache.has(prop)) {
      methodCache.set(prop, (...args: any[]) =>
        flatFieldList.value
          ? (flatFieldList.value as any)[prop]?.apply(flatFieldList.value, args)
          : undefined
      )
    }
    return methodCache.get(prop)
  },
  has(_, prop) {
    const instance = flatFieldList.value
    return !!instance && prop in instance
  },
  ownKeys(_) {
    const instance = flatFieldList.value
    return instance ? Reflect.ownKeys(instance) : []
  },
  getOwnPropertyDescriptor(_, prop) {
    const instance = flatFieldList.value
    if (!instance || !(prop in instance)) return undefined
    return (
      Reflect.getOwnPropertyDescriptor(instance, prop) ?? {
        configurable: true,
        enumerable: true,
        value: (instance as any)[prop],
      }
    )
  },
}

defineExpose(new Proxy({} as IFMFlatFieldList, handler))
</script>

<template>
  <div ref="wrapperRef" style="width:100%;height:100%;">  </div>
</template>
