import timezone from 'dayjs/plugin/timezone';
<template>
  <div class="absolute -bottom-72 lg:-bottom-28 flex flex-col lg:flex-row bg-white gap-y-4 gap-x-12 px-8 pt-8 pb-12 rounded-md">
    <div class="flex flex-col">
        <h3 class="text-xs mb-2 uppercase">IP Address</h3>
        <span class="text-2xl">{{ ip.address }}</span>
    </div>
    <div class="flex flex-col">
        <h3 class="text-xs mb-2 uppercase">Location</h3>
        <span class="text-2xl">{{ ip.state }}</span>
    </div>
    <div class="flex flex-col">
        <h3 class="text-xs mb-2 uppercase">Timezone</h3>
        <span class="text-2xl">UTC {{ ip.timezone }}</span>
    </div>
    <div class="flex flex-col">
        <h3 class="text-xs mb-2 uppercase">Isp</h3>
        <span class="text-2xl">{{ ip.isp }}</span>
    </div>
  </div>
</template>

<script lang="ts" setup>
defineProps<{
    ip: {
        address: String,
        state: String,
        isp: String,
        timezone: String,
        lat: Number,
        lng: Number
    }
}>()
</script>

<style>

</style>