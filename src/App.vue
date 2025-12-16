<template>
  <div class="container">
    <header>
      <h1>AI 聊天助手</h1>
    </header>

    <main>
      <div id="chat-history" class="chat-history">
        <!-- 聊天历史将在这里显示 -->
        <div class="message ai-message">
          <div class="message-content">
            您好！我是AI助手，请问有什么可以帮助您的吗？
          </div>
          <div class="message-time">{{ formattedTime(new Date()) }}</div>
        </div>

        <div v-for="(msg, index) in messages" :key="index" class="message" :class="msg.sender === 'user' ? 'user-message' : 'ai-message'">
          <div class="message-content">{{ msg.content }}</div>
          <div class="message-time">{{ msg.time }}</div>
        </div>
      </div>

      <div v-if="isLoading" class="loading">
        <div class="spinner"></div>
        <span>AI正在思考中...</span>
      </div>

      <div class="input-area">
        <textarea
          v-model="userInput"
          @keydown.enter.exact.prevent="handleEnterKey"
          placeholder="请输入您的问题..."
          rows="3"
          :disabled="isLoading"
        ></textarea>
        <button @click="sendMessage" :disabled="isLoading">发送</button>
      </div>
    </main>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      messages: [],
      userInput: '',
      isLoading: false
    }
  },
  mounted() {
    // Focus on input when component mounts
    this.$nextTick(() => {
      const input = this.$el.querySelector('textarea');
      if (input) input.focus();
    });
  },
  methods: {
    async sendMessage() {
      const message = this.userInput.trim();
      if (!message) return;

      // Add user message to chat
      this.messages.push({
        content: message,
        sender: 'user',
        time: this.formattedTime(new Date())
      });

      this.userInput = '';
      this.isLoading = true;

      try {
        // Call AI backend
        const response = await axios.get('/api/chat', {
          params: { question: message }
        });

        // Add AI response to chat
        this.messages.push({
          content: response.data,
          sender: 'ai',
          time: this.formattedTime(new Date())
        });
      } catch (error) {
        console.error('Error:', error);
        this.messages.push({
          content: `抱歉，发生了一个错误: ${error.message || '网络请求失败'}`,
          sender: 'ai',
          time: this.formattedTime(new Date())
        });
      } finally {
        this.isLoading = false;
        // Scroll to bottom after response
        this.$nextTick(() => {
          const chatHistory = document.getElementById('chat-history');
          if (chatHistory) {
            chatHistory.scrollTop = chatHistory.scrollHeight;
          }
        });
      }
    },
    handleEnterKey(event) {
      if (!event.shiftKey) {
        event.preventDefault();
        this.sendMessage();
      }
    },
    formattedTime(date) {
      return `${date.getHours().toString().padStart(2, '0')}:${date.getMinutes().toString().padStart(2, '0')}`;
    }
  }
}
</script>

<style>
/* 全局样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  background-color: #f5f5f5;
  color: #333;
  line-height: 1.6;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: white;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

/* 头部样式 */
header {
  background-color: #4a6fa5;
  color: white;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

header h1 {
  font-size: 1.5rem;
  font-weight: 500;
}

/* 主要内容区域 */
main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* 聊天历史区域 */
.chat-history {
  flex: 1;
  padding: 1rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.message {
  max-width: 80%;
  padding: 0.75rem 1rem;
  border-radius: 18px;
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.user-message {
  align-self: flex-end;
  background-color: #4a6fa5;
  color: white;
  border-bottom-right-radius: 5px;
}

.ai-message {
  align-self: flex-start;
  background-color: #f0f0f0;
  color: #333;
  border-bottom-left-radius: 5px;
}

.message-content {
  word-wrap: break-word;
  white-space: pre-wrap;
}

.message-time {
  font-size: 0.75rem;
  text-align: right;
  margin-top: 0.25rem;
  opacity: 0.7;
}

.user-message .message-time {
  color: rgba(255, 255, 255, 0.8);
}

.ai-message .message-time {
  color: #666;
}

/* 加载指示器 */
.loading {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  gap: 0.5rem;
  color: #666;
}

.loading.hidden {
  display: none;
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid #f3f3f3;
  border-top: 2px solid #4a6fa5;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* 输入区域 */
.input-area {
  padding: 1.2rem;
  border-top: 1px solid #e0e0e0;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  background-color: white;
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.05);
}

#user-input {
  width: 100%;
  padding: 1rem 1.2rem;
  border: 2px solid #e8e8e8;
  border-radius: 24px;
  resize: none;
  font-family: inherit;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s ease;
  box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.05);
  line-height: 1.5;
}

#user-input:focus {
  border-color: #4a6fa5;
  box-shadow: 0 0 0 3px rgba(74, 111, 165, 0.2);
  border-width: 2px;
}

#send-button {
  align-self: flex-end;
  padding: 0.8rem 1.8rem;
  background: linear-gradient(135deg, #4a6fa5 0%, #3a5a80 100%);
  color: white;
  border: none;
  border-radius: 24px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(74, 111, 165, 0.2);
  min-width: 80px;
}

#send-button:hover:not(:disabled) {
  background: linear-gradient(135deg, #3a5a80 0%, #2a4a70 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(74, 111, 165, 0.3);
}

#send-button:active:not(:disabled) {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(74, 111, 165, 0.2);
}

#send-button:disabled {
  background: linear-gradient(135deg, #cccccc 0%, #aaaaaa 100%);
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .container {
    height: 100vh;
    max-width: 100%;
  }

  .message {
    max-width: 90%;
  }

  header h1 {
    font-size: 1.25rem;
  }

  .input-area {
    padding: 1rem;
  }

  #user-input {
    padding: 0.8rem 1rem;
  }

  #send-button {
    padding: 0.7rem 1.5rem;
    font-size: 0.95rem;
  }
}
</style>