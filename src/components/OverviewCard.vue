
<template>
  <div class="overview-card card">
    <h2 class="card-title">📋 方案总览</h2>
    <p class="plan-suitability">适合人群：{{ scheme.suitableFor }}</p>
    <div class="plan-summary">
      <div class="day-summary" v-for="(day, index) in scheme.overview.days" :key="index">
        {{ day }}
      </div>
    </div>
    <div class="why-section">
      <span class="why-icon">💡</span>
      <div class="why-content">
        <h3>为什么这样安排？</h3>
        <p>{{ scheme.overview.why }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'OverviewCard',
  props: {
    scheme: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.overview-card {
  background-color: var(--card-bg);
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 16px;
  margin-bottom: 16px;
  transition: all 0.2s ease;
}

.card-title {
  font-size: 20px;
  line-height: 1.4;
  font-weight: 600;
  margin-bottom: 12px;
}

.plan-suitability {
  font-size: 14px;
  color: var(--text-secondary);
  margin-bottom: 12px;
}

.plan-summary {
  margin-bottom: 16px;
}

.day-summary {
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 8px;
}

.why-section {
  display: flex;
  align-items: flex-start;
  background-color: var(--accent-bg);
  border-left: 4px solid var(--accent);
  border-radius: 4px;
  padding: 12px;
}

.why-icon {
  font-size: 20px;
  margin-right: 12px;
  margin-top: 2px;
}

.why-content h3 {
  font-size: 15px;
  font-weight: 500;
  margin-bottom: 8px;
}

.why-content p {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-secondary);
}
</style>
