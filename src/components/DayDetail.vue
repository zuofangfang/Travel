
<template>
  <div class="day-detail card">
    <h2 class="card-title">
      📅 Day{{ day.day }} [ <span class="expand-toggle" @click="toggleExpand">{{ expanded ? '收起' : '展开' }}</span> ]
    </h2>
    <div class="day-content" v-show="expanded">
      <div class="timeline">
        <div class="timeline-item" v-for="(item, index) in day.items" :key="index">
          <span class="time-label">{{ item.time }}</span>
          <div class="timeline-content">
            <h4>{{ item.title }}</h4>
            <p class="timeline-detail">{{ item.description }}</p>
            <p class="timeline-detail" v-if="item.realTime">
              <span class="detail-icon">⏱️</span> {{ item.realTime }}
              <span v-if="item.realTimeNote">（{{ item.realTimeNote }}）</span>
            </p>
            <p class="timeline-detail" v-if="item.cost">
              <span class="detail-icon">💰</span> {{ item.cost }}
            </p>
            <p class="timeline-detail" v-if="item.location">
              <span class="detail-icon">📍</span> {{ item.location }}
            </p>
            <p class="timeline-detail" v-if="item.why">
              <span class="detail-icon">💡</span> {{ item.why }}
            </p>
            <p class="timeline-detail" v-if="item.honestAdvice">
              <span class="detail-icon">⚠️</span> {{ item.honestAdvice }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DayDetail',
  props: {
    day: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      expanded: false
    }
  },
  methods: {
    toggleExpand() {
      this.expanded = !this.expanded
    }
  }
}
</script>

<style scoped>
.day-detail {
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
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.expand-toggle {
  color: var(--accent);
  font-size: 14px;
  font-weight: 400;
  cursor: pointer;
}

.day-content {
  margin-top: 12px;
}

.timeline {
  position: relative;
  padding-left: 70px;
}

.timeline-item {
  position: relative;
  margin-bottom: 24px;
}

.timeline-item::before {
  content: '';
  position: absolute;
  left: -70px;
  top: 6px;
  width: 70px;
  height: 1px;
  background-color: var(--divider);
}

.time-label {
  position: absolute;
  left: -70px;
  top: 0;
  width: 70px;
  text-align: right;
  font-size: 14px;
  color: var(--text-secondary);
  font-weight: 400;
}

.timeline-content h4 {
  font-size: 15px;
  font-weight: 500;
  margin-bottom: 8px;
}

.timeline-detail {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 4px;
  display: flex;
  align-items: center;
}

.detail-icon {
  margin-right: 8px;
  font-size: 16px;
}
</style>
