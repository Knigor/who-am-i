<template>
    <footer class="shrink-0 px-6 font-profile md:px-12">
        <div class="mx-auto w-full max-w-248 border-t border-portfolio-line pt-7 pb-6 md:pt-10">
            <div class="grid gap-6 md:grid-cols-[1fr_1.5fr] md:gap-10">
                <div>
                    <h2 class="text-[25px] font-medium tracking-[-0.04em] text-portfolio-heading">
                        {{ t('contacts') }}
                    </h2>
                </div>

                <div class="grid grid-cols-2 gap-6 md:gap-8">
                    <a
                        v-for="contact in contacts"
                        :key="contact.href"
                        rel="noopener noreferrer"
                        class="border-b border-portfolio-line pt-1 pb-4 font-interface outline-none hover:text-brand focus-visible:ring-2 focus-visible:ring-brand"
                        :href="contact.href"
                        :target="contact.href.startsWith('https:') ? '_blank' : undefined"
                    >
                        <span class="flex items-center justify-between gap-3 text-base">
                            {{ contact.name }}

                            <ArrowUpRight class="size-4 shrink-0" aria-hidden="true" />
                        </span>
                    </a>
                </div>
            </div>

            <div class="mt-8 flex items-center justify-between gap-4 font-mono text-[9px] leading-4 text-portfolio-muted md:mt-13 md:text-[10px]">
                <p>© {{ year }} knigor</p>

                <a
                    href="https://github.com/Knigor/who-am-i"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex min-h-11 items-center gap-2 rounded-sm outline-none hover:text-brand focus-visible:ring-2 focus-visible:ring-brand"
                >
                    {{ t('source') }}

                    <ArrowUpRight class="size-3" aria-hidden="true" />
                </a>
            </div>
        </div>
    </footer>
</template>

<script setup lang="ts">
import { computed } from 'vue'

import { ArrowUpRight } from '@lucide/vue'

import { useI18n } from 'vue-i18n'

const { t } = useI18n()
const year = new Date().getFullYear()
const contacts = computed(() => [
    {
        name: 'LinkedIn',
        href: 'https://www.linkedin.com/in/knigor/'
    },
    {
        name: 'GitHub',
        href: 'https://github.com/Knigor'
    },
    {
        name: 'Telegram',
        href: 'https://t.me/Kn1gor'
    },
    {
        name: t('email'),
        href: 'mailto:knigor1337@gmail.com'
    },
])
</script>

<i18n locale="ru-RU">
{
    "contacts": "Контакты",
    "email": "Почта",
    "source": "Исходный код"
}
</i18n>

<i18n locale="en-GB">
{
    "contacts": "Contact",
    "email": "Email",
    "source": "Source code"
}
</i18n>
