<template>
  <div class="slidev-layout cover">
    <div class="w-full h-full">
      <div class="h-full flex flex-col gap-4 justify-center items-center bg-white bg-opacity-90 border border-white rounded-3xl">
        <slot />

        <div class="grid gap-2 text-gray-600 text-base font-bold text-center">
          <span>{{ $slidev.themeConfigs.eventName }}</span>
          <span>{{ $slidev.themeConfigs.date }}</span>
        </div>

        <span class="w-8 h-1 bg-primary rounded-full" />

        <span class="text-gray-600 text-base font-bold">{{ $slidev.themeConfigs.author }}<span class="text-gray-600 text-sm">（@{{ $slidev.themeConfigs.sns }}）</span></span>
      </div>
    </div>
  </div>
</template>
