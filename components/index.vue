<template>
  <div class="task-reminder-app">
    <header class="app-header">
      <div class="header-left">
        <h1 class="app-title">📅 任务提醒助手</h1>
        <p class="app-subtitle">高效管理您的每一天</p>
      </div>
      <button class="add-task-btn" @click="showAddTaskModal = true">
        <span class="btn-icon">+</span>
        <span class="btn-text">添加任务</span>
      </button>
    </header>

    <main class="app-main">
      <!-- 任务统计卡片 -->
      <div class="stats-container">
        <div class="stat-card pending">
          <div class="stat-icon">📝</div>
          <div class="stat-content">
            <div class="stat-number">{{ pendingTasks.length }}</div>
            <div class="stat-label">待办任务</div>
          </div>
        </div>
        <div class="stat-card in-progress">
          <div class="stat-icon">🚀</div>
          <div class="stat-content">
            <div class="stat-number">{{ inProgressTasks.length }}</div>
            <div class="stat-label">进行中</div>
          </div>
        </div>
        <div class="stat-card completed">
          <div class="stat-icon">✅</div>
          <div class="stat-content">
            <div class="stat-number">{{ completedTasks.length }}</div>
            <div class="stat-label">已完成</div>
          </div>
        </div>
      </div>

      <!-- 任务筛选 -->
      <div class="filter-container">
        <div class="filter-tabs">
          <button class="filter-tab" :class="{ active: activeFilter === 'all' }" @click="activeFilter = 'all'">
            全部
          </button>
          <button class="filter-tab" :class="{ active: activeFilter === 'pending' }" @click="activeFilter = 'pending'">
            待办
          </button>
          <button class="filter-tab" :class="{ active: activeFilter === 'in-progress' }" @click="activeFilter = 'in-progress'">
            进行中
          </button>
          <button class="filter-tab" :class="{ active: activeFilter === 'completed' }" @click="activeFilter = 'completed'">
            已完成
          </button>
        </div>
        <div class="filter-controls">
          <input type="text" class="search-input" placeholder="搜索任务..." v-model="searchQuery">
          <select class="filter-select" v-model="activeLabel">
            <option value="all">所有标签</option>
            <option value="work">工作</option>
            <option value="life">生活</option>
            <option value="study">学习</option>
            <option value="other">其他</option>
          </select>
        </div>
      </div>

      <!-- 任务列表 -->
      <section class="task-section">
        <div class="task-list">
          <div v-for="task in filteredTasks" :key="task.id" class="task-card" @click="viewTaskDetails(task)">
            <div class="task-header">
              <div class="task-status">
                <span class="status-dot" :class="task.status"></span>
                <span class="status-text">{{ getStatusText(task.status) }}</span>
              </div>
              <span class="task-priority" :class="task.priority">{{ getPriorityText(task.priority) }}</span>
            </div>
            <div class="task-body">
              <h3 class="task-title">{{ task.title }}</h3>
              <p class="task-description">{{ task.description }}</p>
              <div class="task-info">
                <div class="info-item">
                  <span class="info-icon">📅</span>
                  <span class="info-text">{{ formatDate(task.dueDate) }}</span>
                </div>
                <div class="info-item">
                  <span class="info-icon">🏷️</span>
                  <span class="info-text">{{ getLabelText(task.label) }}</span>
                </div>
                <div v-if="task.reminder" class="info-item">
                  <span class="info-icon">🔔</span>
                  <span class="info-text">提醒</span>
                </div>
              </div>
              <div v-if="task.status === 'in-progress'" class="task-progress">
                <div class="progress-track">
                  <div class="progress-bar" :style="{ width: task.progress + '%' }"></div>
                </div>
                <span class="progress-text">{{ task.progress }}%</span>
              </div>
            </div>
            <div class="task-footer">
              <button class="task-action-btn primary" @click.stop="completeTask(task)" v-if="task.status !== 'completed'">
                ✅ 完成
              </button>
              <button class="task-action-btn secondary" @click.stop="editTask(task)">
                ✏️ 编辑
              </button>
              <button class="task-action-btn danger" @click.stop="deleteTask(task)">
                🗑️ 删除
              </button>
            </div>
          </div>
        </div>

        <!-- 无任务状态 -->
        <div v-if="filteredTasks.length === 0" class="no-tasks">
          <div class="no-tasks-icon">📭</div>
          <div class="no-tasks-text">暂无任务</div>
          <div class="no-tasks-subtext">点击右上角按钮添加您的第一个任务</div>
        </div>
      </section>
    </main>

    <footer class="app-footer">
      <nav class="app-nav">
        <button class="nav-btn" @click="activeTab = 'home'" :class="{ active: activeTab === 'home' }">
          <span class="nav-icon">🏠</span>
          <span class="nav-text">首页</span>
        </button>
        <button class="nav-btn" @click="activeTab = 'categories'" :class="{ active: activeTab === 'categories' }">
          <span class="nav-icon">🏷️</span>
          <span class="nav-text">分类</span>
        </button>
        <button class="nav-btn" @click="activeTab = 'reminders'" :class="{ active: activeTab === 'reminders' }">
          <span class="nav-icon">⏰</span>
          <span class="nav-text">提醒</span>
        </button>
        <button class="nav-btn" @click="activeTab = 'profile'" :class="{ active: activeTab === 'profile' }">
          <span class="nav-icon">👤</span>
          <span class="nav-text">我的</span>
        </button>
      </nav>
    </footer>

    <!-- 添加任务模态框 -->
    <div v-if="showAddTaskModal" class="modal-overlay" @click="showAddTaskModal = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>添加新任务</h3>
          <button class="modal-close" @click="showAddTaskModal = false">×</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="addTask">
            <div class="form-group">
              <label for="taskTitle">任务标题</label>
              <input type="text" id="taskTitle" v-model="newTask.title" required>
            </div>
            <div class="form-group">
              <label for="taskDescription">任务描述</label>
              <textarea id="taskDescription" v-model="newTask.description" rows="3"></textarea>
            </div>
            <div class="form-group">
              <label for="taskDueDate">截止时间</label>
              <input type="datetime-local" id="taskDueDate" v-model="newTask.dueDate" required>
            </div>
            <div class="form-group">
              <label for="taskLabel">标签</label>
              <select id="taskLabel" v-model="newTask.label">
                <option value="work">工作</option>
                <option value="life">生活</option>
                <option value="study">学习</option>
                <option value="other">其他</option>
              </select>
            </div>
            <div class="form-group">
              <label for="taskPriority">优先级</label>
              <select id="taskPriority" v-model="newTask.priority">
                <option value="low">低</option>
                <option value="medium">中</option>
                <option value="high">高</option>
              </select>
            </div>
            <div class="form-group">
              <label for="taskProgress">进度</label>
              <input type="range" id="taskProgress" v-model="newTask.progress" min="0" max="100">
              <span>{{ newTask.progress }}%</span>
            </div>
            <div class="form-group">
              <label for="taskReminder">提醒</label>
              <input type="checkbox" id="taskReminder" v-model="newTask.reminder">
            </div>
            <div class="form-actions">
              <button type="submit" class="btn-primary">保存</button>
              <button type="button" class="btn-secondary" @click="showAddTaskModal = false">取消</button>
            </div>
          </form>
        </div>
      </div>
    </div>

    <!-- 任务详情模态框 -->
    <div v-if="showTaskDetailsModal" class="modal-overlay" @click="showTaskDetailsModal = false">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>任务详情</h3>
          <button class="modal-close" @click="showTaskDetailsModal = false">×</button>
        </div>
        <div class="modal-body">
          <div v-if="selectedTask" class="task-details">
            <h4>{{ selectedTask.title }}</h4>
            <p>{{ selectedTask.description }}</p>
            <div class="task-info-list">
              <div class="task-info-item">
                <span class="info-label">截止时间:</span>
                <span class="info-value">{{ formatDate(selectedTask.dueDate) }}</span>
              </div>
              <div class="task-info-item">
                <span class="info-label">标签:</span>
                <span class="info-value">{{ getLabelText(selectedTask.label) }}</span>
              </div>
              <div class="task-info-item">
                <span class="info-label">优先级:</span>
                <span class="info-value">{{ getPriorityText(selectedTask.priority) }}</span>
              </div>
              <div class="task-info-item">
                <span class="info-label">进度:</span>
                <span class="info-value">{{ selectedTask.progress }}%</span>
              </div>
              <div class="task-info-item">
                <span class="info-label">提醒:</span>
                <span class="info-value">{{ selectedTask.reminder ? '开启' : '关闭' }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskReminderApp',
  data() {
    return {
      activeTab: 'home',
      activeFilter: 'all',
      activeLabel: 'all',
      searchQuery: '',
      showAddTaskModal: false,
      showTaskDetailsModal: false,
      selectedTask: null,
      newTask: {
        title: '',
        description: '',
        dueDate: '',
        label: 'work',
        priority: 'medium',
        progress: 0,
        reminder: false
      },
      tasks: [
        {
          id: 1,
          title: '完成项目报告',
          description: '完成季度项目报告，包括数据分析、图表制作和结论总结。',
          dueDate: new Date(Date.now() + 86400000).toISOString().slice(0, 16),
          label: 'work',
          priority: 'high',
          progress: 0,
          reminder: true,
          status: 'pending'
        },
        {
          id: 2,
          title: '购买生活用品',
          description: '购买牙膏、洗发水、卫生纸等生活用品。',
          dueDate: new Date(Date.now() + 172800000).toISOString().slice(0, 16),
          label: 'life',
          priority: 'low',
          progress: 0,
          reminder: false,
          status: 'pending'
        },
        {
          id: 3,
          title: '学习新技能',
          description: '学习JavaScript高级语法和ES6+特性。',
          dueDate: new Date(Date.now() + 604800000).toISOString().slice(0, 16),
          label: 'study',
          priority: 'medium',
          progress: 30,
          reminder: true,
          status: 'in-progress'
        },
        {
          id: 4,
          title: '整理工作空间',
          description: '整理桌面和文件，提高工作效率。',
          dueDate: new Date(Date.now() + 3600000).toISOString().slice(0, 16),
          label: 'work',
          priority: 'medium',
          progress: 60,
          reminder: true,
          status: 'in-progress'
        },
        {
          id: 5,
          title: '阅读书籍',
          description: '阅读《JavaScript高级程序设计》第4版。',
          dueDate: new Date(Date.now() - 86400000).toISOString().slice(0, 16),
          label: 'study',
          priority: 'low',
          progress: 100,
          reminder: false,
          status: 'completed'
        }
      ]
    }
  },
  computed: {
    pendingTasks() {
      return this.tasks.filter(task => task.status === 'pending');
    },
    inProgressTasks() {
      return this.tasks.filter(task => task.status === 'in-progress');
    },
    completedTasks() {
      return this.tasks.filter(task => task.status === 'completed');
    },
    filteredTasks() {
      return this.tasks.filter(task => {
        // 状态筛选
        if (this.activeFilter !== 'all' && task.status !== this.activeFilter) {
          return false;
        }
        
        // 标签筛选
        if (this.activeLabel !== 'all' && task.label !== this.activeLabel) {
          return false;
        }
        
        // 搜索筛选
        if (this.searchQuery && !task.title.toLowerCase().includes(this.searchQuery.toLowerCase()) && !task.description.toLowerCase().includes(this.searchQuery.toLowerCase())) {
          return false;
        }
        
        return true;
      });
    }
  },
  methods: {
    formatDate(dateString) {
      const date = new Date(dateString);
      const now = new Date();
      const diffTime = Math.abs(now - date);
      const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24));

      if (diffDays === 0) {
        return '今天 ' + date.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' });
      } else if (diffDays === 1) {
        return '明天 ' + date.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' });
      } else {
        return date.toLocaleDateString('zh-CN', { month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' });
      }
    },
    getLabelText(label) {
      const labels = {
        work: '工作',
        life: '生活',
        study: '学习',
        other: '其他'
      };
      return labels[label] || label;
    },
    getPriorityText(priority) {
      const priorities = {
        low: '低',
        medium: '中',
        high: '高'
      };
      return priorities[priority] || priority;
    },
    getStatusText(status) {
      const statuses = {
        pending: '待办',
        'in-progress': '进行中',
        completed: '已完成'
      };
      return statuses[status] || status;
    },
    addTask() {
      this.newTask.id = Date.now();
      this.newTask.status = this.newTask.progress === 0 ? 'pending' : this.newTask.progress === 100 ? 'completed' : 'in-progress';
      this.tasks.push({ ...this.newTask });
      this.showAddTaskModal = false;
      this.newTask = {
        title: '',
        description: '',
        dueDate: '',
        label: 'work',
        priority: 'medium',
        progress: 0,
        reminder: false
      };
    },
    viewTaskDetails(task) {
      this.selectedTask = task;
      this.showTaskDetailsModal = true;
    },
    editTask(task) {
      // 编辑任务功能
      console.log('编辑任务:', task);
    },
    completeTask(task) {
      task.status = 'completed';
      task.progress = 100;
    },
    deleteTask(task) {
      const index = this.tasks.findIndex(t => t.id === task.id);
      if (index !== -1) {
        this.tasks.splice(index, 1);
      }
    },
    reopenTask(task) {
      task.status = 'pending';
      task.progress = 0;
    }
  }
}
</script>

