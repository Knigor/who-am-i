<template>
    <div
        ref="portrait"
        class="pointer-events-none fixed z-10 aspect-2/3 w-24 max-w-[60dvh] select-none sm:w-32 lg:w-48"
        :class="position ? '' : 'right-1 bottom-0 mr-[env(safe-area-inset-right)] mb-[env(safe-area-inset-bottom)] sm:right-2 lg:right-4'"
        :style="position && { left: position.x + 'px', top: position.y + 'px' }"
    >
        <img
            class="block size-full object-contain"
            width="448"
            height="672"
            alt=""
            draggable="false"
            :class="{ 'opacity-0': loaded }"
            :src="poster"
        >

        <model-viewer
            v-if="ready && motion !== 'reduce'"
            ref="viewer"
            class="absolute inset-0 size-full"
            autoplay
            inert
            aria-hidden="true"
            interaction-prompt="none"
            animation-name="Blink"
            camera-orbit="0deg 90deg 90%"
            :src="model"
            @load="loaded = true"
            @error="loaded = false"
        />

        <button
            type="button"
            class="peer pointer-events-auto absolute inset-y-0 inset-x-[8%] cursor-grab touch-none rounded-lg focus-visible:outline-2 focus-visible:outline-ring active:cursor-grabbing"
            :aria-label="t('portrait')"
            :aria-describedby="helpId"
            @pointerdown="startDrag"
            @pointermove="moveDrag"
            @lostpointercapture="drag = null"
            @pointerenter="dismissed = false"
            @focus="dismissed = false"
            @keydown.left.prevent="nudge(-16, 0)"
            @keydown.right.prevent="nudge(16, 0)"
            @keydown.up.prevent="nudge(0, -16)"
            @keydown.down.prevent="nudge(0, 16)"
            @keydown.home.prevent="position = null"
            @keydown.esc="dismissed = true"
        />

        <span :id="helpId" class="sr-only">{{ t('moveHelp') }}</span>

        <span
            v-if="!dismissed"
            class="absolute left-1/2 -translate-x-1/2 rounded-2xl border border-portfolio-line bg-background px-3 py-1 font-interface text-sm font-medium whitespace-nowrap text-portfolio-heading opacity-0 shadow-sm peer-hover:opacity-100 peer-focus-visible:opacity-100 motion-safe:transition-opacity after:absolute after:left-1/2 after:size-2 after:-translate-x-1/2 after:rotate-45 after:border-portfolio-line after:bg-background"
            aria-hidden="true"
            :class="bounds.top.value < 44 ? 'top-full -mt-2 after:-top-1 after:border-t after:border-l' : 'bottom-full mb-1 after:-bottom-1 after:border-r after:border-b'"
        >{{ t('greeting') }}</span>
    </div>
</template>

<script setup lang="ts">
import type { ModelViewerElement } from '@google/model-viewer'

import { computed, ref, shallowRef, watch } from 'vue'

import { useElementBounding, useEventListener, usePreferredReducedMotion, useRafFn } from '@vueuse/core'
import { useI18n } from 'vue-i18n'
import { useId, useTemplateRef } from 'vue'

import model from '@/assets/kurisu/portrait.glb?url'
import poster from '@/assets/kurisu/portrait.webp'

const { t } = useI18n()
const motion = usePreferredReducedMotion()
const ready = ref(false)
const loaded = ref(false)
const portrait = useTemplateRef('portrait')
const viewer = useTemplateRef<ModelViewerElement>('viewer')
const bounds = useElementBounding(portrait, { windowScroll: false })
type Point = { x: number; y: number }

const cursor = shallowRef<Point | null>(null)
const position = shallowRef<Point | null>(null)
const helpId = useId()
const dismissed = ref(false)
let drag: { id: number; offset: Point } | null = null

function moveTo(x: number, y: number) {
    const viewport = document.documentElement
    position.value = {
        x: Math.max(0, Math.min(x, viewport.clientWidth - bounds.width.value)),
        y: Math.max(0, Math.min(y, viewport.clientHeight - bounds.height.value)),
    }
}

function startDrag(event: PointerEvent) {
    if (!event.isPrimary || event.button !== 0 || !(event.currentTarget instanceof HTMLElement)) return

    event.currentTarget.setPointerCapture(event.pointerId)
    drag = {
        id: event.pointerId,
        offset: { x: event.clientX - bounds.left.value, y: event.clientY - bounds.top.value },
    }
}

function moveDrag(event: PointerEvent) {
    if (drag?.id === event.pointerId) {
        moveTo(event.clientX - drag.offset.x, event.clientY - drag.offset.y)
    }
}

function nudge(x: number, y: number) {
    moveTo(bounds.left.value + x, bounds.top.value + y)
}

useEventListener(window, 'resize', () => {
    if (position.value) moveTo(position.value.x, position.value.y)
})

const direction = computed(() => {
    if (!cursor.value || !bounds.width.value) return { x: 0, y: 0 }

    const dx = cursor.value.x - (bounds.left.value + bounds.width.value / 2)
    const dy = bounds.top.value + bounds.height.value * 0.22 - cursor.value.y
    const distance = Math.hypot(dx, dy, bounds.width.value / 2)
    return { x: dx / distance, y: dy / distance }
})

let lookX = 0
let lookY = 0
const { pause, resume } = useRafFn(({ delta }) => {
    const target = direction.value
    const settled = Math.hypot(target.x - lookX, target.y - lookY) < 0.002
    const step = settled ? 1 : 1 - Math.exp(-delta / 75)
    lookX += (target.x - lookX) * step
    lookY += (target.y - lookY) * step

    viewer.value?.appendAnimation('Look X', { time: 1 + lookX, timeScale: 0 })
    viewer.value?.appendAnimation('Look Y', { time: 1 + lookY, timeScale: 0 })
    if (settled) pause()
}, { immediate: false })

useEventListener(window, 'pointermove', event => {
    if (event.pointerType === 'touch' || motion.value === 'reduce') return
    cursor.value = { x: event.clientX, y: event.clientY }
}, { passive: true })

function resetLook() {
    cursor.value = null
}

useEventListener(document.documentElement, 'pointerleave', resetLook)
useEventListener(window, 'blur', resetLook)
watch([direction, loaded], () => loaded.value ? resume() : pause())

watch(motion, async preference => {
    loaded.value = false
    if (preference === 'reduce' || ready.value || !window.WebGL2RenderingContext) return

    try {
        await import('@google/model-viewer')
        ready.value = true
    } catch {
        ready.value = false
    }
}, { immediate: true })
</script>

<i18n locale="ru-RU">
{
    "portrait": "Курису Макисэ",
    "greeting": "Привет!",
    "moveHelp": "Перемещайте Курису стрелками. Клавиша Home вернёт её в правый нижний угол."
}
</i18n>

<i18n locale="en-GB">
{
    "portrait": "Kurisu Makise",
    "greeting": "Hi!",
    "moveHelp": "Use the arrow keys to move Kurisu. Press Home to return her to the bottom right."
}
</i18n>
