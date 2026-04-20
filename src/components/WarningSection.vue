
<template>
  <div class="warning-section card">
    <span class="warning-icon">⚠️</span>
    <div class="warning-content">
      <h3>听我一句劝：</h3>
      <p v-for="(tip, index) in tips" :key="index">· {{ tip }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WarningSection',
  props: {
    tips: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.warning-section {
  display: flex;
  align-items: flex-start;
  background-color: var(--warning-bg);
  border-left: 4px solid var(--warning);
  border-radius: 4px;
  padding: 12px;
  margin-bottom: 16px;
}

.warning-icon {
  font-size: 20px;
  margin-right: 12px;
  margin-top: 2px;
}

.warning-content h3 {
  font-size: 15px;
  font-weight: 500;
  margin-bottom: 8px;
}

.warning-content p {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 4px;
}
</style>