<style scoped>
.task-reminder-app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  padding-bottom: 80px;
}

/* 头部样式 */
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-left {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.app-title {
  font-size: 1.75rem;
  font-weight: 700;
  color: #667eea;
  margin: 0;
}

.app-subtitle {
  font-size: 0.875rem;
  color: #64748b;
  margin: 0;
}

.add-task-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.add-task-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.5);
}

.btn-icon {
  font-size: 1.5rem;
  font-weight: 700;
}

.btn-text {
  font-size: 0.875rem;
}

/* 主要内容区域 */
.app-main {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

/* 统计卡片 */
.stats-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.stat-card.pending {
  border-left: 4px solid #667eea;
}

.stat-card.in-progress {
  border-left: 4px solid #f59e0b;
}

.stat-card.completed {
  border-left: 4px solid #10b981;
}

.stat-icon {
  font-size: 2.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 2rem;
  font-weight: 700;
  color: #1e293b;
  line-height: 1;
}

.stat-label {
  font-size: 0.875rem;
  color: #64748b;
  margin-top: 0.25rem;
}

/* 筛选区域 */
.filter-container {
  margin-bottom: 2rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.filter-tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.filter-tab {
  padding: 0.5rem 1rem;
  background: #f1f5f9;
  border: none;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #64748b;
  cursor: pointer;
  transition: all 0.3s ease;
}

.filter-tab:hover {
  background: #e2e8f0;
  color: #475569;
}

.filter-tab.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.filter-controls {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
  padding: 0.75rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.875rem;
  transition: border-color 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #667eea;
}

.filter-select {
  padding: 0.75rem 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.875rem;
  background: white;
  cursor: pointer;
  transition: border-color 0.3s ease;
}

.filter-select:focus {
  outline: none;
  border-color: #667eea;
}

/* 任务列表 */
.task-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
}

.task-card {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
}

.task-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.task-status {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #667eea;
}

.status-dot.pending {
  background: #667eea;
}

.status-dot.in-progress {
  background: #f59e0b;
}

.status-dot.completed {
  background: #10b981;
}

.status-text {
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 500;
}

.task-priority {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
}

.task-priority.low {
  background: #d1fae5;
  color: #065f46;
}

.task-priority.medium {
  background: #fef3c7;
  color: #92400e;
}

.task-priority.high {
  background: #fecaca;
  color: #991b1b;
}

.task-body {
  margin-bottom: 1rem;
}

.task-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: #1e293b;
  margin-bottom: 0.5rem;
  line-height: 1.3;
}

