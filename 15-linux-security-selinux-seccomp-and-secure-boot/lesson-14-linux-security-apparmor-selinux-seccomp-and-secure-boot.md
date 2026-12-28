# Lesson 14: Linux Security Modules (AppArmor/SELinux), Capabilities, seccomp-bpf ও Secure Boot (TPM) — রুট অ্যাক্সেস পেলেও হ্যাকারকে থামানোর কার্নেল দুর্গ

> **Part 13: Operating Systems (Expanded Long-Form Edition)**
> **Level:** Zero Level থেকে Production Linux Kernel Hardening & Defense-in-Depth
> **Prerequisites:** [Lesson 13 — Linux Kernel Modules, Device Drivers ও Hardware Interrupts](../14-linux-kernel-modules-device-drivers-and-syscalls/lesson-13-linux-kernel-modules-device-drivers-and-hardware-interrupts.md)
> **Audio Script:** [lesson-14-audio-script.txt](lesson-14-audio-script.txt)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myths)

ভাবো তো, তোমার Linux VPS-এ একটা ওয়েব সার্ভার (যেমন Nginx) চলছে। হঠাৎ সেই ওয়েব সার্ভারের কোডে একটা অজানা বাগ (Zero-Day Vulnerability) বের হলো, আর একজন হ্যাকার রিমোট থেকে ওই প্রসেসের নিয়ন্ত্রণ নিয়ে নিল! সাধারণ অবস্থায় যদি সেই প্রসেস `root` হিসেবে চলে, তবে হ্যাকার পুরো সার্ভার, ডাটাবেস, পাসওয়ার্ড—সবকিছু লুট করে নিয়ে যাবে। কিন্তু আধুনিক Linux এবং Android-এ এমন একটি অদৃশ্য **কার্নেল দুর্গ (Kernel Fortress)** আছে যে, হ্যাকার ওই ওয়েব সার্ভার হ্যাক করলেও সে `/etc/shadow` পড়তে পারবে না, নতুন শেল (`bash`) চালু করতে পারবে না, এমনকি রিবুট করে গোপন ভাইরাস (Bootkit) ঢোকাতেও পারবে না!

এই অদৃশ্য দুর্গের চারটি প্রধান দেয়াল হলো: **Linux Capabilities**, **Mandatory Access Control (AppArmor / SELinux)**, **seccomp-bpf Sandboxing**, এবং **UEFI Secure Boot + TPM 2.0**।

### প্রচলিত ৩টি ভুল ধারণা (Common Myths):
1. **ভুল ধারণা ১:** *"`chmod` আর ফায়ারওয়াল (UFW) দিয়ে দিলেই Linux সার্ভার ১০০% নিরাপদ।"*
   - **সত্য:** `chmod` হলো **DAC (Discretionary Access Control)**—অর্থাৎ ফাইলের মালিক বা `root` চাইলে সব নিয়ম ভাঙতে পারে। কিন্তু **AppArmor/SELinux** হলো **MAC (Mandatory Access Control)**—যেখানে কার্নেল নিজেই `root` প্রসেসকেও বেঁধে রাখতে পারে যেন ওয়েব সার্ভার শুধু `/var/www` ছাড়া অন্য কোনো ফোল্ডারে হাতই দিতে না পারে!
2. **ভুল ধারণা ২:** *"পোর্ট ৮০ বা ৪৪৩-এ ওয়েব সার্ভার চালাতে হলে প্রোগ্রামকে অবশ্যই পুরো `root` ক্ষমতা দিতে হবে।"*
   - **সত্য:** পুরো `root` দেওয়ার কোনো দরকার নেই! Linux-এ **Capabilities** ব্যবহার করে একটি সাধারণ প্রোগ্রামকে শুধু `CAP_NET_BIND_SERVICE` (পোর্ট < ১০২৪ বাঁধার ক্ষমতা) দেওয়া যায়—বাকি ৪০টি রুট ক্ষমতার একটিও সে পাবে না।
