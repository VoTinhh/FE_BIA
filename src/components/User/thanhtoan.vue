<template>
  <div class="container mt-5">
    <!-- Thông tin khách hàng -->
    <div class="card">
      <div class="card-header" style="background-color: #FF5722; color: white; padding: 1rem;">
        <h2 class="text-center" style="font-size: 2rem; font-weight: normal; margin: 0;">Thanh toán đơn hàng</h2>
      </div>
      <div class="card-body" style="background-color: #f9f9f9;">
        <form @submit.prevent="handleSubmit">
          <div class="row mb-4">
            <div class="col-md-6">
              <label for="customerName" class="form-label" style="color: #333; font-size: 1.1rem;">Tên khách
                hàng</label>
              <input v-model="order.customerName" type="text" id="customerName" class="form-control" required
                style="border: 1px solid #FF5722; border-radius: 0.25rem;">
            </div>
            <div class="col-md-6">
              <label for="customerPhone" class="form-label" style="color: #333; font-size: 1.1rem;">Số điện
                thoại</label>
              <input v-model="order.customerPhone" type="text" id="customerPhone" class="form-control" required
                style="border: 1px solid #FF5722; border-radius: 0.25rem;">
            </div>
          </div>

          <!-- Thông tin sản phẩm và tổng giá -->
          <div class="mb-4">
            <h4 style="color: #FF5722; font-size: 1.5rem;">Sản phẩm đã chọn</h4>
            <ul class="list-group">
              <li v-for="item in order.items" :key="item.id" class="list-group-item"
                style="background-color: #FFEBEE; color: #333; font-size: 1rem;">
                {{ item.name }} - {{ item.quantity }} x {{ item.price }} VND
              </li>
            </ul>
            <p class="mt-3" style="color: #333; font-size: 1rem;"><strong>Tổng tiền: </strong>{{ totalPrice }} VND</p>
          </div>

          <!-- Phương thức thanh toán -->
          <div class="mb-4">
            <label for="paymentMethod" class="form-label" style="color: #333; font-size: 1.1rem;">Phương thức thanh
              toán</label>
            <select v-model="order.paymentMethod" id="paymentMethod" class="form-select" required
              style="border: 1px solid #FF5722;">
              <option value="cod">Thanh toán khi nhận hàng (COD)</option>
              <option value="bank">Chuyển khoản ngân hàng</option>
            </select>
          </div>

          <div class="card-footer">
            <button type="submit" class="btn btn-success"
              style="background-color: #4CAF50; border-color: #4CAF50; padding: 0.5rem 1rem; font-size: 1.1rem;">Xác
              nhận thanh toán</button>
          </div>

        </form>
      </div>
    </div>

    <!-- Hiển thị thông báo -->
    <div v-if="message" class="alert alert-info mt-3">
      {{ message }}
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      order: {
        customerName: '',
        customerPhone: '',
        paymentMethod: 'cod',
        items: [
          { id: 1, name: 'Sản phẩm 1', quantity: 2, price: 50000 },
          { id: 2, name: 'Sản phẩm 2', quantity: 1, price: 150000 }
        ],
      },
      message: ''
    };
  },
  computed: {
    totalPrice() {
      return this.order.items.reduce((total, item) => total + item.quantity * item.price, 0);
    }
  },
  methods: {
    async handleSubmit() {
      try {
        const response = await axios.post('http://127.0.0.1:8000/api/don-hang', this.order);
        this.message = 'Đơn hàng của bạn đã được đặt thành công!';
      } catch (error) {
        this.message = 'Có lỗi xảy ra trong quá trình thanh toán!';
        console.error(error);
      }
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 800px;
}

.list-group-item {
  font-size: 1.1rem;
}

.btn-success {
  width: 100%;
}
</style>