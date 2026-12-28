# ImmortalWrt cho Viettel / SDMC NR3053

Firmware **ImmortalWrt 25.12.x** (Linux Kernel `6.12`) tự động build hàng tuần qua GitHub Actions cho router **Viettel / SDMC NR3053** (MediaTek Filogic `MT7981B`, 3 cổng LAN + 1 cổng WAN).

## Tính năng & cấu hình mặc định

- **Giao diện & ngôn ngữ:** LuCI đặt ngôn ngữ mặc định tự động (`auto`), đã loại bỏ các gói ngôn ngữ tiếng Trung (`zh-cn`) và tiếng Việt (`vi`).
- **Hệ thống:** Múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, `UTC+7`), tự động bật `irqbalance` và tối ưu `uhttpd`.
- **Wi-Fi 6 (MT7981 / MT7915):** Bật sẵn MU-MIMO và Beamforming (SU/MU, HE) ở lần khởi động đầu tiên.
- **Hỗ trợ USB (máy đã mod):** Đã bật sẵn `usb-phy` trong DTS (không ảnh hưởng máy nguyên bản); máy có cổng USB chỉ cần cài thêm `kmod-usb3` và driver cần dùng từ kho APK.
- **Tiện ích tích hợp sẵn:** `luci-app-filemanager`, `block-mount`, `htop`, `curl`, `tcpdump`, `iperf3`, `bridger`, `iwinfo`, `kmod-tcp-bbr`, cùng đầy đủ nhóm `kmod-crypto-*` phục vụ WireGuard / TLS.
- **Kho gói lai (Hybrid APK Repo):** Tự động cấu hình `/etc/apk/repositories.d/distfeeds.list` ở lần khởi động đầu tiên — ưu tiên kho `kmod` riêng của repo (luôn khớp vermagic kernel) kết hợp kho gói chính thức của ImmortalWrt.

## Cấu trúc repository

| Đường dẫn | Mô tả |
|---|---|
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Workflow tự động kiểm tra bản mới, build firmware và publish kho kmod |
| [`seed.config`](seed.config) | Danh sách gói và tùy chọn cấu hình kernel / package |
| [`mt7981b-sdmc-nr3053.dts`](mt7981b-sdmc-nr3053.dts) | Device Tree của Viettel / SDMC NR3053 |
| [`uboot-ubi-httpd/`](uboot-ubi-httpd/) | Bộ bootloader và U-Boot env (`bl2.bin`, `fip.bin`, `u-boot-env.bin`) dùng để khôi phục |

## Cài đặt & nâng cấp

Tải firmware tương ứng tại mục **Releases**:

- **Flash lần đầu qua U-Boot:** dùng file `*squashfs-factory.bin`.
- **Nâng cấp từ ImmortalWrt / OpenWrt (LuCI hoặc SSH):** dùng file `*squashfs-sysupgrade.bin` (hỗ trợ `SUPPORTED_DEVICES`: `viettel,nr3053`, `sdmc,nr3053`).
- **Khởi động tạm để cứu hộ / thử nghiệm:** dùng file `*initramfs-kernel.bin`.

> **Lưu ý khi nâng cấp:**
> - Sao lưu cấu hình trước khi flash.
> - Nếu chọn **Keep settings** từ bản cũ có dư cổng `lan4` trong `/etc/config/network`, hãy vào **Network → Interfaces → Devices → `br-lan` → Configure** và bỏ chọn `lan4`.
> - Chỉ sử dụng các file trong `uboot-ubi-httpd/` khi hiểu rõ quy trình khôi phục U-Boot; thao tác sai có thể làm hỏng thiết bị.

## Kho Kmod (APK)

- Firmware được build kèm `CONFIG_ALL_KMODS=y` và kiểm tra khớp phiên bản kernel (`6.12.x`) cho toàn bộ `kmod-*.apk` trước khi phát hành.
- Kho APK được host trên GitHub Pages (nhánh `packages`, giới hạn tối đa `850MB`, tự động xóa phiên bản cũ nhất khi vượt ngưỡng và chỉ giữ 1 commit duy nhất):
  ```text
  https://duyhien94k.github.io/Immortalwrt-SDMC-NR3053/releases/<version>/targets/mediatek/filogic/packages/packages.adb
  ```
- Cài thêm gói qua SSH:
  ```sh
  apk update
  apk add <ten-goi>
  ```
- **Lưu ý:** Gói `kmod` chỉ tương thích với đúng phiên bản firmware được build cùng đợt; không cài chéo `kmod` từ bản khác.

## Tự động hóa Build (GitHub Actions)

- **Lịch tự động:** Chạy vào **02:00 UTC Thứ Hai hàng tuần** (09:00 giờ Việt Nam). Nếu bản ổn định `25.12.x` mới nhất đã có Release thì chỉ cập nhật trạng thái kiểm tra.
- **Chạy thủ công:** Vào **Actions → Build ImmortalWrt NR3053 (Auto 25.12.x) → Run workflow**:
  - `version`: nhập phiên bản cụ thể (ví dụ `25.12.2`) hoặc để trống để lấy bản `25.12.x` mới nhất.
  - `force_rebuild`: ép build lại ngay cả khi Release đã tồn tại.
  - `test_keepalive`: chạy thử bước cập nhật keepalive.

---

*Kiểm tra cập nhật tự động gần nhất: 2026-12-28 16:34:31 (UTC+7) — ImmortalWrt 25.12.2*
