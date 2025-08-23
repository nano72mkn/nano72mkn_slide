<template>
  <footer class="absolute bottom-0 left-0 right-0 p-4">
    <div class="flex justify-between text-xs text-gray-500 pr-4">
      <span v-if="$slidev.themeConfigs?.eventName" class="ml-4">{{ $slidev.themeConfigs.eventName }}</span>
      <span v-if="$slidev.themeConfigs?.sns?.x">＠{{ $slidev.themeConfigs.sns.x }}</span>
    </div>
  </footer>
</template>
