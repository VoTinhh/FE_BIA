<template>
  <div class="container mt-4">
    <!-- Header -->
    <div class="card mb-4">
      <div class="card-header text-center bg-primary text-white">
        <h3><b>THÔNG TIN KHÁCH HÀNG</b></h3>
      </div>
      <div class="card-body">
        <div class="mb-3">
          <label for="tenKhachHang" class="font-weight-bold">Tên khách hàng:</label>
          <input 
            id="tenKhachHang" 
            v-model="tenKhachHang" 
            class="form-control d-inline-block w-auto" 
            type="text" 
            placeholder="Nhập tên của bạn"
            :disabled="dangChoi"
          />
        </div>
        <h2 class="text-success">Thời gian đã chơi: <span class="font-weight-bold">{{ thoiGianDaChoi }}</span></h2>
        <button 
          class="btn btn-success m-2" 
          v-on:click="batDau" 
          :disabled="dangChoi || !tenKhachHang"
        >
          Bắt đầu chơi
        </button>
        
        <button 
          class="btn btn-danger m-2" 
          v-on:click="tamDung" 
          :disabled="!dangChoi"
        >
          Tạm dừng
        </button>

        <transition name="fade">
          <div v-if="hienCanhBao" class="alert alert-warning mt-3">
            ⚠️ Bạn sắp hết thời gian chơi, {{ tenKhachHang }}!
          </div>
        </transition>

        <transition name="fade">
          <div v-if="hienKhuyenMai" class="alert alert-success mt-3">
            🎉 Khuyến mãi mới cho bạn, {{ tenKhachHang }}: Giảm 50% cho gói VIP!
          </div>
        </transition>
      </div>
    </div>

    <!-- Body -->
    <div class="card mb-4">
      <div class="card-header bg-info text-white">
        <h3>Danh sách khách hàng đã chơi:</h3>
      </div>
      <div class="card-body">
        <ul class="list-group d-inline-block w-auto">
          <transition-group name="list" tag="ul">
            <li 
              v-for="(khach, index) in danhSachKhachHang" 
              :key="index" 
              class="list-group-item"
              :class="{'bg-light': index % 2 === 0, 'bg-secondary text-white': index % 2 !== 0}"
            >
              {{ khach.ten }} đã chơi {{ khach.thoiGian }} phút {{ khach.giay }} giây.
            </li>
          </transition-group>
        </ul>
      </div>
    </div>

    <!-- Footer -->
    <footer class="text-center mt-4">
      <div class="card">
        <div class="card-body bg-dark text-white">
          <p class="mb-0">Bấm giờ chơi</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      tenKhachHang: "", 
      thoiGianChoi: 0, 
      thoiGianToiDa: 30, 
      thoiGianCanhBao: 20, 
      idGianDoan: null,
      dangChoi: false,
      hienCanhBao: false,
      hienKhuyenMai: false,
      danhSachKhachHang: [] 
    };
  },
  computed: {
    thoiGianDaChoi() {
      const phut = Math.floor(this.thoiGianChoi / 60);
      const giay = this.thoiGianChoi % 60;
      return `${phut} phút ${giay} giây`;
    },
  },
  methods: {
    batDau() {
      this.dangChoi = true;
      this.idGianDoan = setInterval(() => {
        this.thoiGianChoi += 1;
        this.kiemTraCanhBao();
      }, 1000);
    },
    tamDung() {
      this.dangChoi = false;
      clearInterval(this.idGianDoan);
    },
    kiemTraCanhBao() {
      if (this.thoiGianChoi >= this.thoiGianToiDa) {
        this.luuKhachHang(); 
        this.tamDung();
        alert(`Bạn đã hết thời gian chơi, ${this.tenKhachHang}!`);
      } else if (this.thoiGianChoi >= this.thoiGianToiDa - this.thoiGianCanhBao) {
        this.hienCanhBao = true;
      }

      if (this.thoiGianChoi === 600) {
        this.hienKhuyenMai = true;
      }
    },
    luuKhachHang() {
      const phut = Math.floor(this.thoiGianChoi / 60);
      const giay = this.thoiGianChoi % 60;
      
      this.danhSachKhachHang.push({
        ten: this.tenKhachHang,
        thoiGian: phut,
        giay: giay
      });

      this.tenKhachHang = "";
      this.thoiGianChoi = 0;
      this.hienCanhBao = false;
      this.hienKhuyenMai = false;
    }
  },
};
</script>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
}
.list-enter-active, .list-leave-active {
  transition: all 0.5s ease;
}
.list-enter, .list-leave-to {
  opacity: 0;
  transform: translateY(30px);
}
</style>
