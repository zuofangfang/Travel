
<template>
  <div class="home">
    <div class="container">
      <!-- 大标题 -->
      <h1 class="page-title">🏔️ 黄山3天2晚旅游攻略</h1>

      <!-- 方案总览 -->
      <OverviewCard :scheme="currentScheme" />

      <!-- 每日详情 -->
      <DayDetail
        v-for="day in currentScheme.days"
        :key="day.day"
        :day="day"
      />

      <!-- 听我一句劝 -->
      <WarningSection :tips="currentScheme.tips" />

      <!-- 反馈投票 -->
      <Feedback />

      <!-- 方案调整入口 -->
      <SchemeSwitcher @scheme-changed="changeScheme" />
    </div>
  </div>
</template>

<script>
import OverviewCard from '@/components/OverviewCard.vue'
import DayDetail from '@/components/DayDetail.vue'
import WarningSection from '@/components/WarningSection.vue'
import Feedback from '@/components/Feedback.vue'
import SchemeSwitcher from '@/components/SchemeSwitcher.vue'
import huangshanData from '@/data/huangshan.js'

export default {
  name: 'Home',
  components: {
    OverviewCard,
    DayDetail,
    WarningSection,
    Feedback,
    SchemeSwitcher
  },
  data() {
    return {
      currentScheme: huangshanData.classic
    }
  },
  methods: {
    changeScheme(schemeId) {
      const schemes = {
        classic: huangshanData.classic,
        family: huangshanData.family,
        budget: huangshanData.budget
      }
      this.currentScheme = schemes[schemeId] || huangshanData.classic
    }
  }
}
</script>

<style scoped>
/* 全局变量 */
:root {
  --primary: #2E7D32;
  --background: #FAFAFA;
  --card-bg: #FFFFFF;
  --text-primary: #212121;
  --text-secondary: #757575;
  --accent: #FF6F00;
  --accent-bg: #FFF3E0;
  --warning: #D32F2F;
  --warning-bg: #FFEBEE;
  --divider: #E0E0E0;
}

/* 基础样式 */
.home {
  background-color: var(--background);
  min-height: 100vh;
  padding: 24px 16px;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  color: var(--text-primary);
}

.container {
  max-width: 800px;
  margin: 0 auto;
}

/* 页面大标题 */
.page-title {
  font-size: 24px;
  line-height: 1.3;
  font-weight: 600;
  text-align: center;
  margin-bottom: 16px;
}

/* 响应式设计 */
@media (min-width: 769px) {
  .home {
    padding: 24px;
  }

  .container {
    max-width: 800px;
    margin: 0 auto;
  }
}
</style>
