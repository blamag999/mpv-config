# Cấu hình mpv

Bộ cấu hình này tùy biến giao diện bằng **uosc**, bổ sung phím tắt và các script hỗ trợ xem video, quản lý phụ đề, chụp ảnh và xử lý clip. Cấu hình hướng đến bản mpv mới có `gpu-next`; `gpu-api=auto` để mpv chọn API đồ họa phù hợp với hệ điều hành và GPU.

## Cài đặt lần đầu

1. Cài mpv bản mới. Nếu dùng Windows, có thể dùng bản portable hoặc bản cài đặt thông thường.
2. Tìm thư mục cấu hình mpv:
   - **Windows:** `%APPDATA%\mpv\`. Với bản portable, có thể dùng thư mục `portable_config` nằm cạnh `mpv.exe`.
   - **Linux:** `~/.config/mpv/`.
   - **macOS:** `~/.config/mpv/`.
3. Trên trang repo, chọn **Code → Download ZIP**, giải nén rồi chép các tệp/thư mục bên trong vào thư mục cấu hình mpv (không lồng thêm một thư mục `mpv-config`). Giữ nguyên cấu trúc như `mpv.conf`, `input.conf`, `scripts/`, `script-opts/`, `fonts/` và `shaders/`. Nếu đã có cấu hình riêng, sao lưu trước rồi chỉ hợp nhất những tệp cần dùng.
4. Khởi chạy mpv và mở thử một video. Có thể kéo thả tệp vào cửa sổ hoặc chạy `mpv "/đường-dẫn/tới/video.mkv"` từ terminal.

### Phụ thuộc tùy chọn

- **yt-dlp** cần có trong `PATH` để mở URL video được hỗ trợ và chọn chất lượng luồng. Cập nhật yt-dlp nếu URL không phát được.
- **wl-clipboard** (`wl-copy`) trên Wayland hoặc **xclip** trên X11 cần thiết cho các phím chụp ảnh vào clipboard trên Linux. Chụp ảnh lưu thành tệp không cần các công cụ này.
- Một số tính năng như tăng tốc phần cứng, codec xuất WebM và shader phụ thuộc vào bản dựng mpv, GPU và driver. Nếu gặp lỗi, thử tắt shader hoặc kiểm tra log của mpv trước khi thay đổi các thiết lập khác.

## Bắt đầu sử dụng

- **Tab**: hiện/ẩn giao diện; di chuyển chuột lên cửa sổ để hiện các nút điều khiển. Giao diện tự ẩn khi con trỏ được ẩn.
- **Nhấp phải**: mở menu chính. Menu có thể tìm nhanh bằng cách gõ tên mục.
- **Space**: tạm dừng/tiếp tục; **← / →**: tua 5 giây; **Shift + ← / →**: tua chính xác 1 giây.
- **o**: mở tệp; **Shift + o**: chọn phụ đề; **p**: danh sách phát; **c**: chương; **?**: xem danh sách phím tắt.
- **j**: đổi phụ đề; **y**: chọn luồng âm thanh; **Shift + y**: mở menu chọn phụ đề; **v**: bật/tắt phụ đề.
- **9 / 0**: giảm/tăng âm lượng; **m**: tắt/bật tiếng.
- **s**: chụp ảnh có phụ đề; **Shift + s**: chụp khung hình không có phụ đề.
- **f** hoặc **Enter**: toàn màn hình; **q**: thoát.

Một số thao tác nâng cao: **Ctrl + v** mở URL từ clipboard, **h** mở lịch sử, **Shift + w** mở công cụ tạo WebM, **Ctrl + Shift + s** bắt đầu cắt không mã hóa lại. Nhấn **?** để xem các phím tắt còn lại; có thể sửa chúng trong `input.conf`.

## Tùy chỉnh

- Sửa các thiết lập phát lại, phụ đề, âm thanh, cache và ảnh chụp trong `mpv.conf`.
- Sửa bố cục, kích cỡ và hành vi giao diện trong `script-opts/uosc.conf`. Để đổi kích cỡ tổng thể, chỉnh `scale` và `scale_fullscreen`.
- Sửa phím tắt trong `input.conf`; mỗi dòng gồm phím, lệnh mpv hoặc script binding, và chú thích menu (nếu có).
- Chọn hồ sơ trong `mpv.conf` bằng tùy chọn `profile=`; các hồ sơ được định nghĩa trong `profiles.conf`.
- Shader trong thư mục `shaders/` không tự bật mặc định. Chỉ bật shader phù hợp với GPU của bạn từ các binding đã chú thích trong `input.conf`.

### Chọn profile theo video

Profile **không tự đổi theo độ phân giải hay định dạng tệp**. Cấu hình hiện tại đặt `profile=Balanced`, nên mọi video bắt đầu bằng profile này trừ khi bạn chọn profile khác.

| Profile | Phù hợp nhất khi | Điều cần biết |
|---|---|---|
| `Balanced` | Xem hằng ngày; video 720p–4K, nhất là khi độ phân giải gần với màn hình. Đây là lựa chọn khởi đầu nên dùng. | Dùng Lanczos cho luma, Catmull–Rom cho chroma, dithering và tính peak HDR. |
| `HighQuality` | Nguồn SD/480p hoặc 720p cần phóng lên màn hình 1080p/4K; thử với anime hoặc nội dung nhiều nét khi GPU đủ mạnh. | Kế thừa `Balanced`, thêm shader RAVU/CfL và tinh chỉnh HDR. Có thể nặng GPU; shader không khôi phục chi tiết đã mất và đôi khi làm lộ nhiễu/artefact của nguồn kém. Với video 4K trên màn hình 4K, lợi ích upscale thường nhỏ. |
| `Fast` | GPU yếu hoặc video đang rớt khung hình, giật hình. | Dùng bilinear, tắt dithering và tính peak HDR để giảm tải; chất lượng scale và xử lý HDR có thể giảm. Với HDR, ưu tiên `Balanced` trừ khi cần `Fast` để phát mượt. |

Ví dụ: xem video 480p trên màn hình 4K thì có thể thử `HighQuality`; xem phim 1080p trên màn hình 1080p hoặc video 4K trên màn hình 4K thì bắt đầu với `Balanced`. Nếu video bị giật, thử `Fast`. So sánh bằng mắt vì chất lượng nguồn và GPU ảnh hưởng kết quả; profile upscale không thể tạo lại chi tiết gốc.

Đổi lâu dài bằng cách sửa dòng `profile=Balanced` trong `mpv.conf` thành `profile=HighQuality` hoặc `profile=Fast`, rồi khởi động lại mpv. Có thể thử tạm thời bằng lệnh `apply-profile HighQuality` trong console. Các dòng preset ở phần Video của `input.conf` đang bị comment, nên hiện không có phím tắt đổi profile.

### Các profile khác

- `[interpolation-activate]` là profile điều kiện: áp dụng đồng bộ `video-sync=display-vdrop` khi bật interpolation bằng **Alt+i**; đây không phải preset tăng độ nét.
- `[extension.gif]` tự lặp GIF và không lưu vị trí phát.
- `[pip]` là chế độ hình-trong-hình, bật bằng **Alt+p**.
- `[Downmix_Audio_5_1]` và `[Downmix_Audio_7_1]` trộn âm thanh vòm xuống stereo cho tai nghe/loa hai kênh. Phím bật các profile này đang bị comment trong `input.conf`; không cần dùng nếu hệ thống âm thanh của bạn đã nhận đúng 5.1/7.1.

`mpv.conf` đặt giới hạn cache trước tối đa 1 GiB và cache lùi tối đa 500 MiB để hỗ trợ tua và lưu luồng. Mức dùng bộ nhớ thực tế thay đổi theo nội dung; nếu máy ít RAM, có thể giảm `demuxer-max-bytes` và `demuxer-max-back-bytes`, nhưng cache nhỏ hơn có thể hạn chế khả năng lưu luồng hoặc tua lại.

## Khắc phục sự cố

- **Không mở được video từ URL:** cài/cập nhật `yt-dlp`, xác nhận lệnh `yt-dlp --version` chạy được trong terminal rồi khởi động lại mpv.
- **Màn hình đen hoặc lỗi khởi tạo đồ họa:** cập nhật mpv và driver GPU; nếu vẫn lỗi, thử tắt shader và kiểm tra log. `gpu-api=auto` cho phép mpv tự chọn API; chỉ đặt API cụ thể khi biết driver của mình cần gì.
- **Ảnh chụp không lưu được:** kiểm tra thư mục `~/Pictures/mpv` có quyền ghi. Với ảnh vào clipboard trên Linux, cài công cụ tương ứng với Wayland/X11 như phần phụ thuộc.
- **Giao diện/phím tắt không hoạt động:** kiểm tra các thư mục `scripts/` và `script-opts/` đã được sao chép đúng vị trí, sau đó xem log khi khởi chạy mpv.

## Ghi công scripts và shaders

- [mpv-player/autocrop](https://github.com/mpv-player/mpv/blob/master/TOOLS/lua/autocrop.lua)
- [ObserverOfTime/clipshot](https://github.com/ObserverOfTime/mpv-scripts/blob/master/clipshot.lua)
- [po5/evafast](https://github.com/po5/evafast)
- [po5/memo](https://github.com/po5/memo)
- [voz.vn/protocol_hook](https://github.com/FirefoxUniverse/FirefoxTweaksVN/tree/main/mpv)
- [natural-harmonia-gropius/quality-menu](https://github.com/natural-harmonia-gropius/mpv-quality-menu)
- [4e6/mpv-reload](https://github.com/4e6/mpv-reload)
- [snylonue/slicing_copy](https://github.com/snylonue/mpv_slicing_copy) (đã chỉnh sửa)
- [jouni/mpv_sponsorblock_minimal](https://codeberg.org/jouni/mpv_sponsorblock_minimal)
- [Sagnac/streamsave](https://github.com/Sagnac/streamsave)
- [po5/thumbfast](https://github.com/po5/thumbfast)
- [tomasklaen/uosc](https://github.com/tomasklaen/uosc)
- [serenae-fansubs/webm](https://github.com/serenae-fansubs/mpv-webm)
- [Idlusen/mpv-ytsub](https://github.com/Idlusen/mpv-ytsub)

### Shaders

- [bjin/mpv-prescalers](https://github.com/bjin/mpv-prescalers/tree/master/gather): RAVU, NNEDI
- [igv/gist](https://gist.github.com/igv): KrigBilateral.glsl
- [Artoriuz/glsl-chroma-from-luma-prediction](https://github.com/Artoriuz/glsl-chroma-from-luma-prediction): CfL_Prediction.glsl
- [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN): ArtCNN (Compute Version)
- [an3223/shaders](https://github.com/AN3223/dotfiles/tree/master/.config/mpv/shaders): nlmeans.glsl, hdeband.glsl
- [haasn/libplacebo.org](https://libplacebo.org/custom-shaders/#full-example): filmgrain.glsl
