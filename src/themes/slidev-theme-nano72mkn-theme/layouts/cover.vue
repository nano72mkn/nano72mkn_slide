<template>
  <div class="slidev-layout cover">
    <div class="relative size-full">
      <div class="h-full flex flex-col gap-6 justify-center items-center bg-white bg-opacity-90 border border-white rounded-3xl">
        <slot />

        <span class="w-8 h-1 bg-primary rounded-full" />

        <div class="flex">
          <img :src="$slidev.themeConfigs.avatar" alt="avatar" class="size-16 rounded-full object-cover mx-auto" />
          <div class="flex flex-col gap-1">
            <span class="text-gray-600 text-base font-bold">
              {{ $slidev.themeConfigs.author }}
              <a class="text-gray-600 text-sm" :href="`https://x.com/${ $slidev.themeConfigs.sns.x }`" target="_blank">（@{{ $slidev.themeConfigs.sns.x }}）</a>
            </span>
            <span class="text-gray-600 text-xs">{{ $slidev.themeConfigs.company }}</span>
          </div>
        </div>

        <!-- イベント情報 -->
        <div v-if="$slidev.themeConfigs.eventName" class="absolute bottom-6 right-6 flex gap-1 text-gray-500 text-xs">
          <span>{{ $slidev.themeConfigs.date }}</span>
          <span>{{ $slidev.themeConfigs.eventName }}</span>
        </div>
      </div>
    </div>
  </div>
</template>
