<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Đánh Giá Phòng Chơi</h1>
    <div class="row">
      <!-- Phần Đánh Giá -->
      <div class="col-lg-5">
        <div class="rating-box p-4 rounded bg-light border shadow-sm">
          <h3 class="mb-4 text-center text-primary">Để lại đánh giá của bạn</h3>
          <form @submit.prevent="guiDanhGia">
            <div class="mb-4">
              <input v-model="tenNguoiDung" class="form-control form-control-lg" placeholder="Nhập tên của bạn"
                required />
            </div>
            <div class="mb-4">
              <textarea v-model="noiDungDanhGia" class="form-control form-control-lg" rows="4"
                placeholder="Nhập nội dung đánh giá của bạn" required></textarea>
            </div>
            <div class="mb-4">
              <label class="form-label">Chọn số sao:</label>
              <div class="star-rating d-flex align-items-center">
                <span v-for="n in 5" :key="n" class="star" :class="{ 'active': n <= soSao }" @click="chọnSoSao(n)">
                  ★
                </span>
              </div>
            </div>
            <button type="submit" class="btn btn-primary btn-lg w-100">Gửi Đánh Giá</button>
          </form>
        </div>
      </div>

      <!-- Phần Danh Sách Đánh Giá -->
      <div class="col-lg-7">
        <div class="card shadow-sm">
          <h3 class="card-header text-center text-white bg-primary">Danh Sách Đánh Giá</h3>
          <div class="card-body">
            <div class="reviews-list">
              <div class="review p-3 mb-4 bg-light border rounded shadow-sm" v-for="(danhGia, index) in danhSachDanhGia"
                :key="index">
                <strong class="text-primary">{{ danhGia.tenNguoiDung }}:</strong>
                <p class="mb-2">{{ danhGia.noiDungDanhGia }}</p>
                <p class="text-warning"><strong>Đánh giá:</strong> {{ danhGia.soSao }} sao</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from '../../assets/core/BaseRequest';

export default {
  data() {
    return {
      tenNguoiDung: '',
      noiDungDanhGia: '',
      soSao: 0,
      danhSachDanhGia: []
    };
  },
  methods: {
    async guiDanhGia() {
      const danhGiaMới = {
        tenNguoiDung: this.tenNguoiDung,
        noiDungDanhGia: this.noiDungDanhGia,
        soSao: this.soSao
      };

      try {
        await axios.post('danh-gia', danhGiaMới);
        await this.fetchDanhGia();

        this.tenNguoiDung = '';
        this.noiDungDanhGia = '';
        this.soSao = 0;
      } catch (error) {
        console.error("Có lỗi xảy ra khi gửi đánh giá:", error);
      }
    },
    async fetchDanhGia() {
      try {
        const response = await axios.get('danh-gia');
        this.danhSachDanhGia = response.data;
      } catch (error) {
        console.error("Có lỗi xảy ra khi lấy danh sách đánh giá:", error);
      }
    },
    chọnSoSao(n) {
      this.soSao = n;
    }
  },
  mounted() {
    this.fetchDanhGia();
  }
};
</script>

<style scoped>
/* Giao diện sao */
.star-rating {
  font-size: 35px;
}

.star {
  cursor: pointer;
  color: gray;
}

.star.active {
  color: gold;
}

/* Giao diện review */
.review {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  background-color: #f9f9f9;
}

.review p {
  margin: 0;
}

/* Giao diện chung */
.rating-box {
  background-color: #f7f7f7;
}

.card {
  margin-top: 30px;
}

.reviews-list {
  max-height: 400px;
  overflow-y: auto;
}
</style>
