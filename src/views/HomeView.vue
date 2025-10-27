<template>
  <div class="flex flex-col h-screen max-h-screen">
   <div class="flex justify-center relative z-20 px-4 pt-8 pb-16 bg-indigo-300">
      <div class="w-full max-w-screen-sm">
        <h1 class="text-white text-center text-3xl pb-4">IP Tracker</h1>
        <form @submit.prevent="getIpInfo" class="flex">
          <input v-model="queryIp" class="flex-1 py-3 px-2 rounded-bl-lg rounded-tl-lg bg-white focus:outline-none" placeholder="Search for any IP address" type="text">
          <button type="submit" class="p-4 bg-amber-600 cursor-pointer hover:opacity-75 transition duration-300  text-white rounded-tr-lg rounded-br-lg">
            <img src="@/assets/arrow.svg" alt="" width="20">
          </button>
        </form>
        <button v-if="!marker && !circle" class="rounded-lg bg-amber-600 p-3 w-full mt-4 text-white cursor-pointer hover:opacity-75 transition duration-300" @click="trackUser">Track my IP address</button>
        <button v-else-if="marker && circle" class="rounded-lg bg-amber-600 p-3 w-full mt-4 text-white cursor-pointer hover:opacity-75 transition duration-300" @click="stopTrackUser">Stop tracking my IP address</button>

        <div class="mt-4 text-xl flex justify-center gap-2 flex-col items-center text-gray-100 font-semibold"><p>Now your mouse is pointing</p>
        <div>{{ mouseCoords.lat }} {{ mouseCoords.lng }}</div></div>
      </div>
      <IpInfo v-if="ipInfo" :ip="ipInfo" />
    </div>
      <div ref="map" class="h-full z-10"></div>
  </div>
</template>

<script lang="ts" setup>
import IpInfo from '@/components/IpInfo.vue';
import { onMounted,ref } from 'vue';
const queryIp = ref('')
const ipInfo = ref(null);
const map = ref(null);
const mapEl = ref(null);
const marker = ref()
const circle = ref()
const tracker = ref();
const routing = ref()
const mouseCoords = ref({lat: 0, lng: 0});
onMounted(() => {
  mapEl.value = L.map(map.value).setView([51.505, -0.09], 13);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: 'OpenStreeMap'
}).addTo(mapEl.value);
  L.control.scale().addTo(mapEl.value);
  mapEl.value.on('mousemove', function(e) {
    mouseCoords.value = {lat: e.latlng.lat, lng: e.latlng.lng};
  });
})

const getIpInfo = async () => {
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

    L.marker([data.location.lat, data.location.lng]).addTo(mapEl.value);
    mapEl.value.setView([data.location.lat, data.location.lng], 13);

    queryIp.value = ''
  } catch (error) {
    console.log(error)
  }
}

const getUserIp = (view) => {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition((position) => {
      if (marker.value) {
        mapEl.value.removeLayer(marker.value);
      }
      if (circle.value) {
        mapEl.value.removeLayer(circle.value);
      }
      if (routing.value) {
        mapEl.value.removeLayer(routing.value)
        mapEl.value.removeControl(routing.value)
      }
      marker.value = L.marker([position.coords.latitude, position.coords.longitude]).addTo(mapEl.value);
      circle.value = L.circle([position.coords.latitude, position.coords.longitude], {radius: position.coords.accuracy}).bindTooltip("<h3>You are somewhere inside this circle</h3>").addTo(mapEl.value);
      if (view) {
        mapEl.value.setView([position.coords.latitude, position.coords.longitude]);
      }
      routing.value = L.Routing.control({
        waypoints: [
          L.latLng(position.coords.latitude, position.coords.longitude),
          L.latLng(59.755, 31.32)
        ]}).addTo(mapEl.value);
    })
  }
}

const trackUser = () => {
  getUserIp(true)
  tracker.value = setInterval(() => {
    getUserIp(false)
  }, 5000)
}
const stopTrackUser = () => {
  if (marker.value) {
    mapEl.value.removeLayer(marker.value);
    marker.value = null;
  }
  if (circle.value) {
    mapEl.value.removeLayer(circle.value);
    circle.value = null;
  }
  if (routing.value) {
    mapEl.value.removeLayer(routing.value)
    mapEl.value.removeControl(routing.value)
    routing.value = null
  }
  clearInterval(tracker.value);

}
</script>

<style>
</style>