3. **ভুল ধারণা ৩:** *"SELinux বা AppArmor খুব ঝামেলার জিনিস, তাই সার্ভারের শুরুতেই `setenforce 0` দিয়ে বন্ধ করে দেওয়া ভালো।"*
   - **সত্য:** এটি ঘরের তালা খুলে চাবি দরজায় ঝুলিয়ে রাখার মতো! Android-এর প্রতিটি অ্যাপ আজ নিরাপদ কারণ তার পেছনে **SELinux Enforcing Mode** আর **seccomp** ২৪/৭ কাজ করছে।

---

## ২. একদম সহজ গল্প ও মেন্টর রিড-অ্যালাউড (ELI5 Story & Mentor Script)

মনে করো, তুমি একটা বিশাল **রাষ্ট্রীয় ব্যাংকের ভল্ট** পাহারা দিচ্ছ। এখানে নিরাপত্তা শুধু একটা তালা দিয়ে হয় না—এখানে আছে ৪ স্তরের দুর্গ:

1. **চাবির গোছা ভেঙে আলাদা চাবি দেওয়া (Linux Capabilities):** আগে দারোয়ানের কাছে ব্যাংকের **মাস্টার চাবি (`root`)** থাকত—সে গেটও খুলতে পারত, আবার ভল্টও খুলতে পারত! এখন আমরা মাস্টার চাবি ভেঙে ৪১টা আলাদা ছোট চাবি বানিয়েছি। দারোয়ান শুধু "মেইন গেটের চাবি" (`CAP_NET_BIND_SERVICE`) পাবে, ভল্টের চাবি নয়।
2. **কঠোর নিয়মবই (MAC — AppArmor / SELinux):** ব্যাংকের ক্যাশিয়ার যদি ভুলে বা চাপে পড়ে নিজের পাসওয়ার্ড হ্যাকারকে দিয়েও দেয়, তবুও নিয়মবইতে (Policy) লেখা আছে: *"ক্যাশিয়ার শুধু ক্যাশ-কাউন্টারে ঢুকতে পারবে, সার্ভার রুমে পা রাখলেই অ্যালার্ম বাজবে এবং দরজা লক হয়ে যাবে!"*
3. **কাজের তালিকা ছাঁকনি (seccomp-bpf):** কেরানিকে বলে দেওয়া হয়েছে—সে শুধু কলম দিয়ে সই করতে (`read`, `write`) পারবে। সে যদি হঠাৎ হাতুড়ি (`execve` বা `ptrace`) চাইতে যায়, কার্নেল সাথে সাথে ওই প্রসেসটিকে থামিয়ে দেবে (`SIGKILL`)!
4. **সকালে ব্যাংকের সিলগালা যাচাই (Secure Boot & TPM):** প্রতিদিন সকালে ব্যাংক খোলার আগে হার্ডওয়্যার চিপ (**TPM 2.0**) মিলিয়ে দেখে—রাতের অন্ধকারে কেউ দেয়ালের ইট খুলে নকল দরজা (Bootkit/Rootkit) বসিয়েছে কি না। ডিজিটাল সিগনেচার না মিললে কম্পিউটার চালু (Boot) হতেই দেবে না!

> **মেন্টর রিড-অ্যালাউড:** *"প্রিয় শিক্ষার্থী, দুর্বল ইঞ্জিনিয়াররা ভাবে 'আমার কোডে কোনো বাগ থাকবে না'। কিন্তু মাস্টার সিস্টেম আর্কিটেক্টরা ধরেই নেন যে একদিন না একদিন কোনো বাগ পাওয়া যাবে—একে বলে Assume Breach! তাই তারা Linux Kernel-এর ভেতরেই এতগুলো স্তরের দেয়াল (Defense-in-Depth) তৈরি করে রাখেন যেন একটি দেয়াল ভাঙলেও শত্রু এক ইঞ্চিও ভেতরে এগোতে না পারে।"*

---

## ৩. ফার্স্ট প্রিন্সিপলস ব্রেকডাউন ও আর্কিটেকচার (First Principles Breakdown)