.task-description {
  font-size: 0.875rem;
  color: #64748b;
  line-height: 1.5;
  margin-bottom: 1rem;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.task-info {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.75rem;
  color: #64748b;
}

.info-icon {
  font-size: 1rem;
}

.task-progress {
  margin-bottom: 1rem;
}

.progress-track {
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  transition: width 0.3s ease;
}

.progress-text {
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 500;
  text-align: right;
}

.task-footer {
  display: flex;
  gap: 0.5rem;
  justify-content: flex-end;
}

.task-action-btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 8px;
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.task-action-btn.primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.task-action-btn.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.task-action-btn.secondary {
  background: #f1f5f9;
  color: #64748b;
}

.task-action-btn.secondary:hover {
  background: #e2e8f0;
  color: #475569;
}

.task-action-btn.danger {
  background: #fee2e2;
  color: #dc2626;
}

.task-action-btn.danger:hover {
  background: #fecaca;
  color: #991b1b;
}

/* 无任务状态 */
.no-tasks {
  text-align: center;
  padding: 4rem 2rem;
}

.no-tasks-icon {
  font-size: 4rem;
  color: #cbd5e1;
  margin-bottom: 1rem;
}

.no-tasks-text {
  font-size: 1.5rem;
  font-weight: 600;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.no-tasks-subtext {
  font-size: 0.875rem;
  color: #94a3b8;
}

/* 导航栏 */
.app-footer {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-top: 1px solid #e2e8f0;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 100;
}

.app-nav {
  display: flex;
  justify-content: space-around;
  padding: 0.75rem 0;
}

.nav-btn {
  background: none;
  border: none;
  color: #64748b;
  font-size: 0.875rem;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
  padding: 0.5rem 1rem;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.nav-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.nav-btn:hover {
  background: #f1f5f9;
  color: #475569;
}

.nav-icon {
  font-size: 1.25rem;
}

.nav-text {
  font-size: 0.75rem;
}

/* 模态框 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 20px;
  width: 90%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: modalSlideIn 0.3s ease;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-header h3 {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1e293b;
  margin: 0;
}

.modal-close {
  background: none;
  border: none;
  color: #64748b;
  font-size: 1.5rem;
  cursor: pointer;
  transition: color 0.3s ease;
  padding: 0.25rem;
  line-height: 1;
}

.modal-close:hover {
  color: #1e293b;
}

.modal-body {
  padding: 1.5rem;
}

/* 表单样式 */
.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-size: 0.875rem;
  font-weight: 600;
  color: #1e293b;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.875rem;
  font-family: inherit;
  transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-group textarea {
  resize: vertical;
  min-height: 100px;
}

.form-group input[type="range"] {
  padding: 0;
}

.form-group input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.3);
}

.form-group input[type="range"]::-webkit-slider-runnable-track {
  height: 4px;
  background: #e2e8f0;
  border-radius: 2px;
}

.form-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e2e8f0;
}

