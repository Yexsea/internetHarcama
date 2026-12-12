# 📡 İnternet Harcama 3

[🇬🇧 English](#-english) · [🇹🇷 Türkçe](#-türkçe)

[![Build](https://github.com/Yexsea/internetHarcama/actions/workflows/build.yml/badge.svg)](https://github.com/Yexsea/internetHarcama/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET Framework 4.8](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ETW](https://img.shields.io/badge/ETW-TraceEvent-0078D6?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

https://github.com/user-attachments/assets/6401913b-f1dd-450f-af7c-4363478790a7

---

## 🇬🇧 English

**A live per-process network monitor for Windows, with a data-limit guard.**

See which programs are using your internet right now, how fast, and how much data each one has used. When a program goes over the limit, the tool asks whether to shut it down. It reads traffic straight from the Windows kernel through **ETW (Event Tracing for Windows)**, so it needs no packet-capture driver and adds almost no overhead.

### What you see

The console refreshes every second and lists the 20 processes that have used the most data:

| Column | Meaning |
|---|---|
| **PID** | Process ID |
| **Süreç Adı** | Process name |
| **İndirme** | Current download speed (B/s, KB/s, MB/s) |
| **Yükleme** | Current upload speed |
| **Toplam** | Total data used since the monitor started |
| **Durum** | `Aktif` (running), `Aktif (İzinli)` (over the limit but allowed by you), `[KAPATILDI]` (shut down) |

The interface text is in Turkish.

### Highlights

- **Kernel-level accuracy.** TCP and UDP send/receive events come from the kernel's `NetworkTCPIP` provider, attributed to the process that made them.
- **Data-limit guard.** When a process passes **25 MB**, an always-on-top dialog asks whether to end it. *Yes* ends the process; *No* marks it as allowed so you're not asked again.
- **Safety rails.** System-critical processes (`svchost`, `csrss`, `lsass`, `winlogon`, `explorer`, `dwm` and others) and the monitor itself are never offered for shutdown.
- **No frozen console.** Windows pauses a console app when you click inside its window ("QuickEdit" mode). Version 3 turns that off at startup, so the live view never stalls.
- **One-click start.** The app checks its own rights and relaunches itself through UAC if it isn't running as administrator, which kernel tracing requires.
- **ClickOnce publishing** for easy installation on other machines.

### How it works

```mermaid
flowchart LR
    K[Windows kernel<br/>NetworkTCPIP provider] -->|TCP / UDP send & receive| E[ETW session<br/>TraceEvent library]
    E -->|bytes per PID| C[(Thread-safe counters<br/>ConcurrentDictionary + Interlocked)]
    C -->|every second| U[Console table<br/>speed = difference since last second]
    U -->|total > 25 MB| G{Limit dialog}
    G -->|Yes| X[End process]
    G -->|No| A[Remember as allowed]
```

1. **Elevation.** Kernel ETW sessions need administrator rights. The program checks its own token and, if needed, restarts itself with the `runas` verb so Windows shows the UAC prompt.
2. **Tracing.** A background task opens a `TraceEventSession`, enables the kernel network provider and adds every packet's size to a per-process counter.
3. **Thread-safe counting.** The ETW callback thread and the UI thread share data through `ConcurrentDictionary` and `Interlocked.Add`, so the hot path needs no locks.
4. **Speeds.** Once a second the UI loop compares each counter with its previous value; the difference is the speed for that second.
5. **Flicker-free drawing.** The table is redrawn in place with `Console.SetCursorPosition` instead of clearing the screen, and process names are cached per PID.
6. **The guard.** Processes over the limit are checked against the critical list, then a native Win32 `MessageBox` (called through P/Invoke) asks the user on a separate task, so the live view keeps updating while the dialog is open. Separate sets track processes that were shut down, are waiting for an answer, or were allowed, which prevents duplicate dialogs.

### Build & run

Requirements: Windows 10/11, Visual Studio 2022 with the *.NET desktop development* workload, .NET Framework 4.8.

1. Clone the repository and open `internetHarcama3.sln`.
2. Build once; Visual Studio restores the NuGet packages (TraceEvent and its dependencies) automatically.
3. Run. Accept the UAC prompt; the monitor opens in a new console window.

> ClickOnce manifest signing is disabled by default so fresh clones build out of the box without requiring a `.pfx` certificate. If you want to publish a signed ClickOnce installer, open **Project Properties → Signing**, tick *Sign the ClickOnce manifests*, and create or select your own certificate.

### Version history

- **v3** (this version): data-limit guard with shutdown dialog, critical-process protection, status column, QuickEdit fix, ClickOnce publishing
- **Earlier version**: the live per-process monitor without the guard (see the commit history)

### Roadmap

- [ ] Make the limit configurable instead of a constant in the code
- [ ] Count IPv6 traffic as well
- [ ] End processes directly through the .NET `Process` API
- [ ] Export a session to CSV
- [ ] A small WPF window with live graphs

---

## 🇹🇷 Türkçe

**Windows için süreç (process) bazlı canlı ağ trafiği izleyicisi ve veri kotası koruyucusu.**

Bilgisayarınızda şu anda hangi uygulamaların internet kullandığını, anlık indirme/yükleme hızlarını ve toplam ne kadar veri tükettiklerini canlı olarak izleyin. Bir süreç belirlenen kotayı aştığında araç, uygulamayı kapatıp kapatmak istemediğinizi sorar. Ağ trafiğini doğrudan Windows çekirdeğinden **ETW (Event Tracing for Windows)** üzerinden okuduğu için harici paket yakalama sürücüsüne (WinPcap/Npcap vb.) ihtiyaç duymaz ve neredeyse sıfır sistem yükü oluşturur.

### Konsol Ekranı

Konsol tablosu her saniye yenilenir ve en çok veri kullanan ilk 20 süreci listeler:

| Sütun | Açıklama |
|---|---|
| **PID** | Süreç kimliği (Process ID) |
| **Süreç Adı** | Çalışan uygulamanın adı |
| **İndirme** | Anlık indirme hızı (B/s, KB/s, MB/s) |
| **Yükleme** | Anlık yükleme hızı |
| **Toplam** | İzleyici başlatıldığından beri harcanan toplam veri |
| **Durum** | `Aktif` (çalışıyor), `Aktif (İzinli)` (limiti aştı ancak izin verildi), `[KAPATILDI]` (sonlandırıldı) |

### Öne Çıkan Özellikler

- **Çekirdek düzeyinde doğruluk:** TCP ve UDP gönderme/alma olayları doğrudan Windows çekirdeğinin `NetworkTCPIP` sağlayıcısından alınır ve ilgili sürece (PID) eşlenir.
- **Veri limiti koruyucusu:** Bir süreç **25 MB** sınırını aştığında her zaman üstte kalan bir uyarı penceresi açılır. *Evet* seçilirse süreç sonlandırılır; *Hayır* seçilirse izinli olarak işaretlenir ve tekrar sorulmaz.
- **Kritik süreç koruması:** Sistem için hayati süreçler (`svchost`, `csrss`, `lsass`, `winlogon`, `explorer`, `dwm` vb.) ve izleyicinin kendisi hiçbir zaman kapatma listesine alınmaz.
- **Donmayan konsol:** Windows konsol pencerelerinde içine tıklandığında akışı durduran *QuickEdit* modu başlangıçta otomatik devre dışı bırakılır.
- **Otomatik yönetici yetkisi (UAC):** Çekirdek ETW oturumları yönetici izni gerektirdiğinden, uygulama yetkisini kontrol eder ve gerekirse UAC onayıyla kendini yönetici olarak yeniden başlatır.
- **ClickOnce dağıtımı:** Başka bilgisayarlara kolay kurulum için yayınlama yapılandırması içerir.

### Nasıl Çalışır?

1. **Yetki yükseltme:** Uygulama yönetici yetkisiyle çalışmıyorsa `runas` fiiliyle kendini yeniden başlatarak Windows UAC penceresini tetikler.
2. **ETW izleme:** Arka planda çalışan görev `TraceEventSession` başlatır, çekirdek ağ sağlayıcısını etkinleştirir ve her paketin boyutunu süreç bazlı sayaca ekler.
3. **İş parçacığı güvenli sayaçlar:** ETW geri çağırma iş parçacığı ile arayüz döngüsü verileri `ConcurrentDictionary` ve `Interlocked.Add` üzerinden kilit (lock) kullanmadan paylaşır.
4. **Hız hesaplama:** Her saniye sayaçların önceki değerleriyle farkı alınarak anlık hız hesaplanır.
5. **Titreşimsiz çizim:** Ekranı tamamen temizlemek yerine `Console.SetCursorPosition` ile tablo yerinde güncellenir; süreç adları PID bazında önbelleğe alınır.
6. **Kota kontrolü:** Limiti aşan ve kritik listede olmayan süreçler için ayrı bir görev üzerinde Win32 `MessageBox` (P/Invoke) açılır; böylece kullanıcı yanıt verirken arkadaki canlı tablo akmaya devam eder.

### Derleme ve Çalıştırma

Gereksinimler: Windows 10/11, *.NET masaüstü geliştirme* iş yükü kurulu Visual Studio 2022, .NET Framework 4.8.

1. Depoyu klonlayın ve `internetHarcama3.sln` dosyasını açın.
2. Projeyi derleyin; Visual Studio gerekli NuGet paketlerini (`TraceEvent` ve bağımlılıkları) otomatik olarak geri yükler.
3. Uygulamayı çalıştırın ve UAC yönetici iznini onaylayın.

> Taze klonlamalarda `.pfx` sertifika hatası alınmaması için ClickOnce manifest imzalama varsayılan olarak kapalıdır. İmzalı ClickOnce kurulum paketi yayınlamak isterseniz **Proje Özellikleri → İmzalama (Signing)** sekmesinden yeni bir test sertifikası oluşturabilirsiniz.

### Sürüm Geçmişi

- **v3** (mevcut sürüm): Kapatma onaylı veri kotası koruyucusu, kritik sistem süreci koruması, durum sütunu, QuickEdit düzeltmesi, ClickOnce yapılandırması
- **Önceki sürüm:** Kota koruyucusu olmadan süreç bazlı canlı ağ izleyicisi (commit geçmişinde görülebilir)

### Yol Haritası

- [ ] Veri limitini kod içi sabit yerine yapılandırılabilir hale getirmek
- [ ] IPv6 trafiğini de sayaca dahil etmek
- [ ] Süreç sonlandırmayı doğrudan .NET `Process` API üzerinden yapmak
- [ ] Oturum verilerini CSV olarak dışa aktarmak
- [ ] Canlı grafikler içeren hafif bir WPF arayüzü eklemek