একটি Linux সিস্টেম যখন চালু হয় এবং কোনো অ্যাপ্লিকেশন একটি System Call (যেমন ফাইল খোলা বা নেটওয়ার্ক কানেকশন) করে, তখন কার্নেল নিচের ধাপে ধাপে নিরাপত্তা যাচাই করে:

1. **Hardware Root of Trust (UEFI Secure Boot + TPM 2.0):**
   - প্রতিটি ধাপ পরের ধাপের **Cryptographic Signature (SHA-256 + RSA/ECDSA)** যাচাই করে: `UEFI Firmware` $\rightarrow$ `SHIM / GRUB Bootloader` $\rightarrow$ `Linux Kernel (vmlinuz)` $\rightarrow$ `Signed Kernel Modules`।
   - **TPM 2.0 (Trusted Platform Module)**-এর **PCR (Platform Configuration Registers)**-এ প্রতিটি ধাপের হ্যাশ রেকর্ড হয় (**Measured Boot**)। যদি কেউ কার্নেল বদলায়, PCR মান বদলে যায় এবং ডিস্ক এনক্রিপশন চাবি (LUKS) আনলক হয় না!
2. **Principle of Least Privilege (Linux Capabilities):**
   - ঐতিহ্যবাহী Unix-এ শুধু দুটি ধরন ছিল: `UID 0 (root)` = সর্বশক্তিমান, আর `UID > 0` = সাধারণ ইউজার।
   - আধুনিক Linux `root`-এর ক্ষমতাকে ৪০+ ক্ষুদ্র ভাগে ভাগ করেছে—যেমন `CAP_NET_BIND_SERVICE` (পোর্ট < ১০২৪), `CAP_NET_RAW` (`ping`), `CAP_SYS_TIME` (ঘড়ি বদলানো), `CAP_SYS_ADMIN` (মাউন্ট/নেমস্পেস)।
3. **System Call Filtering (`seccomp-bpf`):**
   - Linux-এ প্রায় ৩৫০–৪৫০টি System Call আছে, অথচ একটি সাধারণ ওয়েব অ্যাপ বা ইমেজ প্রসেসরের লাগে মাত্র ২০–৪০টি!
   - `seccomp-bpf` (Secure Computing Mode with Berkeley Packet Filter) কার্নেল লেভেলেই অপ্রয়োজনীয় সব Syscall ব্লক করে দেয়। Docker কন্টেইনার ডিফল্টভাবেই ৪০+ বিপজ্জনক Syscall (যেমন `reboot`, `mount`, `kexec_load`) ব্লক করে রাখে।
4. **Linux Security Modules (LSM — AppArmor বনাম SELinux):**
   - **AppArmor (Ubuntu/Debian ডিফল্ট):** ফাইল-পাথ ভিত্তিক (Path-based), প্রোফাইল লেখা ও বোঝা সহজ (যেমন `/usr/sbin/nginx` শুধু `/var/www/**` পড়তে পারবে)।
   - **SELinux (RHEL/Fedora/Android ডিফল্ট):** লেবেল ভিত্তিক (Inode/Label-based — যেমন `httpd_t` ডোমেইন শুধু `httpd_sys_content_t` লেবেলযুক্ত ফাইল পড়বে)। ফাইল রিনেম বা হার্ডলিংক করলেও লেবেল বদলায় না, তাই এটি আরও সূক্ষ্ম ও কঠোর।

```mermaid
flowchart TD
    A["Power ON: UEFI Secure Boot + TPM 2.0"] -->|"Verify Signature"| B["Signed Bootloader -> Signed Linux Kernel"]
    B --> C["User-Space Process invokes System Call (e.g. open / execve)"]
    C --> D["Layer 1: seccomp-bpf Filter"]
    D -->|"Blocked Syscall"| X1["KILL Process / Return EPERM"]
    D -->|"Allowed Syscall"| E["Layer 2: DAC Check (chmod / UID / GID) + Capabilities"]
    E -->|"No Permission"| X2["Access Denied (EACCES)"]
    E -->|"Passed"| F["Layer 3: LSM Hook (AppArmor / SELinux Policy)"]
    F -->|"Policy Violation"| X3["Audit Log + Deny (Even for Root!)"]
    F -->|"Allowed"| G["Kernel Executes Hardware/FS Operation Safely"]
```

