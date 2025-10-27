<template>
  <div class="flex flex-col h-screen max-h-screen">
   <div class="flex justify-center relative z-20 px-4 pt-8 pb-24 bg-indigo-300">
      <div class="w-full max-w-screen-sm">
        <h1 class="text-white text-center text-3xl pb-4">IP Tracker</h1>
        <form @submit.prevent="getItInfo" class="flex">
          <input v-model="queryIp" class="flex-1 py-3 px-2 rounded-bl-lg rounded-tl-lg bg-white focus:outline-none" placeholder="Search for any IP address" type="text">
          <button type="submit" class="p-4 bg-amber-600 cursor-pointer hover:opacity-75 transition duration-300  text-white rounded-tr-lg rounded-br-lg">
            <img src="@/assets/arrow.svg" alt="" width="20">
          </button>
        </form>
        <button class="rounded-lg bg-amber-600 p-3 w-full mt-4 text-white cursor-pointer hover:opacity-75 transition duration-300" @click="getUserIp">Get my IP address</button>
      </div>
      <IpInfo v-if="ipInfo" :ip="ipInfo" />
    </div>
      <div ref="map" class="h-full z-10"></div>
  </div>
</template>

<script lang="ts" setup>
import IpInfo from '@/components/IpInfo.vue';
import { onMounted,ref } from 'vue';
import leaflet from 'leaflet';
const queryIp = ref('')
const ipInfo = ref(null);
const map = ref(null);
const mapEl = ref(null);
onMounted(() => {
  mapEl.value = leaflet.map(map.value).setView([51.505, -0.09], 14);

  leaflet.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
}).addTo(mapEl.value);
})

const getItInfo = async () => {
  try {
    if (queryIp.value === '') return;
    const res = await fetch(`https://geo.ipify.org/api/v2/country,city?apiKey=${import.meta.env.VITE_IP_SECRET}&ipAddress=${queryIp.value}`);
    const data = await res.json();
    ipInfo.value = {
      address: data.ip,
      state: data.location.region,
      timezone: data.location.timezone,
      isp: data.isp,
      lat: data.location.lat,
      lng: data.location.lng,
    }

    leaflet.marker([data.location.lat, data.location.lng]).addTo(mapEl.value);
    mapEl.value.setView([data.location.lat, data.location.lng], 13);

    queryIp.value = ''
  } catch (error) {
    console.log(error)
  }
}

const getUserIp = () => {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition((position) => {
      console.log(position)
      leaflet.circle([position.coords.latitude, position.coords.longitude], {radius: position.coords.accuracy}).bindTooltip("You are somewhere inside this circle").addTo(mapEl.value);
      mapEl.value.setView([position.coords.latitude, position.coords.longitude], 13);
    })
  }
}
</script>

<style>
</style>