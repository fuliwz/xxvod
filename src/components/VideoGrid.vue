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
import VideoCard from './VideoCard.vue'
import videoAdConfig from '../config/video-ad.json'

const props = defineProps({ items: { type: Array, default: () => [] }, loading: Boolean, skeletonCount: { type: Number, default: 10 } })
const skeletonCount = Math.max(1, Math.min(24, props.skeletonCount))

// Keep the redirect on the exact hostname currently serving this page.
// PHP then reads that host and chooses its configured base-domain links.
const currentOrigin = typeof window !== 'undefined' ? window.location.origin : ''
const linkAd = videoAdConfig.enabled === true && currentOrigin ? {
  id: '__xxvod_link_ad__',
  kind: 'link-ad',
  isLinkAd: true,
  targetUrl: new URL('/redirect.php', currentOrigin).toString(),
  title: String(videoAdConfig.title || '精选推荐'),
  adDescription: String(videoAdConfig.description || ''),
  adBadge: String(videoAdConfig.badge || '推广'),
  adCategory: String(videoAdConfig.category || '友情链接'),
  adCornerLabel: String(videoAdConfig.cornerLabel || '推荐'),
  adMetaLabel: String(videoAdConfig.metaLabel || '推广'),
  adImage: String(videoAdConfig.image || ''),
  poster: '',
  typeName: String(videoAdConfig.category || '友情链接')
} : null
</script>