---

## ৪. গভীর কমান্ড, কোড ও ইঞ্জিনিয়ারিং স্তর (Deep Commands, Hardening & Code)

### ৪.১ Linux-এ Capabilities, AppArmor/SELinux ও systemd Sandboxing পরীক্ষা

```bash
# ১. কোনো বাইনারিতে কী Linux Capability দেওয়া আছে দেখা
getcap /usr/bin/ping
# আউটপুট উদাহরণ: /usr/bin/ping cap_net_raw=ep

# ২. Python-কে root না বানিয়েই শুধু পোর্ট ৮০/৪৪৩ বাইন্ড করার ক্ষমতা দেওয়া
sudo setcap 'cap_net_bind_service=+ep' /usr/bin/python3.12

# ৩. বর্তমান সিস্টেমে AppArmor স্ট্যাটাস চেক (Ubuntu/Debian)
sudo aa-status

# ৪. বর্তমান সিস্টেমে SELinux স্ট্যাটাস চেক (RHEL/Fedora)
sestatus

# ৫. একটি systemd সার্ভিস কতটা নিরাপদ (Exposure Score 0.0=Best, 10.0=Worst)
systemd-analyze security ssh.service
```

### ৪.২ Production-Grade `systemd` Service Sandboxing (নিজের VPS অ্যাপের জন্য)
তুমি যখন Ubuntu VPS-এ কোনো Python/Node.js বট বা AI এজেন্ট চালাও, তখন তার `.service` ফাইলে মাত্র কয়েক লাইন যোগ করলেই সেটি `Capabilities` + `seccomp` + `Namespaces` দিয়ে দুর্গে পরিণত হয়:

```ini
[Unit]
Description=Hardened Polymath Web API
After=network.target

[Service]
User=appuser
Group=appuser
ExecStart=/usr/bin/python3 /opt/polymath/server.py

# ১. কোনোভাবেই নতুন প্রিভিলেজ (setuid/sudo) নিতে পারবে না
NoNewPrivileges=true

# ২. সব Linux Capabilities ফেলে দাও, শুধু পোর্ট বাইন্ডের অনুমতি রাখো
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

# ৩. পুরো ফাইলসিস্টেম Read-Only, শুধু লগ ফোল্ডারে লিখতে পারবে
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/polymath

# ৪. seccomp-bpf দিয়ে বিপজ্জনক সিস্টেম কল ব্লক করো
SystemCallArchitectures=native
SystemCallFilter=@system-service
SystemCallFilter=~@privileged @resources @mount @reboot

[Install]
WantedBy=multi-user.target
```

### ৪.৩ তুলনামূলক বিশ্লেষণ (Comparison Table)

| নিরাপত্তা স্তর | কী নিয়ন্ত্রণ করে? | মূল শক্তি | সীমাবদ্ধতা / সতর্কতা |
| :--- | :--- | :--- | :--- |
| **DAC (`chmod` / `chown`)** | ইউজার/গ্রুপ ফাইল পারমিশন | সহজ, সব Unix/Linux-এ আছে | `root` সবকিছু বাইপাস করতে পারে |
| **Linux Capabilities** | `root`-এর ৪১টি ক্ষুদ্র ক্ষমতা | পুরো রুট ছাড়াই নির্দিষ্ট কাজ (যেমন পোর্ট ৮০) | `CAP_SYS_ADMIN` প্রায় পুরো রুটের সমান বিপজ্জনক |
| **seccomp-bpf** | কোন System Call ডাকা যাবে | কার্নেল অ্যাটাক সারফেস ৯০%+ কমিয়ে দেয় | ভুল ফিল্টারে বৈধ অ্যাপ `SIGSYS` হয়ে ক্র্যাশ করতে পারে |
| **AppArmor / SELinux (MAC)** | প্রসেস কোন ফাইল/সকেট ছুঁতে পারবে | `root` হ্যাক হলেও ক্ষতি আটকায় | পলিসি ভুল হলে বৈধ সার্ভিস ব্লক হয় (আগে `Complain/Permissive` মোডে টেস্ট করতে হয়) |
| **Secure Boot + TPM 2.0** | বুট চেইনের হার্ডওয়্যার অখণ্ডতা | OS চালুর আগেই Rootkit/Bootkit ঠেকায় | কাস্টম কার্নেল মডিউল চালালে নিজের MOK কী দিয়ে সাইন করতে হয় |

