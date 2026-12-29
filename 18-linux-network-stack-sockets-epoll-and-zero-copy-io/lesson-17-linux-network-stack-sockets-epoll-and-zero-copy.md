# Lesson 17: Linux Network Stack, Sockets, `epoll` (C10K Problem) ও Zero-Copy (`sendfile`) — কীভাবে একটি মাত্র Linux সার্ভার একই সাথে ১০ লক্ষ কানেকশন সামলায়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি Linux Kernel-এর ভেতরে একটি নেটওয়ার্ক প্যাকেটের সম্পূর্ণ যাত্রা (NIC Ring Buffer → Socket), কীভাবে `epoll` $O(1)$ ইভেন্ট লুপ C10K/C1M সমস্যার সমাধান করেছে, এবং কীভাবে Zero-Copy (`sendfile`) দিয়ে CPU খরচ অর্ধেকের বেশি কমিয়ে বিশাল ট্রাফিক সামলানো হয় তা আয়ত্ত করবেন।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-13-Operating-Systems` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: Processes ও Threads](../08-concurrency-and-containers/lesson-07-processes-threads-deadlock-and-docker-containers.md), [Lesson 12: CPU Schedulers ও io_uring](../13-cpu-schedulers-io-uring-and-real-time-os/lesson-12-cpu-schedulers-io-uring-and-real-time-os.md), [Lesson 16: DMA ও IOMMU](../17-gpu-architecture-cuda-dma-and-heterogeneous-os/lesson-16-gpu-os-drivers-dma-iommu-and-memory-coherency.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-12-Programming-and-Algorithms` (Async/Event Loop), `Part-14-Networking-and-Security`, `Part-07-PCB-and-Embedded` (`ESP` Non-Blocking Sockets) |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain Text)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ১৯৯৯ সালে ইন্টারনেট ইঞ্জিনিয়ারদের সামনে একটি ভয়াবহ দেয়াল দাঁড়িয়েছিল, যার নাম **C10K Problem**: একটি মাত্র সার্ভারে একই সাথে ১০,০০০ ক্লায়েন্ট কানেক্ট করলেই সার্ভার হ্যাং হয়ে যেত! কারণ পুরোনো সার্ভারগুলো প্রতি ইউজারের জন্য আলাদা একটি Thread বানাত (১০,০০০ Thread × ২ MB Stack = ২০ GB RAM শুধু বসে বসেই শেষ!)। অথচ আজ আপনার সাধারণ Ubuntu VPS-এ চলা একটি মাত্র **Nginx** বা **WhatsApp/Node.js** সার্ভার অনায়াসে **১ লক্ষ থেকে ১০ লক্ষ কানেকশন** সামলে নেয়! একটি সাধারণ CPU কীভাবে এত লাখো ইউজারকে একসাথে হ্যান্ডেল করে?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন “বেশি ইউজার সামলাতে হলে শুধু বেশি CPU Core আর বেশি Thread বানাতে হয়।” বাস্তবে ১০,০০০ Thread বানালে CPU আসল কাজের চেয়ে **Context Switching** করতে করতেই মরে যায়! আধুনিক হাই-পারফরম্যান্স সার্ভারের আসল রহস্য হলো **Non-Blocking I/O + Linux `epoll` + Zero-Copy (`sendfile`)**।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** একটি বিশাল রেস্টুরেন্টের কথা ভাবো, যেখানে ১,০০০টি টেবিল আছে:
  - **Thread-per-Connection (পুরোনো পদ্ধতি):** প্রতিটি টেবিলের পাশে ১ জন করে ওয়েটার দাঁড় করিয়ে দেওয়া—মানে ১,০০০ জন ওয়েটার! বেতন দিতে গিয়েই মালিক দেউলিয়া!
  - **`select` / `poll` (ঘুরে ঘুরে জিজ্ঞাসা):** মাত্র ১ জন ওয়েটার, কিন্তু সে প্রতি সেকেন্ডে ১ থেকে ১,০০০ নম্বর টেবিলের সবার কাছে গিয়ে জিজ্ঞাসা করছে “অর্ডার দেবেন? অর্ডার দেবেন?”—অথচ হয়তো মাত্র ৩টি টেবিল অর্ডার দিতে চায়!
  - **`epoll` (আধুনিক Linux জাদু):** প্রতিটি টেবিলে একটি করে **কলিং বেল** বসানো! ওয়েটার শান্ত হয়ে দাঁড়িয়ে থাকে; যে ৩টি টেবিল বেল বাজাবে, কার্নেল শুধু সেই ৩টি টেবিলের তালিকা ওয়েটারের হাতে ধরিয়ে দেবে। ফলে ১ জন ওয়েটারই অনায়াসে ১০,০০০ টেবিল সামলে নিতে পারে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি যদি ১০০ জন বন্ধুকে একটা চিঠি দেওয়ার অপেক্ষায় থাকো, তবে কি প্রতি মিনিটে ১০০ জনের বাড়ি গিয়ে দরজায় কড়া নাড়বে, নাকি নিজের বাড়িতে একটা ডাকবাক্স বসাবে যাতে চিঠি এলেই ঘণ্টা বেজে ওঠে? লিনাক্সের ইপোল ঠিক সেই স্মার্ট ডাকবাক্স!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

