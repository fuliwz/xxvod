<template>
  <div class="cf-video-grid" :aria-busy="loading ? 'true' : 'false'">
    <template v-if="loading">
      <article v-for="index in skeletonCount" :key="`skeleton-${index}`" class="cf-video-card cf-skeleton-card" aria-hidden="true">
        <div class="cf-video-thumb cf-skeleton-block"></div>
        <div class="cf-skeleton-line title"></div>
        <div class="cf-skeleton-line meta"></div>
      </article>
    </template>
    <template v-else>
      <VideoCard v-if="linkAd" :key="linkAd.id" :item="linkAd" />
      <VideoCard v-for="item in items" :key="item.id" :item="item" />
      <div v-if="!items.length && !linkAd" class="cf-empty"><i class="fa-regular fa-folder-open"></i><span>暂无内容</span></div>
    </template>
  </div>
</template>
<script setup>
import { onMounted, ref } from 'vue'
import VideoCard from './VideoCard.vue'
import { getFriendlyLinks } from '../api/site'

const props = defineProps({ items: { type: Array, default: () => [] }, loading: Boolean, skeletonCount: { type: Number, default: 10 } })
const skeletonCount = Math.max(1, Math.min(24, props.skeletonCount))
const linkAd = ref(null)

function safeHttpUrl(value) {
  try {
    const url = new URL(String(value || ''))
    return ['http:', 'https:'].includes(url.protocol) ? url.href : ''
  } catch {
    return ''
  }
}

onMounted(async () => {
  try {
    const result = await getFriendlyLinks()
    const links = (Array.isArray(result) ? result : [])
      .map(link => ({ name: String(link?.name || '推荐站点').slice(0, 60), url: safeHttpUrl(link?.url) }))
      .filter(link => link.url)
    if (!links.length) return
    const selected = links[Math.floor(Math.random() * links.length)]
    linkAd.value = {
      id: '__xxvod_link_ad__',
      kind: 'link-ad',
      isLinkAd: true,
      targetUrl: selected.url,
      title: selected.name || '精选推荐',
      poster: '/fallback.svg',
      typeName: '友情链接'
    }
  } catch {
    linkAd.value = null
  }
})
</script>
