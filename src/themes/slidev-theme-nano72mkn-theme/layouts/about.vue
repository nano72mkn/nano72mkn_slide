<script setup>
import { Building2 } from 'lucide-vue-next';
</script>

<template>
  <div class="slidev-layout about">
    <div class="grid grid-cols-3 gap-4 h-full">
      <div class="col-span-1 flex items-center">
        <img :src="$slidev.themeConfigs.avatar" alt="avatar" class="size-48 rounded-full object-cover mx-auto" />
      </div>

      <div class="col-span-2 flex flex-col gap-6 justify-center">
        <div>
          <div class="flex gap-2 items-end">
            <span class="text-4xl font-bold">{{ $slidev.themeConfigs.author }}</span>
            <a class="text-xl font-bold" :href="`https://x.com/${ $slidev.themeConfigs.sns.x }`" target="_blank">（@{{ $slidev.themeConfigs.sns.x }}）</a>
          </div>
          <span class="text-sm text-gray-600">{{ $slidev.themeConfigs.position }}</span>
        </div>

        <div class="flex gap-2 items-center">
          <Building2 size="16" class="text-gray-600" />
          <span class="text-gray-600">{{ $slidev.themeConfigs.company }}</span>
        </div>

        <slot />
      </div>
    </div>
  </div>
</template>