.btn-primary {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  padding: 0.75rem 1.5rem;
  background: #f1f5f9;
  color: #64748b;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-secondary:hover {
  background: #e2e8f0;
  border-color: #cbd5e1;
}

/* 任务详情 */
.task-details h4 {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1e293b;
  margin-bottom: 1rem;
}

.task-details p {
  font-size: 0.875rem;
  color: #64748b;
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.task-info-list {
  display: grid;
  gap: 1rem;
}

.task-info-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.info-label {
  width: 80px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.info-value {
  flex: 1;
  font-size: 0.875rem;
  color: #1e293b;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .app-header {
    padding: 1rem;
  }

  .app-title {
    font-size: 1.25rem;
  }

  .app-subtitle {
    font-size: 0.75rem;
  }

  .add-task-btn {
    padding: 0.5rem 1rem;
  }

  .btn-text {
    display: none;
  }

  .app-main {
    padding: 1rem;
  }

  .stats-container {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .stat-card {
    padding: 1rem;
  }

  .task-list {
    grid-template-columns: 1fr;
  }

  .task-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .filter-container {
    padding: 1rem;
  }

  .filter-tabs {
    flex-wrap: wrap;
  }

  .filter-controls {
    flex-direction: column;
  }

  .search-input {
    min-width: auto;
  }

  .app-nav {
    padding: 0.5rem 0;
  }

  .nav-btn {
    padding: 0.25rem 0.5rem;
  }

  .nav-icon {
    font-size: 1rem;
  }

  .nav-text {
    font-size: 0.625rem;
  }

  .modal-content {
    width: 95%;
    margin: 1rem;
  }

  .modal-header {
    padding: 1rem;
  }

  .modal-body {
    padding: 1rem;
  }
}

@media (max-width: 480px) {
  .task-list {
    grid-template-columns: 1fr;
  }

  .filter-container {
    padding: 0.75rem;
  }

  .filter-tabs {
    gap: 0.25rem;
  }

  .filter-tab {
    padding: 0.25rem 0.75rem;
    font-size: 0.75rem;
  }
}

/* 滚动条样式 */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(135deg, #5568d3 0%, #6a4190 100%);
}
</style>

<style>
/* 全局样式重置 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

/* 移动端优化 */
@media (max-width: 768px) {
  html {
    font-size: 14px;
  }

  body {
    padding-bottom: 80px;
  }
}
</style>