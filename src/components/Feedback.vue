
<template>
  <div class="feedback card">
    <h2 class="card-title">❓ 这个方案靠谱吗？</h2>
    <div class="vote-buttons">
      <button class="vote-button" :class="{ selected: selectedVote === 'great' }" @click="handleVote('great')">
        👍 很靠谱
      </button>
      <button class="vote-button" :class="{ selected: selectedVote === 'ok' }" @click="handleVote('ok')">
        ⚠️ 还行
      </button>
      <button class="vote-button" :class="{ selected: selectedVote === 'bad' }" @click="handleVote('bad')">
        👎 不靠谱
      </button>
    </div>
    <div class="vote-result" v-if="selectedVote">
      <p>感谢您的反馈！</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Feedback',
  data() {
    return {
      selectedVote: null
    }
  },
  methods: {
    handleVote(vote) {
      this.selectedVote = vote
      // 这里可以添加本地存储或发送到后端的逻辑
      localStorage.setItem('vote', vote)
    }
  },
  created() {
    // 从本地存储获取之前的投票
    const savedVote = localStorage.getItem('vote')
    if (savedVote) {
      this.selectedVote = savedVote
    }
  }
}
</script>

<style scoped>
.feedback {
  background-color: var(--card-bg);
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 16px;
  margin-bottom: 16px;
  transition: all 0.2s ease;
  text-align: center;
}

.card-title {
  font-size: 20px;
  line-height: 1.4;
  font-weight: 600;
  margin-bottom: 12px;
}

.vote-buttons {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 12px;
}

.vote-button {
  background-color: var(--card-bg);
  border: 1px solid var(--divider);
  border-radius: 8px;
  padding: 8px 16px;
  font-size: 14px;
  font-family: inherit;
  color: var(--text-primary);
  cursor: pointer;
  transition: all 0.2s ease;
}

.vote-button:hover {
  background-color: var(--background);
  border-color: var(--primary);
}

.vote-button.selected {
  background-color: var(--primary);
  color: #FFFFFF;
  border-color: var(--primary);
}

.vote-result {
  margin-top: 12px;
  color: var(--text-secondary);
}
</style>