Linux Kernel-এর ভেতরে নেটওয়ার্কিং তিনটি ধাপে অবিশ্বাস্য গতি অর্জন করে:

1. **NIC থেকে Socket পর্যন্ত যাত্রা (DMA + NAPI):**
   ইন্টারনেট থেকে একটি প্যাকেট নেটওয়ার্ক কার্ডে (NIC) এলে সেটি CPU-কে না জাগিয়েই **DMA** দিয়ে সরাসরি RAM-এর একটি **Ring Buffer**-এ লিখে দেয়। এরপর NIC একটি **Hardware Interrupt** দেয়। ট্রাফিক বেশি হলে যাতে প্রতি প্যাকেটে CPU বাধা না পায় (Interrupt Storm), তাই Linux **NAPI (New API)** ব্যবহার করে একবারেই অনেকগুলো প্যাকেট তুলে **SoftIRQ** দিয়ে TCP/IP Stack হয়ে সংশ্লিষ্ট প্রোগ্রামের **Socket Receive Buffer**-এ রেখে দেয়।
2. **File Descriptor ও `epoll` ($O(1)$ Multiplexing):**
   Linux-এ “Everything is a File”—প্রতিটি নেটওয়ার্ক কানেকশনই আসলে একটি সংখ্যা বা **File Descriptor (`fd`)**।
   - পুরোনো `select()` সর্বোচ্চ ১,০২৪টি `fd` নিত এবং প্রতিবার পুরো লিস্ট স্ক্যান করত ($O(N)$)।
   - **`epoll`** কার্নেলের ভেতরে একটি **Red-Black Tree** (সব নিবন্ধিত `fd` রাখার জন্য) এবং একটি **Ready List (Doubly Linked List)** রাখে। কোনো সকেটে ডেটা এলে কার্নেলের কলব্যাক সাথে সাথে সেই `fd`-কে Ready List-এ ঢুকিয়ে দেয়। ইউজার প্রোগ্রাম `epoll_wait()` কল করলে শুধু প্রস্তুত কানেকশনগুলোই $O(k)$ (যেখানে $k$ = সক্রিয় কানেকশন) সময়ে হাতে পায়!
3. **Zero-Copy (`sendfile`) — অপ্রয়োজনীয় মেমরি কপি বাদ দেওয়া:**
   সাধারণ `read()` + `write()` দিয়ে ডিস্ক থেকে একটি ভিডিও ফাইল ইউজারকে পাঠালে ডেটা **৪ বার কপি হয়** এবং **৪ বার User/Kernel Context Switch হয়**: `Disk → Kernel Page Cache → User Buffer → Kernel Socket Buffer → NIC`।
   অথচ **`sendfile()`** সিস্টেম কল ব্যবহার করলে ডেটা User Space-এ আসেই না! কার্নেল সরাসরি `Page Cache → NIC (DMA Gather)` পাঠিয়ে দেয়—ফলে CPU ব্যবহার ৫০%–৭০% কমে যায়!

