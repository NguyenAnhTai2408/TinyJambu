# BẢN ĐỒ MAPPING TỪ ICC2 SANG OPENLANE (STEP-BY-STEP)

Tài liệu này được viết theo đúng chuẩn luồng thiết kế (Physical Design Flow) của Synopsys ICC2 mà bạn đang học, được ánh xạ 1-1 sang các lệnh TCL tương ứng trong môi trường OpenLane.

---
## 0. Setup environment
*   ```tcl
    package require openlane
    prep -design TinyJambu
    set_netlist /openlane/designs/TinyJambu/tinyjambu_top_nl.v
    set ::env(CURRENT_SDC) /openlane/designs/TinyJambu/tinyjambu_top.sdc
    ```
## 1. Initialize Floorplan
*   **Mục tiêu (ICC2):** Define die size, core area, core utilization, core offset.
*   **Lệnh OpenLane:**
    ```tcl
    init_floorplan
    ```
*   **Kết quả:** Tạo ra khung Die, khung Core và vạch ra khu vực hợp lệ để đặt linh kiện.
*   **Hình ảnh (Minh hoạ):**
    ![Initialize Floorplan](tmp/floorplan/2-initial_fp.def)

---

## 2. Initial Cell Placement
*   **Mục tiêu (ICC2):** `create_placement -floorplan` để đặt nháp các cell vào core.
*   **Trong OpenLane:** Bước này được gộp chung vào giai đoạn Placement phía sau (thuật toán RePlAce xử lý). Ở giai đoạn Floorplan, OpenLane bỏ qua bước xếp nháp standard cell.

---

## 3. Placement Legalization (Dành cho Macro)
*   **Mục tiêu (ICC2):** `legalize_placement` để dọn dẹp overlap của các block/macro.
*   **Trong OpenLane:** OpenLane tự động xử lý qua lệnh `place_macros` (nếu thiết kế của bạn có Macro/SRAM). Với TinyJambu, thiết kế không có Macro nên ta bỏ qua.

---

## 4. Pin Placement
*   **Mục tiêu (ICC2):** `place_pins` để đặt chân tín hiệu (I/O) ra viền chip.
*   **Lệnh OpenLane:**
    ```tcl
    place_io
    ```
*   **Kết quả:** Rải đều ngẫu nhiên (Random pin placement) các chân tín hiệu ra xung quanh viền Core.
*   **Hình ảnh (Minh hoạ):**
    ![Pin Placement](tmp/floorplan/3-io.def)

---

## 5. Power Planning
*   **Mục tiêu (ICC2):** Tạo Power Ring, Mesh, Straps và nối mạng VDD/VSS.
*   **Lệnh OpenLane:** (Gồm 2 bước)
    ```tcl
    # 1. Cắm Tapcell chống nhiễu
    tap_decap_or
    
    # 2. Xây lưới điện VDD/VSS (Power Grid)
    run_power_grid_generation
    ```
*   **Kết quả:** Mạng lưới kim loại (Metal stripes) được đan chéo để cấp nguồn cho toàn bộ chip.
*   **Hình ảnh (Minh hoạ):**
    ![Power Planning](results/floorplan/tinyjambu_top.def)

---

## 6. Floorplan Verification
*   **Mục tiêu (ICC2):** `check_pg_drc`, `check_pg_connectivity`.
*   **Trong OpenLane:** Việc check DRC của lưới điện được thực hiện ở các bước Signoff cuối cùng. Ở đây ta có thể đọc file log để xác nhận không có lỗi DRC khi sinh PDN.

---
> **KẾT THÚC GIAI ĐOẠN FLOORPLAN - CHUYỂN SANG PLACEMENT**
---

## 7. Pre-placement Checking
*   **Mục tiêu (ICC2):** `report_qor -summary`, `report_utilization`.
*   **Lệnh OpenLane:**
    ```tcl
    # Check Timing sơ bộ
    run_sta -log $::env(placement_logs)/pre_place_sta.log -pre_cts -no_save
    
    # Check Area và Utilization
    echo $::env(CORE_AREA)
    echo $::env(FP_CORE_UTIL)
    ```

---

## 8. Placement Configuration
*   **Mục tiêu (ICC2):** Cấu hình Resizer, TIE cells, high-fanout nets.
*   **Lệnh OpenLane:** Thiết lập các biến môi trường trước khi chạy.
    ```tcl
    set ::env(MAX_FANOUT_CONSTRAINT) 5
    set ::env(PL_RESIZER_DESIGN_OPTIMIZATIONS) 1
    ```

---

## 9. Placement Optimization
*   **Mục tiêu (ICC2):** Lệnh `place_opt` (Gồm Cell placement, Timing opt, Buffer insertion, Cell sizing, Legalization).
*   **Lệnh OpenLane:** (Bóc tách thành 3 bước nhỏ)
    ```tcl
    # 1. Sắp xếp tổng quan (Cell Placement / Wirelength optimization)
    global_placement_or
    
    # 2. Tối ưu hoá (Timing opt / Buffer insertion / Cell sizing)
    run_resizer_design
    
    # 3. Hợp thức hoá (Cell movement / Legalization)
    detailed_placement_or
    ```
*   **Kết quả:** Toàn bộ standard cells được gài chặt vào các khe lưới (Rows), không có bất kỳ cell nào đè lên nhau. Các buffer được nhét thêm vào để tối ưu tín hiệu.
*   **Hình ảnh (Minh hoạ Global Placement):**
    ![Global Placement](tmp/placement/6-global.def)
*   **Hình ảnh (Minh hoạ Resizer):**
    ![Resizer Opt](tmp/placement/8-resizer.def)
*   **Hình ảnh (Minh hoạ Detailed Placement):**
    ![Detailed Placement](results/placement/tinyjambu_top.def)

---

## 10. Post-placement Verification
*   **Mục tiêu (ICC2):** `check_legality`, `report_qor -summary`, `report_timing`, `report_congestion`.
*   **Lệnh OpenLane:**
    ```tcl
    # Đánh giá Timing (QoR)
    run_sta -pre_cts -estimate_placement -no_save -log $::env(placement_logs)/dpl_sta.log
    ```
*   **Lưu ý:** `check_legality` đã được OpenDP chạy ngầm bên trong lệnh `detailed_placement_or` ở bước 9. Nếu bị lỗi đè cell (overlap), flow đã báo đỏ ngay lập tức.



