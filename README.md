# ESP32-P4 Development Board — PCB Design Course (`intern-261-pcb-course`)

> Dàn ý trình bày dự án thiết kế mạch in (PCB) **ESP32-P4 DevKit** — tổng hợp các chức năng hệ thống, ngoại vi tích hợp và các kỹ thuật thiết kế Schematic/PCB áp dụng trong quá trình thực hiện.

---

## 1. Tổng quan dự án (Project Overview)
- **Mục tiêu thiết kế**: Xây dựng bo mạch phát triển xoay quanh vi điều khiển **ESP32-P4** (tham chiếu kiến trúc từ Espressif ESP32-P4-EYE), tích hợp đầy đủ nguồn, hiển thị, camera, lưu trữ và kết nối không dây trên kích thước nhỏ gọn.
- **Thông số tổng quan bo mạch**:
  - **Phần mềm thiết kế**: KiCad 10
  - **Số lớp PCB**: 4 lớp (FR4)
  - **Kích thước bo mạch**: ~70.8 mm × 46.6 mm
  - **Độ phức tạp**: ~218 footprints, 190 nets, ~492 vias
- **Cấu trúc thư mục dự án**:
  - `ESP43P4.kicad_pro` / `ESP43P4.kicad_pcb`: File dự án và layout PCB chính
  - `ESP43P4.kicad_sch`: Sơ đồ nguyên lý tầng tổng (SoC ESP32-P4, Flash, XTAL, phân trang)
  - `power.kicad_sch`: Khối nguồn, sạc pin Li-Ion, chuyển mạch nguồn và cổng USB Type-C
  - `peripherals_hs.kicad_sch`: Khối ngoại vi tốc độ cao (Camera MIPI CSI, LCD 1.54", I2C Level Shifter, Header mở rộng)
  - `wifi_sdcard.kicad_sch`: Khối kết nối không dây ESP32-C6 và khe cắm thẻ nhớ MicroSD
  - `ESP32P4_footprint/`: Thư viện symbol & footprint tùy biến (`ESP32-P4`, `ESP32-C6-MINI-1U-H4`, `TF-015`)
  - `BOM_ESP32P4.xlsx`: Bảng kê vật tư (BOM) và danh mục đặt mua linh kiện

---

## 2. Chức năng chính & Kiến trúc hệ thống (Core Functions & Architecture)

### 2.1. Khối xử lý trung tâm & Bộ nhớ
- **SoC chính**: **ESP32-P4** (Dual-Core RISC-V, đóng gói QFN-56, `U4`) xử lý trung tâm, đồ họa và camera tốc độ cao.
- **Tạo xung nhịp**: Thạch anh 40 MHz SMD 2016 (`Y1`, `X201640MOB4SI`) kèm tụ tải.
- **Bộ nhớ ngoài**: NOR Flash **16 MB (128 Mbit)** giao tiếp SPI (`GD25Q128ESIG` / `W25Q128JVS`, `U2`).

### 2.2. Khối kết nối không dây (Wireless Co-processor)
- **Module phụ trợ**: **ESP32-C6-MINI-1U-H4** (`U11`) bổ sung kết nối **Wi-Fi 6 & BLE 5** cho ESP32-P4.
- **Giao tiếp liên chip**: Kết nối với ESP32-P4 qua bus SDIO (`SD1_*`) và UART (`C6_U0TXD`, `C6_U0RXD`), kèm chân điều khiển `C6_EN`, `C6_BOOT`.

### 2.3. Hệ thống quản lý nguồn (Power Tree)
- **Nguồn đầu vào đa dạng**:
  - 2 cổng **USB Type-C** (cấp nguồn 5V `VBUS` + truyền dữ liệu/debug)
  - Cổng pin **Li-Ion 1S** (`J25`, JST GH 2P 1.25 mm)
- **Mạch sạc pin**: IC sạc tuyến tính 1A **AP5056 / TP4056** (`U20`, ESOP-8), cài đặt dòng sạc (500 mA với `R10 = 2 kΩ`) và tín hiệu báo trạng thái sạc (`BAT_CHRG`, `BAT_STBY`).
- **Chuyển mạch & điều khiển nguồn**: Mạch Power Path bằng P-MOSFET (`AO3401A`) và Diode Schottky (`BAT54CW`, `DSS24`), kết hợp công tắc gạt `SW7` và tín hiệu `PWR_CTRL`.
- **Các tầng ổn áp (Regulators)**:
  - **Buck DC-DC 2A** (`TLV62569`, `U1` + cuộn cảm `L1` 2.2 µH): Tạo nguồn lõi hiệu suất cao `ESP_VDD_HP`.
  - **Buck DC-DC 2A** (`TLV62569ADRL`, `U12` + cuộn cảm `L5` 2.2 µH): Tạo nguồn `3V3` cho hệ thống (`ESP_3V3`) và ngoại vi (`3V3_PERI`).
  - **LDO 3.3V 500 mA** (`ME6211C33M5G-N`, `U16`): Tạo nguồn sạch, ít nhiễu riêng cho khối Camera (`CAM_AVDD` / `CAM_3V3`).
  - **LDO nội trên chip**: Khai thác các đầu ra `ESP_LDO_VO1..4` theo khuyến nghị của Espressif.

---

## 3. Hệ thống ngoại vi & Giao tiếp (Peripherals & Interfaces)

| Nhóm ngoại vi | Chuẩn giao tiếp | Linh kiện / Cổng kết nối | Ghi chú chức năng |
| :--- | :--- | :--- | :--- |
| **Camera** | MIPI CSI (vi sai) + I2C | Cổng FPC 26P 0.5 mm (`J24`) | `CSI_CLKP/N`, `CSI_DATA0P/N`, `CAM_MCLK`, `CAM_RESET`, kèm mạch **I2C Level Shifter** (`Q4` SI2302) |
| **Màn hình LCD 1.54"** | SPI + Backlight PWM | Cổng FPC 12P 0.5 mm (`J5`) | `LCD_SCLK`, `LCD_SDA`, `LCD_CS`, `LCD_DC`, `LCD_RST`, `LCD_BL` |
| **Đèn trợ sáng** | GPIO Control | LED trắng SMD 2835 (`D1`) | Điều khiển bật/tắt qua `LED_CTRL` |
| **Lưu trữ MicroSD** | SDMMC 4-bit | Khe thẻ `TF-015` Push-Push (`Card1`) | `SD2_CLK`, `SD2_CMD`, `SD2_D0..D3`, đóng cắt nguồn thẻ qua P-MOSFET (`Q5`) |
| **USB kép** | USB Serial/JTAG & USB High-Speed | 2 × USB Type-C 16P (`J6`, `J23`) | Nạp firmware, debug JTAG và truyền dữ liệu tốc độ cao |
| **Mở rộng GPIO** | GPIO đa năng | Pin Header 2×10 2.54 mm SMD (`J22`) | Đưa ra các chân `CNN_GPIO*` phục vụ mở rộng ngoại vi |
| **Tương tác người dùng** | Digital I/O | 5 nút nhấn SMD (`SW1–SW5`), công tắc `SW7`, LED (`D5`, `D19`, `D25`) | Nút `EN`/Reset, `BOOT` (`GPIO35_BOOT`), 3 nút chức năng (`BUTTON_1..3`), LED báo nguồn/sạc |

---

## 4. Các kỹ thuật thiết kế Schematic & PCB áp dụng (Design Techniques)

### 4.1. Kỹ thuật thiết kế Sơ đồ nguyên lý (Schematic)
- **Thiết kế phân cấp (Hierarchical Schematic)**: Tách mạch thành 4 sheet độc lập theo khối chức năng (`ESP43P4`, `power`, `peripherals_hs`, `wifi_sdcard`), giúp dễ đọc, dễ review và tái sử dụng.
- **Đặt tên Net & phân nhóm rõ ràng**: Sử dụng hierarchical labels, global labels và ký hiệu nguồn chuẩn hóa để kiểm soát ERC chặt chẽ.

### 4.2. Cấu trúc xếp lớp 4 lớp (4-Layer PCB Stackup)
- **Cấu hình stackup FR4** ($\varepsilon_r = 4.4$, độ dày ~1.6 mm):
  - `F.Cu` (35 µm) — Tín hiệu & linh kiện chính
  - *Prepreg 0.0994 mm*
  - `In1.Cu` (15.2 µm) — Mặt phẳng tham chiếu GND liên tục (Reference Plane)
  - *Core 1.265 mm*
  - `In2.Cu` (15.2 µm) — Phân phối nguồn / tín hiệu lớp trong
  - *Prepreg 0.0994 mm*
  - `B.Cu` (35 µm) — Tín hiệu & linh kiện mặt sau
- **Mục đích**: Giảm diện tích vòng dòng hồi tiếp (return path), hạn chế EMI/crosstalk và hỗ trợ kiểm soát trở kháng cho các đường tốc độ cao.

### 4.3. Quy hoạch Net Class & Design Rules (Mật độ cao)
- **Phân lớp đường mạch theo dòng và độ nhạy**:
  - `PWR_MAIN` (`VBUS`, `VBAT`, `3V3*`): track width **0.5 mm**, clearance 0.15 mm
  - `PWR_CORE` (`VDD_HP*`): track width **0.5 mm**, clearance 0.1 mm
  - `PWR_ANA`: track width **0.3 mm**, clearance 0.15 mm
  - `FB` (`FB_3V3`, `FB_VDD_HP`): track width **0.1 mm**, clearance 0.15 mm (cách ly khỏi nhiễu switching)
  - `Default`: track width **0.15 mm**, clearance 0.1 mm
- **Kỹ thuật mật độ cao**: Áp dụng linh kiện kích thước nhỏ (`0201` và `01005`) quanh khu vực fanout của ESP32-P4, kích thước via nhỏ `0.45 mm / 0.2 mm` (và `0.6 mm / 0.3 mm`) cùng min track/space `0.1 mm`.

### 4.4. Định tuyến tín hiệu tốc độ cao (High-Speed Routing)
- **Differential Pairs**: Đi dây cặp vi sai song song, giữ khoảng cách đều và tối thiểu số lần chuyển lớp cho **MIPI CSI** (`CSI_CLK`, `CSI_DATA0`) và **USB** (`D+/D-`).
- **Quản lý đường Clock**: Đặt thạch anh 40 MHz (`Y1`) sát chân `XIN/XOUT` của ESP32-P4; đi ngắn và giữ khoảng cách an toàn cho `CAM_MCLK`, `SD2_CLK`, `FLASH_CK`.

### 4.5. Toàn vẹn nguồn, Tản nhiệt & Chống nhiễu (PI / Thermal / ESD / RF)
- **Cách ly nguồn Analog & Switching**: Dùng LDO riêng (`ME6211`) cho `CAM_AVDD`, tách biệt với nhiễu chuyển mạch từ các bộ Buck `TLV62569`.
- **Tối ưu Switching Loop & Feedback**: Bố trí tụ đầu vào/ra và cuộn cảm (`L1`, `L5`) sát IC Buck; kéo đường `FB` tránh xa node SW.
- **Decoupling**: Bố trí tụ lọc `0.1 µF` / `1 µF` / `10 µF` sát chân nguồn của ESP32-P4 và các IC.
- **Tản nhiệt (Thermal Management)**: Sử dụng thermal pad và mảng thermal vias cho `ESP32-P4` (QFN-56) và IC sạc `AP5056` (ESOP-8).
- **Bảo vệ ESD**: Đặt 13 diode TVS 3.3V (`LESD8D3.3CAT5G`, `LESD5Z3.3CT1G`) ngay sát cổng USB Type-C, giao tiếp ngoài và nút nhấn.
- **Bố trí RF (ESP32-C6)**: Đặt module `ESP32-C6-MINI-1U-H4` ở vị trí tối ưu cho kết nối anten, đảm bảo khoảng trống đồng và tiếp mass tốt.

### 4.6. Quản lý BOM & Chuẩn bị sản xuất (DFM / DFA)
- Chuẩn hóa giá trị linh kiện (tụ/trở dùng chung giá trị phổ biến) để giảm số lượng mã linh kiện (line items).
- Tổng hợp bảng kê vật tư đầy đủ MPN và nhà cung cấp tại `BOM_ESP32P4.xlsx`.

---

## 5. Kiểm chứng, Kết quả & Hướng phát triển (Verification & Next Steps)
- [ ] **Kiểm tra ERC & DRC**: Đảm bảo 0 lỗi nghiêm trọng trước khi xuất Gerber.
- [ ] **Hình ảnh minh họa**: *(Chèn ảnh chụp Schematic, Layout 2D từng lớp, và 3D View mặt trên/dưới của PCB)*.
- [ ] **Kế hoạch Bring-up & Kiểm thử phần cứng**:
  1. Đo chạm chập các rail nguồn (`VBUS`, `VBAT`, `3V3`, `VDD_HP`, `CAM_AVDD`) trước khi cấp điện.
  2. Kiểm tra mạch sạc pin `AP5056` và chuyển mạch nguồn USB/Pin.
  3. Kết nối USB Serial/JTAG, kiểm tra nhận chip ESP32-P4 và nạp firmware test.
  4. Kiểm thử lần lượt: Flash 16 MB, MicroSD, LCD 1.54", Camera MIPI CSI, và kết nối Wi-Fi/BLE qua ESP32-C6.
- [ ] **Đánh giá & Cải tiến**: Ghi nhận bài học kinh nghiệm về bố trí linh kiện `0201`/`01005`, tối ưu trở kháng và tản nhiệt cho phiên bản phần cứng tiếp theo.
