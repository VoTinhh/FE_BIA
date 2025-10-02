<template>
  <h1 class="text-center mb-4" style="color: #4a6fa5; font-size: 2.2rem;">Trò chuyện và Tương tác Cộng đồng</h1>
  <div class="container">
    <div class="chat-box mb-5 p-3 rounded" style="background-color: #dbe9f4; color: #2c3e50;">
    <h3 class="mb-3" style="font-size: 1.4rem;">Phòng Chat Cộng Đồng</h3>
    <div class="chat-messages border p-3 bg-white rounded mb-3" style="font-size: 1rem; color: #2c3e50;">
      <div v-for="(message, index) in messages" :key="index" class="message mb-2">
        <strong>{{ message.user }}:</strong> {{ message.text }}
      </div>
    </div>
    <div class="input-group">
      <input v-model="newMessage" class="form-control" placeholder="Nhập tin nhắn..." style="font-size: 1rem;" />
      <button class="btn btn-primary" v-on:click="sendMessage" style="font-size: 1rem;">Gửi</button>
    </div>
  </div>

  <div class="support-box p-3 rounded border" style="background-color: #fff8cc; color: #333;">
    <h3 class="mb-3" style="font-size: 1.4rem;">Hỗ trợ Trực tuyến</h3>
    <form v-on:submit.prevent="submitSupport">
      <div class="mb-3">
        <input v-model="supportEmail" type="email" class="form-control" placeholder="Nhập email của bạn" required
          style="font-size: 1rem;">
      </div>
      <div class="mb-3">
        <textarea v-model="supportMessage" class="form-control" placeholder="Mô tả vấn đề của bạn" required
          style="font-size: 1rem;"></textarea>
      </div>
      <button type="submit" class="btn btn-warning " style="font-size: 1rem;">Gửi yêu cầu hỗ trợ</button>
    </form>
  </div>
  </div>

</template>

<script>
export default {
  data() {
    return {
      messages: [
        { user: 'Người chơi 1', text: 'Chào mọi người! 👋' },
        { user: 'Người chơi 2', text: 'Yo! Có muốn chơi chung không? 😅' },
        { user: 'Người chơi 3', text: 'tớ đây ⚔️' },

      ],
      newMessage: '',

      supportEmail: '',
      supportMessage: '',
    };
  },
  methods: {
    sendMessage() {
      if (this.newMessage.trim() !== '') {
        this.messages.push({ user: 'Bạn', text: this.newMessage });
        this.newMessage = '';
      }
    },

    submitSupport() {
      alert(`Yêu cầu hỗ trợ đã được gửi từ email: ${this.supportEmail}`);
      this.supportEmail = '';
      this.supportMessage = '';
    }
  }
};
</script>

<style scoped></style>