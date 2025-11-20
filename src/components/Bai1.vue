<template>
  <div class="mt-4">
    <h2 class="text-center text-danger fw-bold mb-3">
      Bảng Thành Phần Dinh Dưỡng
    </h2>

    <table class="table table-bordered">
      <thead>
        <tr style="background-color:#ffc107;">
          <th rowspan="2" class="text-center align-middle">Thành Phần</th>
          <th colspan="2" class="text-center align-middle">Giá Trị</th>
        </tr>
        <tr style="background-color:#ffc107;">
          <th class="text-center align-middle">Khối Lượng</th>
          <th class="text-center align-middle">% DV*</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td>Calories</td>
          <td>200 kcal</td>
          <td>20%</td>
        </tr>

        <tr>
          <td>Chất Béo</td>
          <td>9 g</td>
          <td>14%</td>
        </tr>

        <tr>
          <td>Chất Béo Bão Hòa</td>
          <td>4 g</td>
          <td>20%</td>
        </tr>

        <tr>
          <td>Chất Đạm</td>
          <td>8 g</td>
          <td>16%</td>
        </tr>

        <tr>
          <td>Chất Xơ</td>
          <td>5 g</td>
          <td>20%</td>
        </tr>

        <tr>
          <td>Đường</td>
          <td>12 g</td>
          <td>-</td>
        </tr>

        <tr>
          <td rowspan="2" class="align-middle">Vitamin</td>
          <td>Vitamin C</td>
          <td>25%</td>
        </tr>

        <tr>
          <td>Vitamin D</td>
          <td>10%</td>
        </tr>

      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: "Bai1",
};
</script>