```mermaid
flowchart LR
    A["Network Card (NIC + DMA Ring Buffer)"] --> B["Hardware IRQ -> NAPI SoftIRQ"]
    B --> C["Linux TCP/IP Stack (sk_buff)"]
    C --> D["Socket Receive Buffer (File Descriptor fd)"]
    D --> E["Kernel epoll Ready List (O(1) Notification)"]
    E --> F["User-Space Event Loop (Nginx / Node.js / Python selectors)"]
    G["Disk File (Kernel Page Cache)"] -. "Zero-Copy sendfile() (Bypass User Space)" .-> A
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **১. `select`/`poll` বনাম `epoll` CPU খরচের গণিত:**
  ধরুন সার্ভারে মোট $N = 100,000$ টি Idle কানেকশন আছে, এবং প্রতি মিলিসেকেন্ডে মাত্র $k = 50$ টি কানেকশনে ডেটা আসছে:
  - `poll()` খরচ: $\mathcal{O}(N) = 100,000$ স্ক্যান প্রতি লুপে (প্রতি সেকেন্ডে ১০ কোটি চেক!)।
  - `epoll_wait()` খরচ: $\mathcal{O}(k) = 50$ আইটেম প্রতি লুপে (**২,০০০ গুণ কম কাজ!**)।

* **২. Memory Footprint হিসাব (Thread-per-Connection বনাম Event-Driven `epoll`):**
  - **Thread-per-Connection:** প্রতিটি POSIX Thread-এর ডিফল্ট Stack প্রায় $2\text{–}8\text{ MB}$। ১ লক্ষ কানেকশনে শুধু স্ট্যাকের জন্যই লাগবে $100,000 \times 2\text{ MB} = 200\text{ GB RAM}$!
  - **`epoll` Event Loop:** প্রতিটি TCP সকেট ও `epoll` এন্ট্রির জন্য কার্নেলে লাগে প্রায় $3\text{–}6\text{ KB}$। ১ লক্ষ কানেকশনে মোট RAM লাগবে মাত্র **৪০০–৬০০ MB**—একটি সাধারণ ১ GB VPS-এও অনায়াসে চালানো সম্ভব!

* **৩. I/O মডেলের তুলনামূলক টেবিল:**

| I/O মডেল / সিস্টেম কল | জটিলতা (প্রতি ইভেন্ট) | সর্বোচ্চ `fd` সীমা | কীভাবে কাজ করে? | উদাহরণ |
| :--- | :--- | :--- | :--- | :--- |
| **Blocking + Multi-Thread** | Context Switch ভারী | RAM-দ্বারা সীমিত (~৫k) | প্রতি ক্লায়েন্টে ১টি Thread | পুরোনো Apache Prefork/Worker |
| **`select()`** | $O(N)$ | মাত্র ১,০২৪ (`FD_SETSIZE`) | প্রতিবার বিটমাস্ক কপি ও স্ক্যান | পুরোনো ইউনিক্স টুল |
| **`poll()`** | $O(N)$ | `ulimit -n` পর্যন্ত | পুরো অ্যারে স্ক্যান করে | মাঝারি কানেকশন সার্ভার |
| **`epoll` (Linux)** | $O(1)$ রেজিস্ট্রি, $O(k)$ ওয়েট | লক্ষ লক্ষ (`fs.file-max`) | কার্নেল RB-Tree + Ready List | Nginx, Redis, Node.js, Go Runtime |
| **`io_uring` + XDP/eBPF** | Batch Zero-Syscall | মিলিয়ন+ (10M+ PPS) | Shared Ring Buffer / NIC-এ ড্রপ | Cloudflare, আল্ট্রা-হাই-স্পিড প্রক্সি |

* **Python সিমুলেশন (Linux `epoll` / `selectors` ব্যবহার করে Non-Blocking Echo Server প্রোটোটাইপ + `poll` বনাম `epoll` তুলনা):**

```python
import selectors
import socket
import time

# ১. প্রাকটিক্যাল বেঞ্চমার্ক: ১০০,০০০ সকেটের মধ্যে মাত্র ৫০টি অ্যাক্টিভ হলে কাজের তুলনা
N_total = 100_000
K_active = 50