### ৪.৪ Edge Cases & Failure Modes (ব্যর্থতার ঝুঁকি ও সমাধান)
1. **পলিসি চালু করতে গিয়ে নিজের সার্ভিস বন্ধ হয়ে যাওয়া:** সরাসরি `Enforcing` মোডে নতুন AppArmor/SELinux পলিসি দিলে প্রোডাকশন অ্যাপ ভেঙে যেতে পারে। **সমাধান:** প্রথমে সবসময় `Complain` (AppArmor) বা `Permissive` (SELinux) মোডে চালিয়ে `/var/log/audit/audit.log` দেখে সব বৈধ অ্যাকশন অনুমোদন করো, তারপর `Enforcing` চালু করো।
2. **Container Breakout via `CAP_SYS_ADMIN` বা `--privileged`:** Docker-এ `--privileged` ফ্ল্যাগ দিয়ে কন্টেইনার চালালে `seccomp`, `AppArmor`, আর `Capabilities`—তিনটি দেয়ালই ভেঙে পড়ে! **সমাধান:** কখনোই প্রোডাকশনে `--privileged` ব্যবহার করবে না; শুধু নির্দিষ্ট প্রয়োজনীয় Capability (`--cap-drop=ALL --cap-add=NET_BIND_SERVICE`) দাও।
3. **Kernel Zero-Day (Dirty Pipe / Dirty COW):** যদি কার্নেলের ভেতরেই মেমোরি বাগ থাকে, তবে কোনো অজানা Syscall দিয়ে প্রিভিলেজ বাড়ানো সম্ভব। **সমাধান:** নিয়মিত কার্নেল সিকিউরিটি আপডেট (`unattended-upgrades`) + `seccomp-bpf` দিয়ে অপ্রয়োজনীয় Syscall (যেমন `io_uring`, `userfaultfd`, `bpf`) আনট্রাস্টেড প্রসেসের জন্য বন্ধ রাখা।

---

## ৫. গেম থিওরি ও বাস্তব দুনিয়ার লেন্স (Game Theory & World Lens)

| বাস্তব সমস্যা | গেম থিওরি ধারণা | বাস্তব কৌশল ও সমাধান |
| :--- | :--- | :--- |
| **হ্যাকার বনাম সিস্টেম ডিফেন্ডার** | **Asymmetric Cost & Defense-in-Depth** | হ্যাকারকে ঢুকতে হলে মাত্র ১টি দুর্বলতা পেলেই চলে, কিন্তু ডিফেন্ডারকে সব দরজা পাহারা দিতে হয়। `Capabilities + seccomp + MAC` ব্যবহার করলে হ্যাকারকে ১টি নয়, একসাথে ৩–৪টি আলাদা স্তর ভাঙতে হয়—ফলে আক্রমণের খরচ আকাশছোঁয়া হয়ে যায়। |
| **সার্ভার অ্যাডমিনের শর্টকাট প্রবণতা** | **Short-Term Convenience vs Catastrophic Tail Risk** | `setenforce 0` বা `chmod 777` দিলে আজ ৫ মিনিট সময় বাঁচে, কিন্তু কাল পুরো কোম্পানির ডেটাবেস লিক হতে পারে। সঠিক কৌশল হলো `systemd-analyze security` অটোমেশন দিয়ে নিরাপদ ডিফল্ট তৈরি করা। |
| **অবৈধ হার্ডওয়্যার/ফার্মওয়্যার বদল (Evil Maid Attack)** | **Commitment Device (Cryptographic Chain)** | TPM 2.0-এর PCR মেজারমেন্ট নিশ্চিত করে যে হার্ডওয়্যার বা বুটলোডারে সামান্য বদল এলেই ডিস্ক ডিক্রিপশন কী প্রকাশ পাবে না। |

