<template>
  <div>
    <h2 class="mb-3">Modal + Tabs</h2>

    <button class="btn btn-warning" data-bs-toggle="modal" data-bs-target="#accountModal">
      Tài khoản
    </button>

    <!-- Modal -->
    <div class="modal fade" id="accountModal" tabindex="-1">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">

          <div class="modal-header">
            <h5 class="modal-title">ĐĂNG KÝ/ĐĂNG NHẬP</h5>
            <button class="btn-close" data-bs-dismiss="modal"></button>
          </div>

          <div class="modal-body">

            <ul class="nav nav-tabs">
              <li class="nav-item">
                <button class="nav-link active" data-bs-toggle="tab" data-bs-target="#m-register">Đăng ký</button>
              </li>
              <li class="nav-item">
                <button class="nav-link" data-bs-toggle="tab" data-bs-target="#m-login">Đăng nhập</button>
              </li>
            </ul>

            <div class="tab-content p-3 border border-top-0">

              <!-- Đăng ký -->
              <div class="tab-pane fade show active" id="m-register">
                <h4 class="fw-bold mb-3">Form Đăng Ký Thông Tin</h4>

                    <div class="card p-4">
                        <form>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Họ và Tên</label>
                            <input type="text" class="form-control" placeholder="Nhập họ và tên">
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Email</label>
                            <input type="email" class="form-control" placeholder="Nhập email">
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Số Điện Thoại</label>
                            <input type="text" class="form-control" placeholder="Nhập số điện thoại">
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Mật Khẩu</label>
                            <input type="password" class="form-control" placeholder="Nhập mật khẩu">
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Xác Nhận Mật Khẩu</label>
                            <input type="password" class="form-control" placeholder="Xác nhận mật khẩu">
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold d-block">Giới Tính</label>
                            <input type="radio" name="gt" checked> Nam
                            <input type="radio" name="gt" class="ms-3"> Nữ
                        </div>

                        <div class="mb-3">
                            <label class="form-label fw-bold">Ngôn Ngữ</label>
                            <select class="form-select">
                            <option>Tiếng Việt</option>
                            <option>English</option>
                            </select>
                        </div>

                        <div class="mb-3 form-check">
                            <input type="checkbox" class="form-check-input">
                            <label class="form-check-label">Tôi đồng ý với các điều khoản và điều kiện</label>
                        </div>

                        <button class="btn btn-primary">Đăng Ký</button>

                        </form>
                    </div>
              </div>

              <!-- Đăng nhập -->
              <div class="tab-pane fade" id="m-login">
                <h4 class="fw-bold mb-3">Form Đăng nhập</h4>

                <div class="card p-4">

                    <form>
                    <div class="mb-3">
                        <label class="form-label fw-bold">Email</label>
                        <input type="email" class="form-control" placeholder="Nhập email">
                    </div>

                    <div class="mb-3">
                        <label class="form-label fw-bold">Mật Khẩu</label>
                        <input type="password" class="form-control" placeholder="Nhập mật khẩu">
                    </div>

                    <button class="btn btn-primary">Đăng Nhập</button>
                    </form>

                </div>
              </div>

            </div>
          </div>

          <div class="modal-footer">
            <button class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
          </div>

        </div>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: "Bai234"
}
</script>