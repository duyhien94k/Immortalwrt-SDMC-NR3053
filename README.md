# ImmortalWrt cho Viettel SDMC NR3053

Firmware ImmortalWrt tự build cho router **Viettel / SDMC NR3053** (MT7981B, 3 LAN + 1 WAN), tự động build mỗi tuần qua GitHub Actions.

## Nội dung repo

| File / thư mục | Mô tả |
|---|---|
| `.github/workflows/build.yml` | Workflow build firmware và publish kho kmod |
| `seed.config` | Cấu hình gói (package selection) cho build |
| `mt7981b-sdmc-nr3053.dts` | Device tree của NR3053 |
| `uboot-ubi-httpd/` | Bootloader và U-Boot env (bl2, fip, u-boot-env) để khôi phục qua U-Boot |

## Build

- Build tự động mỗi thứ Hai lúc 02:00 UTC (09:00 giờ Việt Nam). Nếu bản ImmortalWrt 25.12.x mới đã có Release thì bỏ qua.
- Chạy thủ công: **Actions → Build ImmortalWrt NR3053 → Run workflow**. Có thể nhập phiên bản cụ thể (ví dụ `25.12.2`) hoặc bật *force rebuild*.
- Firmware xuất ra trong mục **Releases**: file `*sysupgrade.bin` để nâng cấp qua LuCI, `*factory.bin` để flash lần đầu qua U-Boot.

## Kho kmod (APK)

Firmware được build kèm **toàn bộ kmod** (`CONFIG_ALL_KMODS=y`) để kmod luôn khớp vermagic với kernel. Kho kmod được publish qua GitHub Pages của repo, giới hạn 850MB, tự xóa các phiên bản cũ nhất khi vượt giới hạn. Kho chỉ giữ một commit duy nhất để không phình lịch sử git.

Mỗi bản Release ghi rõ phiên bản ImmortalWrt và phiên bản kernel (`6.12.x`). Workflow kiểm tra mọi file kmod đều khớp kernel đó trước khi publish.

Máy chạy firmware này tự trỏ tới kho kmod ở lần khởi động đầu tiên (`/etc/uci-defaults/zz-custom-repos`).

Lưu ý: kmod cài từ kho chỉ dùng được với đúng phiên bản firmware đã build cùng lúc. Khi nâng cấp, nên nâng cả hệ thống, không cài lẻ kmod từ bản khác.

## Gói phần mềm

Image không kèm sẵn các gói sau, cài thủ công khi cần (`apk add ...`):

- Tiếng Việt: `luci-i18n-base-vi`, `luci-i18n-firewall-vi`, `luci-i18n-package-manager-vi` (và `CONFIG_LUCI_LANG_vi` nếu build lại)
- Chặn quảng cáo: `adblock`
- Cân bằng Wi-Fi: `usteer`
- DNS over HTTPS: `https-dns-proxy`, `luci-app-https-dns-proxy`
- Thông tin Wi-Fi: `iwinfo`
- WireGuard: `luci-proto-wireguard`, `wireguard-tools`, `kmod-wireguard`
- Khác: `irqbalance`, `htop`, `curl`, `tcpdump`, `iperf3`, `bridger`, `kmod-tcp-bbr`

Tiếng Trung (zh-cn) đã được loại bỏ khỏi build.

## Lưu ý

- Trước khi flash, sao lưu cấu hình hiện tại. Nếu nâng cấp từ bản cũ có `lan4` trong `/etc/config/network`, bỏ chọn `lan4` ở **Network → Interfaces → Devices → br-lan → Configure**.
- Bootloader và U-Boot env trong `uboot-ubi-httpd/` dùng để khôi phục. Chỉ thao tác khi hiểu rõ quy trình, sai thao tác có thể làm hỏng thiết bị.

---

*Kiểm tra cập nhật tự động gần nhất: 2026-12-15 00:04:57 (UTC+7) — ImmortalWrt 25.12.2*