---

## ৬. নৈতিকতা ও ধার্মিকতার নোঙর (Ethical & Moral Anchor)

ইসলামে অন্যের সম্পদ ও গোপন তথ্য রক্ষা করা বড় আমানত। তুমি যখন কোনো হাসপাতাল, স্কুল বা গ্রাহকের জন্য সার্ভার বা সফটওয়্যার তৈরি করো, তখন শুধু কাজ চালিয়ে দেওয়ার জন্য `root` দিয়ে সার্ভিস চালানো বা সিকিউরিটি বন্ধ করে রাখা মানে হলো *আমানতের প্রতি গাফিলতি*।
- **নৈতিক প্রকৌশল নীতি:** **Principle of Least Privilege** (ন্যূনতম প্রয়োজনীয় ক্ষমতা দেওয়া) শুধু কম্পিউটার বিজ্ঞানের নিয়ম নয়, এটি ন্যায়বিচার ও দায়িত্বশীলতারও নীতি। আর কখনোই এই জ্ঞান কারও অনুমতি ছাড়া কোনো সিস্টেমে আক্রমণ করার কাজে ব্যবহার করা যাবে না—সবসময় প্রতিরক্ষা ও অনুমোদিত অডিটের (Authorized Security Auditing) কাজে লাগাতে হবে।

---

## ৭. আল্ট্রা-ক্রিয়েটিভিটি ও ক্রস-ডোমেইন সিন্থেসিস (Cross-Domain Synthesis)

- **Biology (মানবদেহের ইমিউন সিস্টেম) + Linux Kernel:** মানুষের ত্বক হলো প্রথম দেয়াল (`Firewall`), শ্বেত রক্তকণিকা হলো `AppArmor/SELinux`, আর কোষের অ্যাপোপটোসিস (সংক্রমিত কোষ নিজেই ধ্বংস হওয়া) হলো `seccomp-bpf`-এর `SECCOMP_RET_KILL_PROCESS`!
- **Embedded (ESP Secure Boot) + Linux (UEFI/TPM):** Part-07-এ আমরা ESP-এর **Secure Boot & Flash Encryption** শিখেছিলাম। Linux সার্ভার বা ল্যাপটপের **UEFI Secure Boot + TPM 2.0** ঠিক একই ক্রিপ্টোগ্রাফিক চেইন অব ট্রাস্টের বৃহৎ সংস্করণ!
- **Cybersecurity (Autonomous Red Teaming) + OS Hardening:** কোনো সিকিউরিটি অডিট প্ল্যাটফর্ম বা AI এজেন্ট যখন Linux VPS-এ আনট্রাস্টেড কোড বা স্ক্যানার চালায়, তখন সেই এজেন্টকে অবশ্যই `NoNewPrivileges=true`, ড্রপড `Capabilities`, এবং কঠোর `seccomp` স্যান্ডবক্সের ভেতর চালাতে হয় যেন কোনো ম্যালিশিয়াস টার্গেট উল্টো অডিট সার্ভার দখল করতে না পারে!

---

## ৮. শূন্য থেকে তৈরি করার চ্যালেঞ্জ (Build-from-Scratch Challenge)

