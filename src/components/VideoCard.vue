<template>
  <a
    v-if="isLinkAd"
    class="cf-video-card cf-link-ad-card"
    :href="adUrl"
    target="_blank"
    rel="noopener noreferrer sponsored"
    :aria-label="`推广：${item.title}，在新标签页打开友情链接`"
  >
    <div ref="thumb" class="cf-video-thumb cf-link-ad-thumb">
      <img v-if="item.adImage" class="cf-link-ad-cover" :src="item.adImage" :alt="item.title" loading="lazy" decoding="async" />
      <div class="cf-link-ad-art">
        <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
        <strong>{{ item.title || '精选推荐' }}</strong>
        <small>{{ item.adDescription || '发现更多精彩内容' }}</small>
      </div>
      <span class="cf-video-badge">{{ item.adBadge || '推广' }}</span>
      <span class="cf-video-play"><i class="fa-solid fa-arrow-up-right-from-square"></i></span>
      <span class="cf-video-bottom"><span><i class="fa-solid fa-link"></i> {{ item.adCategory || '友情链接' }}</span><span>{{ item.adCornerLabel || '推荐' }}</span></span>
    </div>
    <h3>{{ item.title }}</h3>
    <div class="cf-video-meta"><span>{{ item.typeName || '站点推荐' }}</span><span class="cf-link-ad-label">{{ item.adMetaLabel || '推广' }}</span></div>
  </a>

  <router-link v-else :to="`/play/${item.id}`" class="cf-video-card">
    <div ref="thumb" class="cf-video-thumb" :class="{ 'is-loading': !loaded && !loadError, 'is-loaded': loaded }">
      <div v-if="!loaded && !loadError" class="cf-video-image-loading" role="status" aria-live="polite">
        <span class="cf-video-image-spinner" aria-hidden="true"></span>
        <span>图片加载中...</span>
      </div>
      <img
        v-if="shouldLoad && !loadError"
        :src="cover"
        :alt="item.title"
        loading="lazy"
        decoding="async"
        fetchpriority="low"
        @load="onLoaded"
        @error="onFailed"
      />
      <div v-if="loadError" class="cf-video-image-fallback" role="img" aria-label="图片加载失败">
        <i class="fa-regular fa-image" aria-hidden="true"></i>
        <span>图片加载失败</span>
      </div>
      <span class="cf-video-badge">HD</span>
      <span v-if="item.duration" class="cf-video-duration">{{ item.duration }}</span>
      <span class="cf-video-play"><i class="fa-solid fa-play"></i></span>
      <span class="cf-video-bottom"><span><i class="fa-regular fa-eye"></i> {{ formatViews(item.views) }}</span><span>{{ item.year }}</span></span>
    </div>
    <h3>{{ item.title }}</h3>
    <div class="cf-video-meta"><span>{{ item.typeName || '视频' }}</span><span v-if="item.score" class="score"><i class="fa-solid fa-star"></i> {{ item.score }}</span></div>
  </router-link>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({ item: { type: Object, required: true } })
const thumb = ref(null)
const shouldLoad = ref(false)
const loaded = ref(false)
const useFallback = ref(false)
const loadError = ref(false)
let observer = null

const isLinkAd = computed(() => props.item?.kind === 'link-ad' || props.item?.isLinkAd === true)
const adUrl = computed(() => {
  try {
    const url = new URL(String(props.item?.targetUrl || ''))
    return ['http:', 'https:'].includes(url.protocol) ? url.href : '#'
  } catch {
    return '#'
  }
})
const cover = computed(() => useFallback.value ? '/fallback.svg' : (props.item?.poster || '/fallback.svg'))

function startLoading() {
  shouldLoad.value = true
  if (observer && thumb.value) observer.unobserve(thumb.value)
}

function onLoaded() {
  loaded.value = true
  loadError.value = false
}

function onFailed() {
  if (!useFallback.value && cover.value !== '/fallback.svg') {
    useFallback.value = true
    loaded.value = false
    return
  }
  loadError.value = true
  loaded.value = false
}

watch(() => props.item?.poster, () => {
  loaded.value = false
  useFallback.value = false
  loadError.value = false
})

onMounted(() => {
  if (isLinkAd.value || !('IntersectionObserver' in window)) {
    startLoading()
    return
  }

  observer = new IntersectionObserver((entries) => {
    if (entries.some(entry => entry.isIntersecting)) startLoading()
  }, { rootMargin: '240px 0px', threshold: 0.01 })

  if (thumb.value) observer.observe(thumb.value)
  else startLoading()
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})

function formatViews(value) {
  const n = Number(value) || 0
  return n >= 1000000 ? `${(n / 1000000).toFixed(1)}M` : n >= 1000 ? `${(n / 1000).toFixed(1)}K` : String(n)
}
</script>

<style scoped>
.cf-link-ad-card { text-decoration: none; color: inherit; cursor: pointer; }
.cf-link-ad-thumb { position: relative; overflow: hidden; background: radial-gradient(circle at 75% 25%, #6d28d9 0, transparent 38%), linear-gradient(135deg, #101827, #2a1249 60%, #101827); }
.cf-link-ad-thumb::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 45%, rgba(0,0,0,.58)); pointer-events: none; }
.cf-link-ad-cover { position: absolute; z-index: 0; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.cf-link-ad-art { position: absolute; inset: 0; z-index: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 7px; color: #fff; text-align: center; text-shadow: 0 1px 4px #000; }
.cf-link-ad-art>i { display: grid; place-items: center; width: 42px; height: 42px; border: 1px solid #ffffff66; border-radius: 50%; background: #ffffff18; font-size: 17px; }
.cf-link-ad-art strong { font-size: 15px; letter-spacing: 1px; }
.cf-link-ad-art small { color: #fff; font-size: 10px; }
.cf-link-ad-thumb .cf-video-badge,
.cf-link-ad-thumb .cf-video-play,
.cf-link-ad-thumb .cf-video-bottom { z-index: 2; }
.cf-link-ad-label { color: var(--cf-pink, #ff3cac); font-weight: 700; }
</style>
