# Glass Music — Spotify remote kiểu Apple Music (liquid glass)

Android · Kotlin · Jetpack Compose · Spotify Web API · LRCLIB (lyrics)

## Tính năng
- Đăng nhập Spotify (OAuth PKCE), xem playlist, tìm bài hát
- Điều khiển phát: play/pause, next, previous, tua
- Màn hình Now Playing kiểu Apple Music: bìa lớn thu nhỏ khi tạm dừng
- Lời bài hát đồng bộ theo từng dòng (LRCLIB), chạm vào dòng để tua tới
- Giao diện liquid glass: nền là bìa album làm mờ + lớp kính trong suốt, viền phản chiếu
- Tuỳ chỉnh: 8 màu có sẵn + thanh chọn sắc độ tự do + độ đậm của kính

## Cài đặt (làm 1 lần)
1. Vào https://developer.spotify.com/dashboard → Create app
   - Redirect URI: `spotifyglass://callback`
   - API/SDK: tick **Web API**
2. Trong app vừa tạo → Settings → **User Management** → thêm email tài khoản Spotify của bạn
   (app ở Development mode chỉ cho tài khoản được thêm đăng nhập)
3. Copy **Client ID**, mở `app/src/main/java/com/example/spotifyglass/Models.kt`
   và thay `YOUR_SPOTIFY_CLIENT_ID`
4. Mở thư mục này bằng **Android Studio** (Ladybug trở lên), chờ Gradle sync, bấm Run

## Cách dùng
- Mở app Spotify chính thức và phát 1 bài trước (để có "thiết bị đang hoạt động"),
  sau đó điều khiển từ Glass Music.
- Điều khiển phát nhạc cần tài khoản **Premium**.
- Hiệu ứng làm mờ nền cần Android 12 (API 31) trở lên; máy cũ hơn vẫn chạy nhưng nền chỉ là gradient.

## Cấu trúc
- `Models.kt` – Config (Client ID) + data class
- `SpotifyAuth.kt` / `SpotifyApi.kt` – đăng nhập và gọi API
- `LyricsRepo.kt` – lấy lời bài hát có timestamp
- `MainViewModel.kt` – trạng thái, đồng bộ mỗi 3 giây, nội suy thanh tiến độ mỗi 0.25 giây
- `Glass.kt` – modifier `.glass()` và nền blur
- `Screens.kt` / `NowPlaying.kt` – toàn bộ giao diện
