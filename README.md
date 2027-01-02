# ImmortalWrt cho SDMC NR3053 (MediaTek MT7981 / Filogic)

Firmware **ImmortalWrt** tự động build hàng tuần cho **SDMC NR3053** (`mediatek/filogic`), hỗ trợ cả bản **Stable (`25.12.x`)** và **SNAPSHOT (`master`)**.

## Tính năng tích hợp sẵn
- **DTS riêng:** `mt7981b-sdmc-nr3053.dts` (3 cổng LAN: `lan1 lan2 lan3`, 1 cổng WAN: `wan`).
- **Hỗ trợ sẵn SPI-NAND Dosilicon (`DS35Q2GBS`):** ImmortalWrt `openwrt-25.12` đã tích hợp sẵn patch `341-mtd-spinand-Support-dosilicon.patch`.
- **Tối ưu mặc định khi khởi động lần đầu (`uci-defaults`):**
  - Múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, `ICT-7`).
  - Bật sẵn **MU-MIMO & Beamforming** (SU/MU, HE) đúng cấp **`wifi-device` (`radio0`, `radio1`)** — mọi SSID tạo sau đều tự động thừa hưởng.
  - Bật sẵn **`irqbalance`** và tối ưu `uhttpd` cho LuCI.
- **Kho package & USB:** bật sẵn `CONFIG_ALL_KMODS=y` và `CONFIG_ALL_NONSHARED=y` để cài `kmod-usb3`, `kmod-usb-storage`, `kmod-fs-ext4`, `block-mount`, `luci-app-samba4`, `usteer`, `luci-proto-wireguard`... đúng vermagic qua `apk`.
- **Tự động dọn dẹp:** giữ lại 2 lần chạy gần nhất và xóa các deployment `github-pages` cũ (`inactive`) sau mỗi lần build.

## Lịch build tự động (GitHub Actions)

| Workflow | File | Lịch chạy (Thứ Hai) | Tag Release | Kho package (`apk`) |
| :--- | :--- | :--- | :--- | :--- |
| **Stable (`25.12.x`)** | `.github/workflows/build-stable.yml` | **02:00 UTC (09:00 VN)** | `v25.12.x` (`Latest`) | `releases/<VERSION>/targets/mediatek/filogic/packages/` |
| **SNAPSHOT (`master`)** | `.github/workflows/build-snapshot.yml` | **06:00 UTC (13:00 VN)** | `snapshot-latest` (`Pre-release`) | `snapshots/targets/mediatek/filogic/packages/` |

> Hai workflow chạy cách nhau **4 tiếng** và tách riêng 2 thư mục trên nhánh `packages` (GitHub Pages), nên không đè hay lẫn `kmod`/vermagic của nhau.

## Cấu trúc thư mục
| Đường dẫn | Mô tả |
| :--- | :--- |
| `.github/workflows/build-stable.yml` | Build bản ImmortalWrt Stable `25.12.x` hàng tuần |
| `.github/workflows/build-snapshot.yml` | Build bản ImmortalWrt SNAPSHOT (`master`) hàng tuần |
| `mt7981b-sdmc-nr3053.dts` | Device Tree cho SDMC NR3053 |
| `seed.config` | Cấu hình gói mặc định khi build firmware |
| `uboot-ubi-httpd/` | Bootloader U-Boot tham khảo (`bl2.bin`, `fip.bin`, `u-boot-env.bin`) |

## Lưu ý khi flash firmware
- Kiểm tra đúng phần cứng **SDMC NR3053** và chọn đúng file (`factory.bin`, `sysupgrade.bin`, hoặc `initramfs-kernel.bin`).
- Đối chiếu mã băm trong `sha256sums.txt` trước khi nạp firmware.
