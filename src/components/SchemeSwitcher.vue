
<template>
  <div class="scheme-switcher">
    <div class="switcher-header" @click="toggleOptions">
      <span class="switcher-icon">🔧</span>
      <span class="switcher-text">这个方案不太适合你？</span>
      <span class="switcher-toggle">{{ optionsVisible ? '收起' : '展开' }}</span>
    </div>
    <div class="switcher-options" v-show="optionsVisible">
      <div class="option-item">
        <input type="checkbox" id="with-family" v-model="selectedOptions.family">
        <label for="with-family">👨‍👩‍👧 带老人/孩子，想轻松一点</label>
      </div>
      <div class="option-item">
        <input type="checkbox" id="budget-limited" v-model="selectedOptions.budget">
        <label for="budget-limited">💰 预算有限，想省点钱</label>
      </div>
      <div class="option-item">
        <input type="checkbox" id="photography" v-model="selectedOptions.photography">
        <label for="photography">📸 摄影爱好者，想拍好看的照片</label>
      </div>
      <div class="option-item">
        <input type="checkbox" id="self-driving" v-model="selectedOptions.driving">
        <label for="self-driving">🚗 自驾</label>
      </div>
      <button class="generate-button" @click="generateScheme">生成适合我的方案</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SchemeSwitcher',
  data() {
    return {
      optionsVisible: false,
      selectedOptions: {
        family: false,
        budget: false,
        photography: false,
        driving: false
      }
    }
  },
  methods: {
    toggleOptions() {
      this.optionsVisible = !this.optionsVisible
    },
    generateScheme() {
      // 根据选择生成方案
      if (this.selectedOptions.family) {
        this.$emit('scheme-changed', 'family')
      } else if (this.selectedOptions.budget) {
        this.$emit('scheme-changed', 'budget')
      } else {
        this.$emit('scheme-changed', 'classic')
      }
      this.optionsVisible = false
    }
  }
}
</script>

<style scoped>
.scheme-switcher {
  text-align: center;
  margin-top: 16px;
}

.switcher-header {
  cursor: pointer;
  padding: 8px 0;
  transition: all 0.2s ease;
}

.switcher-icon {
  font-size: 16px;
  margin-right: 4px;
}

.switcher-text {
  font-size: 14px;
  color: var(--text-secondary);
  text-decoration: underline;
  cursor: pointer;
}

.switcher-toggle {
  font-size: 14px;
  color: var(--accent);
  margin-left: 8px;
  cursor: pointer;
}

.switcher-options {
  margin-top: 16px;
  background-color: var(--card-bg);
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: left;
}

.option-item {
  margin-bottom: 12px;
}

.option-item input[type="checkbox"] {
  margin-right: 8px;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.option-item label {
  font-size: 14px;
  cursor: pointer;
  color: var(--text-primary);
}

.generate-button {
  display: block;
  width: 100%;
  background-color: var(--primary);
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 12px;
  font-size: 14px;
  font-family: inherit;
  cursor: pointer;
  margin-top: 16px;
  transition: background-color 0.2s ease;
}

.generate-button:hover {
  background-color: #1B5E20;
}
</style>