### ৳০ হোম এক্সপেরিমেন্ট (Zero-Cost Experiment: "কাগজে নিজের ডিজিটাল লাইফের Least-Privilege Audit")
কোনো Linux সার্ভার ছাড়াই আজই **০ টাকায়** তোমার স্মার্টফোন বা পিসিতে এটি করে দেখো:
1. তোমার ফোনের **Settings -> Apps -> Permissions** (যেমন Camera, Microphone, Location, Files) ওপেন করো।
2. যেকোনো ৫টি অ্যাপ বেছে নাও (যেমন একটি টর্চলাইট, ক্যালকুলেটর বা এডিটিং অ্যাপ) এবং খাতায় ২টি কলাম লেখো: **"কাজের জন্য আসলেই যে পারমিশন দরকার"** বনাম **"বর্তমানে যে পারমিশন দেওয়া আছে"**।
3. দেখবে অনেক অ্যাপ অপ্রয়োজনে লোকেশন বা মাইক্রোফোন অ্যাক্সেস নিয়ে বসে আছে! অপ্রয়োজনীয় সব পারমিশন বন্ধ (Revoke) করে দাও। তুমি এইমাত্র তোমার ফোনে Android-এর **Capability & MAC Principle of Least Privilege** হাতে-কলমে প্রয়োগ করলে!

### Linux টার্মিনাল চ্যালেঞ্জ (যাদের Ubuntu/WSL আছে)
টার্মিনালে `systemd-analyze security` চালিয়ে দেখো তোমার সিস্টেমের কোন সার্ভিসের Exposure Score সবচেয়ে বেশি (Unsafe) আর কোনটির সবচেয়ে কম (OK/Safe)। এরপর নিজের একটি ছোট Python স্ক্রিপ্টের জন্য ওপরের `systemd` হার্ডেনিং ফাইলটি লিখে স্কোর `9.0` থেকে `2.0`-এর নিচে নামিয়ে আনো!

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. DAC (`chmod`) এবং MAC (`AppArmor/SELinux`)-এর মধ্যে প্রধান পার্থক্য কী? `root` হ্যাক হলে কোনটি তোমাকে বাঁচাতে পারে?
2. একটি ওয়েব সার্ভারকে পোর্ট ৮০ ব্যবহার করতে দিতে হলে পুরো `root` দেওয়ার বদলে কোন নির্দিষ্ট Linux Capability দেওয়া উচিত?
3. `seccomp-bpf` কীভাবে একটি কম্প্রোমাইজড প্রসেসকে নতুন শেল (`execve`) চালু করা থেকে আটকায়?
4. UEFI Secure Boot এবং TPM 2.0 (Measured Boot) কীভাবে কম্পিউটার চালুর আগেই Bootkit/Rootkit শনাক্ত করে?
5. নতুন AppArmor বা SELinux পলিসি প্রোডাকশন সার্ভারে চালু করার আগে কেন `Complain` বা `Permissive` মোডে পরীক্ষা করা জরুরি?

---

## ১০. মাস্টারি চেকলিস্ট (Mastery Checklist)

- [ ] DAC বনাম MAC (AppArmor/SELinux)-এর মূল পার্থক্য পরিষ্কারভাবে বুঝেছি।
- [ ] Linux Capabilities দিয়ে `root`-এর ক্ষমতা ভাগ করার নীতি ও `setcap`/`getcap` ব্যবহার জানি।
- [ ] `seccomp-bpf` কীভাবে Syscall ফিল্টার করে অ্যাটাক সারফেস কমায় তা বুঝেছি।
- [ ] UEFI Secure Boot এবং TPM 2.0-এর Chain of Trust ব্যাখ্যা করতে পারি।
- [ ] ৳০ ফোনের অ্যাপ পারমিশন Least-Privilege অডিট (অথবা `systemd-analyze security`) নিজে সম্পন্ন করেছি।

---

## নেভিগেশন (Navigation)

| পূর্ববর্তী অধ্যায় | মূল তালিকা | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 13: Kernel Modules, Device Drivers ও Interrupts](../14-linux-kernel-modules-device-drivers-and-syscalls/lesson-13-linux-kernel-modules-device-drivers-and-hardware-interrupts.md) | [Part 13 Home](../README.md) | শীঘ্রই আসছে (Lesson 15) |
