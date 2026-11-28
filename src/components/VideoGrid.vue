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
import { getLinkRedirectUrl } from '../api/http'

const props = defineProps({ items: { type: Array, default: () => [] }, loading: Boolean, skeletonCount: { type: Number, default: 10 } })
const skeletonCount = Math.max(1, Math.min(24, props.skeletonCount))

// The browser points at the VPS PHP redirector. The PHP server reads the
// current site's friend_links from config.php and makes a fresh random 302
// choice on every click; the browser never receives the link pool.
const hostOverride = String(import.meta.env.VITE_LINKS_SITE_HOST || '').trim().toLowerCase()
const siteHost = hostOverride || (typeof window !== 'undefined' ? window.location.hostname : '')
const redirectUrl = getLinkRedirectUrl(siteHost)
const linkAd = redirectUrl ? {
  id: '__xxvod_link_ad__',
  kind: 'link-ad',
  isLinkAd: true,
  targetUrl: redirectUrl,
  title: '精选推荐',
  poster: '',
  typeName: '友情链接'
} : null
</script>