t0 = time.perf_counter()
# select/poll সিমুলেশন: প্রতিটি সকেট ঘুরে চেক করা O(N)
ready_poll = [fd for fd in range(N_total) if fd < K_active]
t_poll = (time.perf_counter() - t0) * 1000

ready_queue = list(range(K_active))  # কার্নেলের epoll Ready List
t1 = time.perf_counter()
# epoll_wait সিমুলেশন: শুধু Ready List পড়া O(k)
ready_epoll = [fd for fd in ready_queue]
t_epoll = (time.perf_counter() - t1) * 1000

print(f"O(N) poll স্ক্যান সময় ({N_total} fd): {t_poll:.3f} ms")
print(f"O(k) epoll রিড সময় ({K_active} active) : {t_epoll:.4f} ms")
print(f"গতি বৃদ্ধি (Speedup)                : {t_poll / max(t_epoll, 1e-9):.1f} গুণ দ্রুত!")

# ২. আসল Linux epoll (Python selectors.DefaultSelector) যাচাই
sel = selectors.DefaultSelector()
print(f"\nএই Linux সিস্টেমের ডিফল্ট OS Multiplexer: {type(sel).__name__}")
sel.close()
```

* **Edge Cases ও Failure Modes (প্রোডাকশন Ubuntu VPS-এ কোথায় সার্ভার আটকে যায়?):**
  1. **`Too many open files` (`ulimit -n = 1024`):** আপনার কোড `epoll` ব্যবহার করলেও Linux ডিফল্টভাবে একটি প্রসেসকে ১,০২৪টির বেশি File Descriptor (সকেট) খুলতে দেয় না! প্রোডাকশন সার্ভারে `LimitNOFILE=65536` (`systemd`) এবং `/etc/sysctl.conf`-এ `net.core.somaxconn` বাড়াতে হয়।
  2. **Event Loop Blocking (একজন ধীর ইউজার সবাইকে থামিয়ে দেওয়া):** যেহেতু `epoll` সিঙ্গেল-থ্রেডেড ইভেন্ট লুপে চলে, তাই একটি রিকোয়েস্টের ভেতরে ভারী CPU কাজ বা Blocking Database Query করলে বাকি ১ লক্ষ কানেকশন জমে যাবে! সমাধান: ভারী কাজ Worker Thread Pool-এ পাঠানো।
  3. **Level-Triggered (LT) বনাম Edge-Triggered (ET) ফাঁদ:** `epoll` Edge-Triggered মোডে নতুন ডেটা এলে মাত্র **একবার** নোটিফিকেশন দেয়। আপনি যদি বাফারের পুরো ডেটা লুপ চালিয়ে (`EAGAIN` না আসা পর্যন্ত) না পড়েন, তবে বাকি ডেটা চিরকালের জন্য আটকে থাকবে (Connection Hang)!

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ক্লাউড প্রোভাইডার (বেশি বড় VPS/সার্ভার ভাড়া দিতে চায়), স্টার্টআপ ইঞ্জিনিয়ার (কম খরচে বেশি ইউজার সামলাতে চায়) এবং DDoS আক্রমণকারী (সার্ভারের সকেট ও RAM শেষ করে দিতে চায়)। |
| **Dominant Strategy** | Event-Driven (`epoll` / `io_uring`) আর্কিটেকচার + Zero-Copy (`sendfile`) + Kernel-level Rate Limiting (SYN Cookies / XDP) ব্যবহার করা—যাতে \$5-এর একটি VPS-ই হাজারো সমসাময়িক ইউজার ও সাধারণ ট্রাফিক স্পাইক অনায়াসে সামলাতে পারে। |
| **Red-Ocean / Exploitation Trap** | OS-এর ভেতরের `epoll` বা `ulimit` না বুঝে অনেকেই ট্রাফিক বাড়লেই অন্ধভাবে ১০ গুণ দামের সার্ভার ভাড়া নেন (Throwing Hardware at Software Bugs)—অথচ মাত্র ৫ লাইন `nginx.conf` ও `sysctl` টিউনিংয়েই সমস্যার সমাধান হতো! |
| **Second-Order Effects** | `epoll` এবং Zero-Copy-র আবিষ্কারই আধুনিক ওয়েবকে (WhatsApp, Discord, Cloudflare, Nginx) সম্ভব করেছে—একটি মাত্র ফিজিক্যাল মেশিনেই মিলিয়ন ইউজার পরিবেশন করে গ্লোবাল ইন্টারনেটের খরচ ১০০ গুণ কমিয়ে দিয়েছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** একজন বুদ্ধিমান ওয়েটারের মতো অযথা দৌড়াদৌড়ি না করে কলিং বেল (`epoll`) ব্যবহার করাই হলো **হিকমাহ (প্রজ্ঞা)**। কম সম্পদ (অল্প RAM ও CPU) দিয়ে সর্বোচ্চ মানুষের উপকার করা অপচয় (ইসরাফ) রোধের চমৎকার বাস্তব প্রয়োগ।
* **নৈতিক সীমারেখা (Red Lines):** `epoll` বা Async Sockets-এর জ্ঞান ব্যবহার করে সিন-ফ্লাড (SYN Flood) বা Slowloris-এর মতো DDoS আক্রমণ চালানো অন্যের জীবিকা ও সেবা নষ্ট করার শামিল, যা চরম অনৈতিক ও দণ্ডনীয় অপরাধ। এই জ্ঞান কেবল নিজের সিস্টেমকে দ্রুত ও সুরক্ষিত (Resilient) করার জন্যই ব্যবহার করা উচিত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন নিজের VPS বা অ্যাপ বানাই, তখন কি আমি সিস্টেমের প্রকৃত বটলনেক (`ulimit`, Blocking I/O, মেমরি কপি) খুঁজে বের করে অপচয় কমাই, নাকি অলসতার কারণে শুধু বেশি হার্ডওয়্যার খরচ করে ফেলি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **Linux `epoll` ↔ `ESP` Hardware Interrupts (Part 07 Lesson 04):** মাইক্রোকন্ট্রোলারে `while` লুপে বারবার বাটন চেক করার (Polling) বদলে যেমন **GPIO Interrupt** ব্যবহার করে `ESP`-কে ঘুমিয়ে রাখা যায়, লিনাক্স সার্ভারে ঠিক একই দর্শনে `poll()` বাদ দিয়ে ইভেন্ট-ভিত্তিক `epoll` ব্যবহার করা হয়!
  - **Zero-Copy `sendfile` ↔ Warehouse Cross-Docking (লজিস্টিকস):** পণ্য ট্রাক থেকে নামিয়ে গুদামের ভেতর তুলে আবার আরেক ট্রাকে না তুলে সরাসরি এক ট্রাক থেকে আরেক ট্রাকে (Cross-Docking) তুলে দেওয়াই হলো বাস্তব দুনিয়ার Zero-Copy!
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনি আপনার Ubuntu VPS-এ হাজার হাজার `ESP` IoT ডিভাইস থেকে MQTT/WebSocket ডেটা গ্রহণ করছেন। প্রতি সেকেন্ডে ১০,০০০ ছোট ছোট সেন্সর প্যাকেট এলে কোন কোন ২টি Linux Kernel প্যারামিটার (`ulimit -n`, `net.core.somaxconn`, `tcp_tw_reuse`) এবং কোন প্রোগ্রামিং প্যাটার্ন (`asyncio`/`epoll`) আপনার ১-কোর VPS-কে হ্যাং হওয়া থেকে বাঁচাবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   - **রেস্টুরেন্ট ওয়েটার সিমুলেশন (৳০):** ৫ জন বন্ধুকে বসান; তার মধ্যে মাত্র ১ জনের হাতে একটি কাগজ দিন। প্রথমবার আপনি প্রতিজনের কাছে গিয়ে জিজ্ঞাসা করুন “তোমার কাছে কাগজ আছে?” (মোট ৫ বার হাঁটা — `poll`)। দ্বিতীয়বার বলুন “যার কাছে কাগজ আছে সে হাত তোলো” (মাত্র ১ বার দেখা — `epoll`)। এবার ভাবুন ৫ জনের বদলে ১,০০,০০০ জন থাকলে পার্থক্যটা কত বিশাল! বন্ধুকে `poll` বনাম `epoll` এবং Zero-Copy সহজ ভাষায় বোঝান (`Feynman Test`)।
2. **Level 2–3 (Builder / Engineer):**
   - আপনার Linux টার্মিনালে (বা WSL/VPS-এ) নিচের ৩টি রিড-অনলি কমান্ড চালিয়ে নিজের সিস্টেমের নেটওয়ার্ক ও ফাইল-ডেসক্রিপ্টর সীমা দেখুন:
     - `ulimit -n` (একটি প্রসেস সর্বোচ্চ কত সকেট খুলতে পারবে)
     - `cat /proc/net/dev` (নেটওয়ার্ক ইন্টারফেসের রিয়েল-টাইম প্যাকেট ও ড্রপ কাউন্ট)
     - `ss -s` (বর্তমানে খোলা TCP/UDP সকেটের সারসংক্ষেপ)
   - এরপর Python-এর `selectors` মডিউল দিয়ে একটি ২০-লাইনের Non-Blocking TCP Chat/Echo সার্ভার লিখে একসাথে ১০০টি ক্লায়েন্ট কানেক্ট করে টেস্ট করুন।
3. **PhD+ (Research & Invention):**
   - Linux-এ `epoll` + `sendfile()` বনাম নতুন `io_uring` (Submission Queue & Completion Queue রিঙ বাফার) এবং `eBPF/XDP` (Driver-level Packet Drop)-এর মধ্যে প্রতি-প্যাকেট CPU সাইকেল খরচের তুলনা করে একটি ১-পৃষ্ঠার আর্কিটেকচারাল অডিট রিপোর্ট তৈরি করুন।

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

1. **প্রশ্ন ১:** পুরোনো Thread-per-Connection সার্ভার ১০,০০০ সমসাময়িক কানেকশনে (C10K) কেন ভেঙে পড়ত?
   <details><summary>উত্তর দেখুন</summary>প্রতিটি থ্রেড ২–৮ MB স্ট্যাক মেমরি দখল করত (ফলে গিগাবাইট গিগাবাইট RAM শেষ হয়ে যেত) এবং হাজার হাজার থ্রেডের মধ্যে CPU Context Switching করতে গিয়েই আসল কাজের সময় হারিয়ে যেত।</details>
2. **প্রশ্ন ২:** `poll()`-এর তুলনায় `epoll` কেন অনেক বেশি দ্রুত?
   <details><summary>উত্তর দেখুন</summary>`poll()` প্রতিবার সব $N$ টি সকেট স্ক্যান করে ($O(N)$), কিন্তু `epoll` কার্নেলে একটি Ready List বজায় রাখে এবং শুধু যে $k$ টি সকেটে সত্যিই ডেটা এসেছে কেবল সেগুলোই রিটার্ন করে ($O(k)$)।</details>
3. **প্রশ্ন ৩:** `sendfile()` সিস্টেম কলকে “Zero-Copy” বলা হয় কেন?
   <details><summary>উত্তর দেখুন</summary>কারণ এটি ডিস্কের ডেটাকে User Space-এর বাফারে কপি না করেই সরাসরি Kernel Page Cache থেকে DMA-এর মাধ্যমে Network Card (NIC)-এ পাঠিয়ে দেয়, ফলে অপ্রয়োজনীয় CPU কপি ও Context Switch বাঁচে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (রেস্টুরেন্টের কলিং বেলের গল্পে `epoll` বোঝাতে পারি)।
- [ ] NIC → DMA → NAPI → Socket → `epoll` যাত্রা এবং Zero-Copy (`sendfile`) বুঝেছি।
- [ ] `ulimit -n` লিমিট এবং Event Loop Blocking-এর ঝুঁকি জানি।
- [ ] **৳০ ওয়েটার এক্সপেরিমেন্ট** বা Python `selectors` সিমুলেশন সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: GPU Architecture, DMA, IOMMU ও Memory Coherency](../17-gpu-architecture-cuda-dma-and-heterogeneous-os/lesson-16-gpu-os-drivers-dma-iommu-and-memory-coherency.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18 (আসছে...)` |
