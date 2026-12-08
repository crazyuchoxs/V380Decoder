# AGENTS.md

## Build & verification
- .NET 10 SDK, satu proyek di root (`V380Decoder.csproj`). Tidak ada proyek test, lint, formatter, atau typecheck — verifikasi = `dotnet build` + uji dengan kamera sungguhan. CI hanya publish release (`.github/workflows/release.yaml`, trigger tag `v*.*.*` atau manual dispatch), tidak menjalankan test.
- Jalankan dengan argumen: `dotnet run -- --id ... --password ... --ip ...` (tanda `--` wajib).
- Peringatan trim/AOT (IL2026, IL2087, IL3050) sengaja dimatikan di csproj karena rilis adalah single-file trimmed. Jangan hapus suppressions tanpa mencoba `dotnet publish` trimmed. Khusus `win-x86` harus **tanpa** `PublishTrimmed` (tidak kompatibel dengan IL Trimmer).

## Alur eksekusi
- Entrypoint `Program.cs`; semua kode lain di folder `src/` yang flat dengan namespace `V380Decoder.src` (bukan per-fitur folder).
- `V380Client` memegang seluruh protokol TCP: auth (`1167/1168`), login stream (`301/401`), `303` start-stream, reassembly/dekripsi frame, dan semua perintah kontrol. Loop `Run` melakukan reconnect otomatis. Metode kontrol (`Ptz*`, `Light*`, `Siren*`, `Image*`) mengirim byte mentah ke `streamStream` aktif dan mengembalikan `false` bila tidak ada stream.
- `RtspServer` dan `WebServer` hanya dibuat saat `--output rtsp` (default). Endpoint `/snapshot`, `/mjpeg`, API `/api/*`, dan ONVIF berbagi satu host ASP.NET di `--http-port`; ONVIF hanya berfungsi di mode RTSP. `--secure` memakai kredensial kamera untuk HTTP Basic di endpoint web dan WS-Security di ONVIF.
- **stdout adalah kanal biner**: `--output video|audio` menulis H.264/A-Law mentah ke stdout. Semua log harus ke `Console.Error` (`LogUtils.debug` sudah begitu); `Console.WriteLine` di jalur penerimaan akan merusak output yang di-pipe.
- `src/AppJsonSerializerContext.cs` adalah `TypeInfoResolver` untuk JSON ASP.NET **dan** `DispatchRelayServer`. Setiap tipe baru yang diserialisasi di jalur tersebut harus ditambahkan sebagai `[JsonSerializable(typeof(T))]` di sana, atau gagal saat runtime ketika trimmed.

## Argumen CLI
- `ArgParser.GetArg` case-insensitive, diam-diam mengabaikan argumen tak dikenal, dan memperlakukan bool sebagai flag presence-only (token setelahnya tidak dikonsumsi). Flag non-bool wajib diikuti nilai atau melempar `ArgumentException`.
- Menambah opsi berarti mengubah tiga tempat: parsing/default di `Program.cs`, teks hardcode `PrintHelp()` di bawah file yang sama, dan tabel argumen di README.
- `.vscode/launch.json` memakai `--user` (bukan `--username`), jadi diabaikan parser dan username jadi `admin`. Perbaiki launch config, jangan parser.
- `--source cloud` mengabaikan `--ip`: relay IP diambil lewat `DispatchRelayServer` (HTTP bertanda tangan ke `dispa1.av380.net`). Start normal juga melakukan broadcast UDP discovery (`DeviceDiscovery`, bind 10009 → broadcast 10008) lewat `SetDeviceInfo()`.

## Media & protokol
- `deviceVersion > 30` berarti media terenkripsi: AES-128-ECB dengan key dari auth ticket (`GenerateMediaKey`). `communicationVersion == 21` memakai `DecryptMediaPre2k` yang ditandai belum teruji di kode.
- Tipe frame: `0x00`/`0x28` = I-frame, `0x01`/`0x29` = P-frame (`0x28`/`0x29` hanya firmware v32+), `0x1A` = audio, `0x5B` dilewati. Frame dirakit dari fragment header 12 byte berawalan `0x7F` + header dalam 16 byte, lalu payload dipangkas ke start code Annex-B.
- Snapshot/MJPEG memakai `ffmpeg` dari PATH jika terdeteksi sekali saat startup, jika tidak fallback ke H264Sharp; tidak ada opsi konfigurasi path. Pakai `--debug` dan cari baris `[SNAP] decoder=...` untuk memastikan jalur yang aktif.
- Opcode siren `0xb9` hanya terverifikasi di device version 32 / model `HsXMQQFC` lewat cloud relay. `SirenOn` mengulang SIREN_ON tiap 500 ms dengan `sirenGeneration` guard — jangan hilangkan guard saat mengubah kode siren.
