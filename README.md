# 🔍 Digital Forensics & Incident Response (DFIR) Toolkit

Windows, macOS va Linux uchun **real, ishlaydigan, ochiq kodli** raqamli kriminalistika (digital forensics) va insident tahlili (incident response) vositalarining tartiblangan ro'yxati.

> ⚠️ **Eslatma:** Bu vositalar faqat qonuniy maqsadlarda — o'z tizimingizni tekshirish, insidentlarni tahlil qilish, ta'lim va ruxsat etilgan sud-ekspertiza ishlari uchun ishlatilishi kerak.

---

## 📂 1. Disk va Fayl Tizimi Forensics

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Autopsy** | Win / macOS / Linux | The Sleuth Kit asosidagi grafik forensics platformasi. | https://github.com/sleuthkit/autopsy |
| **The Sleuth Kit (TSK)** | Win / macOS / Linux | Disk va fayl tizimini tahlil qiluvchi komand-qator vositalari. | https://github.com/sleuthkit/sleuthkit |
| **dcfldd** | Linux | Forensic disk imaging (xeshlash bilan). | https://github.com/resurrecting-open-source-projects/dcfldd |

## 🧠 2. Xotira (RAM) Forensics

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Volatility 3** | Win / macOS / Linux | Eng mashhur RAM tahlil freymvorki. | https://github.com/volatilityfoundation/volatility3 |
| **MemProcFS** | Win / Linux | RAM obrazini fayl tizimi sifatida ko'rsatadi. | https://github.com/ufrisk/MemProcFS |
| **AVML** | Linux | Microsoft'ning Linux RAM yig'uvchisi. | https://github.com/microsoft/avml |

## 🌐 3. Tarmoq Forensics

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Wireshark** | Win / macOS / Linux | Tarmoq paketlarini tahlil qilish standarti. | https://github.com/wireshark/wireshark |
| **Zeek** | macOS / Linux | Tarmoq trafigini monitoring va tahlil freymvorki. | https://github.com/zeek/zeek |
| **Arkime** | Linux | Katta hajmli PCAP yig'ish va indekslash. | https://github.com/arkime/arkime |

## 🪟 4. Windows Artefaktlari

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Hayabusa** | Win / macOS / Linux | Windows event loglardan tez tahdid topish. | https://github.com/Yamato-Security/hayabusa |
| **Chainsaw** | Win / macOS / Linux | Event log va MFT'dan tez qidiruv. | https://github.com/WithSecureLabs/chainsaw |
| **RegRipper** | Win / Linux | Windows Registry'dan artefakt chiqarish. | https://github.com/keydet89/RegRipper3.0 |
| **python-evtx** | Multi | Windows .evtx loglarini parsing qilish. | https://github.com/williballenthin/python-evtx |

## 🍎 5. macOS Forensics

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Aftermath** | macOS | Jamf'ning macOS insident tahlil vositasi. | https://github.com/jamf/aftermath |
| **macos-UnifiedLogs** | macOS / Linux | macOS Unified Logging tizimini parsing. | https://github.com/mandiant/macos-UnifiedLogs |

## 📱 6. Mobil Forensics

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **MVT** | macOS / Linux | iOS/Android'da spyware izlarini topish. | https://github.com/mvt-project/mvt |
| **iLEAPP** | Multi | iOS loglari va artefaktlarini tahlil. | https://github.com/abrignoni/iLEAPP |
| **ALEAPP** | Multi | Android loglari va artefaktlarini tahlil. | https://github.com/abrignoni/ALEAPP |

## ⏱️ 7. Timeline va Triage

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **Velociraptor** | Win / macOS / Linux | Keng miqyosli endpoint monitoring va yig'ish. | https://github.com/Velocidex/velociraptor |
| **Plaso (log2timeline)** | macOS / Linux | "Super timeline" yaratish. | https://github.com/log2timeline/plaso |
| **Timesketch** | Linux | Timeline'larni jamoaviy tahlil qilish. | https://github.com/google/timesketch |
| **UAC** | macOS / Linux | Unix-like Artifacts Collector — tezkor triage. | https://github.com/tclahr/uac |
| **CyLR** | Win / macOS / Linux | Tez va yengil artefakt yig'uvchi. | https://github.com/orlikoski/CyLR |

## 🦠 8. Malware va Fayl Tahlili

| Vosita | Platforma | Tavsif | Havola |
|--------|-----------|--------|--------|
| **YARA** | Multi | Malware'ni patternlar bo'yicha aniqlash standarti. | https://github.com/VirusTotal/yara |
| **CyberChef** | Multi | "Kiber Shveytsariya pichog'i" — kodlash, tahlil. | https://github.com/gchq/CyberChef |
| **capa** | Win / macOS / Linux | Dasturning imkoniyatlarini aniqlash. | https://github.com/mandiant/capa |

## 🛠️ 9. DFIR Distributivlari

- **SIFT Workstation** (SANS) — Ubuntu asosidagi forensics muhiti
- **CAINE** — Italiya DFIR distributivi — https://www.caine-live.net/
- **Tsurugi Linux** — DFIR va OSINT uchun

---

## 📚 Qo'shimcha manbalar

- **Awesome Forensics** — https://github.com/cugu/awesome-forensics
- **Awesome Incident Response** — https://github.com/meirwah/awesome-incident-response

---

*Ushbu ro'yxat ta'limiy va kasbiy foydalanish uchun tuzilgan.*
