# Lesson 18: Linux Storage Stack (Page Cache, Dirty Pages, `fsync`, NVMe ও Journaling / Copy-on-Write) — হঠাৎ কারেন্ট চলে গেলেও Linux-এ ফাইল নষ্ট হয় না কেন?

> **এক লাইনে সারসংক্ষেপ:** আপনি যখন কোনো ফাইল Save বাটন চাপেন, Linux তখনই তা হার্ডডিস্ক বা SSD-তে লেখে না—আগে RAM-এর Page Cache-এ জমা রাখে! তবুও হঠাৎ বিদ্যুৎ চলে গেলে আধুনিক Linux ফাইলসিস্টেম (ext4, Btrfs, ZFS) কীভাবে ডেটা অক্ষত রাখে—Page Cache, `fsync()`, Write-Ahead Journaling, Copy-on-Write এবং NVMe মাল্টি-কিউয়ের বিজ্ঞান শূন্য থেকে শিখি।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **পার্ট (Part)** | Part 13 — Operating Systems |
| **লেসন নম্বর** | Lesson 18 (Expanded Long-Form Edition) |
| **লেভেল** | Zero Level থেকে Linux Storage Internals |
| **আনুমানিক সময়** | ৩৫–৪৫ মিনিট (পড়া + কোড + এক্সপেরিমেন্ট) |
| **পূর্ববর্তী লেসন** | [Lesson 17: Linux Network Stack, Sockets, `epoll` (C10K Problem) ও Zero-Copy (`sendfile`)](../18-linux-network-stack-sockets-epoll-and-zero-copy-io/lesson-17-linux-network-stack-sockets-epoll-and-zero-copy.md) |
| **অডিও স্ক্রিপ্ট** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

---

## ১. The Hook — Save করার পরও বিদ্যুৎ গেলে ডেটা হারিয়ে যায় আবার কখনো যায় না কেন?

ধরুন, আপনি ল্যাপটপে বা Ubuntu VPS সার্ভারে কোনো বড় ফাইল কপি করে সেভ করলেন। স্ক্রিনে ১ সেকেন্ডেই দেখাল "Saved!"—অথচ ঠিক পরের সেকেন্ডে হঠাৎ বিদ্যুৎ চলে গেল বা পেনড্রাইভ টান দিয়ে খুলে ফেললেন! অনেক সময় দেখেন ফাইলটা শূন্য বাইট হয়ে গেছে, আবার অনেক সময় Linux সার্ভার রিস্টার্ট হয়েই ম্যাজিকের মতো সব ঠিকঠাক চালু হয়ে যায়! এর পেছনে লুকিয়ে আছে অপারেটিং সিস্টেমের **Storage Stack**-এর দারুণ এক সমঝোতা: **গতি (Speed)** বনাম **স্থায়িত্ব (Durability)**।

> **Common Myth (প্রচলিত ভুল ধারণা):** অনেকেই মনে করেন, *"Python বা C প্রোগ্রামে `file.write()` কল করা মানেই ডেটা সাথে সাথে SSD বা হার্ডডিস্কে স্থায়ীভাবে লেখা হয়ে গেছে!"*
> **আসল সত্য:** `write()` সিস্টেম কল শুধু ডেটাটাকে RAM-এর **Page Cache**-এ (Dirty Page হিসেবে) রেখেই আপনার প্রোগ্রামকে বলে দেয় "কাজ শেষ!" যাতে আপনার অ্যাপ ধীর না হয়ে যায়। ডেটা সত্যি সত্যিই ডিস্কে স্থায়ী হয় কেবল তখনই, যখন কার্নেল ব্যাকগ্রাউন্ডে তা ফ্লাশ করে অথবা প্রোগ্রাম নিজে **`fsync()`** কল করে!

---

## ২. ELI5 গল্প + Mentor Read-Aloud — ব্যাংকের ক্যাশিয়ার ও রাফ খাতা

### গল্প: ক্যাশিয়ারের টেবিল বনাম লকার ভল্ট

কল্পনা করুন, একটি ব্যাংকের ক্যাশিয়ারের সামনে ১০০ জন গ্রাহক টাকা জমা দিতে দাঁড়িয়ে আছেন। ক্যাশিয়ার যদি প্রতিটি ১০০ টাকার নোট নিয়ে প্রতিবার ভেতরের ভারী লোহার ভল্টে (SSD/HDD) হেঁটে গিয়ে তালা খুলে রেখে আসেন, তবে লাইন শেষ হতে রাত হয়ে যাবে!

তাই স্মার্ট ক্যাশিয়ার (Linux Kernel) কী করেন? তিনি নিজের টেবিলের ড্রয়ারে (**RAM Page Cache**) ঝটপট সবার টাকা নিয়ে রসিদ দিয়ে দেন। এতে কাজ ১০০ গুণ দ্রুত হয়! এই ড্রয়ারে জমে থাকা টাকাগুলোকে বলে **Dirty Pages**—যেগুলো এখনো ভল্টে তোলা হয়নি। প্রতি কয়েক সেকেন্ড পরপর একজন সহকারী (`writeback` থ্রেড) ড্রয়ার থেকে টাকা নিয়ে ভল্টে রেখে আসে।

কিন্তু ভাবুন, বড় কোনো লেনদেন (যেমন ব্যাংক ডেটাবেস ট্রান্সফার) করার সময় যদি হঠাৎ ভূমিকম্প (Power Loss) হয় আর ড্রয়ারের টাকা হারিয়ে যায়? তখনই আসে **Write-Ahead Journal (WAJ)**! আসল খাতা কাটাকাটি করার আগে ক্যাশিয়ার একটি ছোট্ট পাকা **রাফ রসিদ বইয়ে (Journal)** লিখে সিল মেরে (`fsync`) রাখেন: *"অ্যাকাউন্ট A থেকে ৩০০ টাকা কমিয়ে B-তে ৩০০ টাকা যোগ করছি — সম্পন্ন!"* এরপর আসল খাতায় লেখার মাঝপথে কারেন্ট চলে গেলেও, পরদিন এসে ওই রাফ রসিদ বই (Journal) দেখে ক্যাশিয়ার ঠিক বাকি কাজটুকু নিখুঁতভাবে শেষ করে ফেলেন!

### Mentor Read-Aloud (শোনার মতো সহজ সারমর্ম)

> "Linux-এর স্টোরেজ সিস্টেম গতি আর নিরাপত্তার এক অসাধারণ ভারসাম্য। RAM হলো ডিস্কের চেয়ে হাজার গুণ দ্রুত, তাই Linux ফাঁকা RAM ব্যবহার করে Page Cache বানায় এবং ফাইল লেখার কাজ আগে RAM-এ সেরে নেয়। কিন্তু গুরুত্বপূর্ণ ডেটাবেস বা সিস্টেম ফাইলের জন্য শুধু RAM যথেষ্ট নয়; সেখানে fsync এবং Write-Ahead Journaling অথবা Copy-on-Write ব্যবহার করা হয়, যাতে মাঝপথে বিদ্যুৎ চলে গেলেও ফাইলসিস্টেম কখনো অর্ধেক লেখা ভাঙা অবস্থায় না থাকে।"

---

## ৩. First Principles Breakdown — স্টোরেজ স্ট্যাকের মূল স্তরসমূহ

1. **Page Cache ও Dirty Pages:** Linux-এ অব্যবহৃত RAM-এর প্রায় পুরোটাই ফাইল ক্যাশ করার কাজে ব্যবহৃত হয় (`free -h` কমান্ডে `buff/cache`)। কোনো ফাইল পরিবর্তন করলে সেটি RAM-এ **Dirty Page** হয়ে থাকে এবং সাধারণত ৫–৩০ সেকেন্ডের মধ্যে ব্যাকগ্রাউন্ডে ডিস্কে লেখা হয়।
2. **`write()` বনাম `fsync()`:**
   - `write()` ডেটা কপি করে User Space থেকে Kernel Page Cache-এ (মাইক্রোসেকেন্ড)।
   - `fsync(fd)` কার্নেল ও SSD কন্ট্রোলারকে বাধ্য করে সব Dirty Page স্থায়ী ফ্ল্যাশ মেমরিতে লিখে নিশ্চয়তা দিতে (মিলিসেকেন্ড)। PostgreSQL, SQLite ও MySQL প্রতিটি `COMMIT`-এ `fsync()` ব্যবহার করে।
3. **Journaling (ext4) বনাম Copy-on-Write / CoW (Btrfs, ZFS):**
   - **Journaling (`ext4`):** মূল মেটাডেটা বা ডেটা বদলানোর আগে একটি আলাদা লগ (Journal)-এ পরিবর্তনগুলো লিখে রাখা হয়। ক্র্যাশ হলে বুট করার সময় লগ রিপ্লে (Replay) করে ফাইলসিস্টেম ঠিক হয়।
   - **Copy-on-Write (`ZFS` / `Btrfs`):** কখনোই পুরনো ডেটার ওপর ওভাররাইট করা হয় না! সবসময় নতুন ফাঁকা ব্লকে নতুন ডেটা লেখা হয়, আর লেখা ১০০% শেষ হলে এক ঝটকায় (Atomic Pointer Flip) রুট পয়েন্টারটি নতুন ব্লকে ঘুরিয়ে দেওয়া হয়। ফলে মাঝপথে পাওয়ার গেলেও পুরনো ডেটা অক্ষত থাকে এবং **Instant Snapshot** নেওয়া যায়।
4. **SATA (AHCI) বনাম NVMe:** পুরনো SATA ড্রাইভে মাত্র **১টি কমান্ড কিউ** (সর্বোচ্চ ৩২টি কমান্ড) থাকত—যেন ১৬ লেনের হাইওয়েতে মাত্র ১টি টোল বুথ! আধুনিক **NVMe** (PCIe-এর ওপর সরাসরি) সাপোর্ট করে **৬৫,৫৩৫টি সমান্তরাল কিউ**, প্রতিটি কিউতে ৬৫,৫৩৫টি কমান্ড! ফলে মাল্টি-কোর CPU-এর প্রতিটি কোর কোনো লক ছাড়াই সরাসরি SSD-এর সাথে কথা বলে।

```mermaid
flowchart TD
    A["User Application: write() / fsync()"] --> B["VFS (Virtual File System)"]
    B --> C["Page Cache (RAM — Dirty Pages)"]
    C --> D["Filesystem (ext4 Journal / ZFS CoW)"]
    D --> E["Block Layer (blk-mq I/O Scheduler)"]
    E --> F["NVMe Multi-Queue Driver (PCIe)"]
    F --> G["Physical NAND Flash / SSD"]
```

---

## ৪. Deep Math, Science & Engineering Layer

### স্টোরেজ লেটেন্সি ও Write Amplification

যদি কোনো সিস্টেম লজিক্যাল ডেটা $D_{\text{logical}}$ লেখে, কিন্তু SSD-এর ভেতর গার্বেজ কালেকশন ও ব্লক ইরেজের কারণে বাস্তবে ফ্ল্যাশ চিপে $D_{\text{physical}}$ ডেটা লেখা হয়, তবে **Write Amplification Factor (WAF)** হলো:
$$\text{WAF} = \frac{D_{\text{physical}}}{D_{\text{logical}}} \ge 1$$
যদি SSD ৯৫% পূর্ণ থাকে, তবে WAF বেড়ে ৩–৫ গুণ হয়ে যায় এবং SSD-এর আয়ু দ্রুত কমে যায়! তাই প্রোডাকশন সার্ভারে অন্তত ১৫–২০% জায়গা ফাঁকা রাখা ও `fstrim` (TRIM) চালু রাখা জরুরি।

### যাচাইকৃত Python সিমুলেশন (Page Cache ক্র্যাশ বনাম Write-Ahead Journaling পুনরুদ্ধার)

নিচের Python কোডটি দেখায় কীভাবে Journal ছাড়া লেনদেনের মাঝপথে কারেন্ট গেলে ৩০০ টাকা হাওয়া হয়ে যায়, আর Write-Ahead Journal + `fsync` থাকলে রিবুটের পর ১০০% টাকা অক্ষত ফিরে আসে:

```python
# Linux Page Cache, fsync এবং Write-Ahead Journaling ক্র্যাশ সিমুলেশন
class StorageEngine:
    def __init__(self, use_journal=False):
        self.disk = {"balance_A": 1000, "balance_B": 500}
        self.page_cache = dict(self.disk)
        self.journal = []
        self.use_journal = use_journal

    def transfer(self, amount, crash_midway=False):
        if self.use_journal:
            # ধাপ ১: আগে Journal-এ পুরো লেনদেন লিখে fsync (Commit) করা
            self.journal.append(("COMMIT", {"balance_A": 1000 - amount, "balance_B": 500 + amount}))
        # ধাপ ২: Page Cache-এ পরিবর্তন (Dirty Pages)
        self.page_cache["balance_A"] -= amount
        self.disk["balance_A"] = self.page_cache["balance_A"]  # আংশিক ফ্লাশ
        if crash_midway:
            # হঠাৎ কারেন্ট চলে গেল! RAM (Page Cache) মুছে গেল!
            self.page_cache.clear()
            return "POWER_LOSS"
        self.page_cache["balance_B"] += amount
        self.disk["balance_B"] = self.page_cache["balance_B"]
        return "OK"

    def recover_on_boot(self):
        if self.use_journal and self.journal:
            status, tx = self.journal[-1]
            if status == "COMMIT":
                self.disk.update(tx)  # Journal Replay করে ডিস্ক মেরামত!
        return dict(self.disk)

# ১. Journal ছাড়া হঠাৎ পাওয়ার কাট
no_j = StorageEngine(use_journal=False)
no_j.transfer(300, crash_midway=True)
after_no_j = no_j.recover_on_boot()

# ২. Write-Ahead Journal + fsync সহ হঠাৎ পাওয়ার কাট
with_j = StorageEngine(use_journal=True)
with_j.transfer(300, crash_midway=True)
after_with_j = with_j.recover_on_boot()

print(f"No Journal after crash  : {after_no_j} | Total = {sum(after_no_j.values())} (300 টাকা গায়েব!)")
print(f"With Journal after crash: {after_with_j} | Total = {sum(after_with_j.values())} (100% অক্ষত!)")
```

**যাচাইকৃত আউটপুট (Verified Output):**
```text
No Journal after crash  : {'balance_A': 700, 'balance_B': 500} | Total = 1200 (300 টাকা গায়েব!)
With Journal after crash: {'balance_A': 700, 'balance_B': 800} | Total = 1500 (100% অক্ষত!)
```

দেখুন তো! Journal ছাড়া অ্যাকাউন্ট A থেকে ৩০০ টাকা কাটা হলেও B-তে যোগ হওয়ার আগেই পাওয়ার চলে যাওয়ায় মোট টাকা `1500` থেকে কমে `1200` হয়ে গেল (`300 টাকা গায়েব!`)। অথচ Write-Ahead Journal থাকায় রিবুটের পর `recover_on_boot()` লগ রিপ্লে করে `{'balance_A': 700, 'balance_B': 800}` অর্থাৎ মোট `1500` টাকা শতভাগ ফিরিয়ে এনেছে!

### তুলনামূলক টেবিল: আধুনিক স্টোরেজ প্রযুক্তি ও ফাইলসিস্টেম

| প্রযুক্তি / ফাইলসিস্টেম | ক্র্যাশ সুরক্ষা কৌশল | গতি ও ওভারহেড | প্রধান ব্যবহার |
| :--- | :--- | :--- | :--- |
| **ext4 (Default Linux)** | Metadata Journaling | খুব দ্রুত, কম RAM | Ubuntu VPS, ডেস্কটপ, সার্ভার |
| **ZFS / Btrfs** | Copy-on-Write (CoW) + Checksum | বেশি RAM, Bit-rot সুরক্ষা | এন্টারপ্রাইজ স্টোরেজ, NAS, Snapshot |
| **LittleFS / SPIFFS (ESP)** | Wear-Leveling + Power-loss Safe | অতি ক্ষুদ্র (কয়েক KB RAM) | **ESP** মাইক্রোকন্ট্রোলারের Flash মেমরি |

### Edge Cases & Failure Modes (বাস্তব ব্যর্থতার ধরন)

1. **Silent Bit Rot (নীরব ডেটা পচন):** হার্ডডিস্ক বা SSD-তে বহু বছর পড়ে থাকা ফাইলের কোনো বিট মহাজাগতিক রশ্মি বা চার্জ লিকেজে উল্টে গেলে `ext4` তা টের পায় না। সমাধান: **ZFS** বা **Btrfs**-এর এন্ড-টু-এন্ড Checksum যা প্রতিটি ব্লক পড়ার সময় যাচাই করে।
2. **SSD Write Cache Lie:** কিছু সস্তা কনজিউমার SSD পাওয়ার-লস ক্যাপাসিটর ছাড়াই `fsync()`-এর উত্তরে মিথ্যা বলে দেয় যে ডেটা লেখা হয়ে গেছে, অথচ ডেটা তখনো SSD-এর ভলাটাইল DRAM ক্যাশে থাকে! ফলে গুরুত্বপূর্ণ ডেটাবেস সার্ভারে **PLP (Power-Loss Protection)** যুক্ত এন্টারপ্রাইজ SSD ব্যবহার করা হয়।

---

## ৫. Game Theory & World Lens — Durability বনাম Speed

সফটওয়্যার ও ডেটাবেস ইঞ্জিনিয়ারিংয়ে `fsync` চালু রাখা বনাম বন্ধ রাখার কৌশলগত ভারসাম্য:

| কৌশল | তাৎক্ষণিক ফল | দীর্ঘমেয়াদী ভারসাম্য |
| :--- | :--- | :--- |
| **`fsync=off` (শর্টকাট গতি)** | বেঞ্চমার্কে ১০ গুণ দ্রুত ফলাফল দেখায় | প্রথম পাওয়ার কাটেই গ্রাহকের পেমেন্ট ডেটাবেস করাপ্ট হয়ে ব্যবসা ধ্বংস |
| **Group Commit + `fsync=on`** | কয়েকশ লেনদেন একসাথে একটি `fsync`-এ গ্রুপ করা | উচ্চ গতি + ১০০% ACID নিরাপত্তা (আধুনিক ব্যাংক ও ক্লাউডের মানদণ্ড) |

---

## ৬. Ethical & Moral Anchor — আমানত সংরক্ষণ ও নির্ভুল হিসাব রাখা

পবিত্র কুরআনে ঋণ ও আর্থিক লেনদেন নির্ভুলভাবে লিখে রাখার স্পষ্ট নির্দেশ দেওয়া হয়েছে (সূরা বাকারা ২:২৮২)। যখন কোনো গ্রাহকের কষ্টার্জিত অর্থ, স্বাস্থ্যতথ্য বা ব্যক্তিগত ফাইল আপনার তৈরি সফটওয়্যার বা Linux সার্ভারে জমা থাকে, তখন সেটি আপনার কাছে একটি **আমানত**। সামান্য বেঞ্চমার্ক গতির লোভে `fsync` বন্ধ রাখা বা ব্যাকআপ না রাখা সেই আমানতের খেয়ানত। টেকনিক্যালি মজবুত Journaling ও ব্যাকআপ রাখা নৈতিক দায়িত্বেরই অংশ।

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis

- **ESP-তে LittleFS ও Wear Leveling:** আপনার **ESP** প্রজেক্টে যখন প্রতি মিনিটে সেন্সর ডেটা ফ্ল্যাশ মেমরিতে সেভ করেন, তখন একই মেমরি সেল ১ লক্ষ বার লিখলেই নষ্ট হয়ে যায়। **LittleFS** ঠিক ZFS-এর মতো Copy-on-Write ও Wear Leveling ব্যবহার করে পুরো ফ্ল্যাশ চিপে সমানভাবে ডেটা ছড়িয়ে লেখে, যাতে হঠাৎ ব্যাটারি খুলে গেলেও আপনার **ESP** ডিভাইসের কনফিগারেশন নষ্ট না হয়!

---

## ৮. Build-from-Scratch Challenge — ৳০ হোম এক্সপেরিমেন্ট ও Feynman Test

### ৳০ হোম এক্সপেরিমেন্ট: "খাতা ও রাফ কাগজের Write-Ahead Journaling খেলা"

**যা লাগবে (৳০):** ১টি মূল খাতা, ১টি ছোট রাফ কাগজ, ১টি কলম ও ১ জন বন্ধু।

**ধাপসমূহ:**
1. মূল খাতায় লিখুন: `রহিম = ১০০০ টাকা`, `করিম = ৫০০ টাকা`।
2. **পরীক্ষা ১ (Journal ছাড়া):** আপনি রহিমের ১০০০ কেটে ৭০০ লিখলেন। ঠিক এই মুহূর্তে আপনার বন্ধু চিৎকার করে বলবে **"কারেন্ট গেছে!"**—আপনাকে কলম ছেড়ে চোখ বন্ধ করতে হবে! এবার খাতা দেখে বলুন তো, মোট টাকা কত? `৭০০ + ৫০০ = ১২০০`! ৩০০ টাকা গায়েব হয়ে গেছে!
3. **পরীক্ষা ২ (Write-Ahead Journal সহ):** এবার আগে ছোট রাফ কাগজে লিখুন: `রহিম -৩০০, করিম +৩০০ [OK]`। তারপর মূল খাতায় রহিমকে ৭০০ করার পরই আবার **"কারেন্ট গেছে!"**। এখন খাতা ও রাফ কাগজ দেখে আপনি এক সেকেন্ডেই বুঝে যাবেন করিমের ঘরে `+৩০০` যোগ করা বাকি আছে—ফলে ১ টাকাও হারাবে না!

### Feynman Test (নিজেকে পরীক্ষা)

একজন বন্ধুকে ৩ বাক্যে বুঝিয়ে বলুন: **"পেনড্রাইভ বা এক্সটার্নাল হার্ডডিস্ক কম্পিউটার থেকে 'Safely Remove / Eject' না করে হঠাৎ টান দিয়ে খুললে ফাইল করাপ্ট হয় কেন?"**

---

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

১. **কোনো প্রোগ্রাম `write()` কল করার পর ডেটা প্রথমে কোথায় জমা হয়?**
<details>
<summary>উত্তর দেখুন</summary>
Linux Kernel-এর RAM-ভিত্তিক Page Cache-এ (Dirty Page হিসেবে), সরাসরি হার্ডডিস্ক বা SSD-তে নয়।
</details>

২. **Copy-on-Write (ZFS/Btrfs) ফাইলসিস্টেম কেন পাওয়ার-লসের সময় অত্যন্ত নিরাপদ?**
<details>
<summary>উত্তর দেখুন</summary>
কারণ এটি কখনো পুরনো ডেটার ওপর ওভাররাইট করে না; নতুন ব্লকে পুরো ডেটা লেখা শেষ হলেই কেবল এক ধাপে (Atomic) পয়েন্টার আপডেট করে।
</details>

৩. **পুরনো SATA-এর তুলনায় NVMe ড্রাইভ মাল্টি-কোর সার্ভারে এত দ্রুত কেন?**
<details>
<summary>উত্তর দেখুন</summary>
SATA-তে মাত্র ১টি কমান্ড কিউ (৩২ ডেপথ) থাকে, কিন্তু NVMe সরাসরি PCIe বাসে ৬৫,৫৩৫টি সমান্তরাল কিউ সাপোর্ট করে, ফলে প্রতিটি CPU কোর লক ছাড়াই একসাথে ডেটা আদান-প্রদান করতে পারে।
</details>

---

## ১০. Mastery Checklist ও Navigation

- [ ] Page Cache, Dirty Pages এবং `write()` বনাম `fsync()`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Python-এ Journal ছাড়া ক্র্যাশ (`300 টাকা গায়েব`) বনাম Write-Ahead Journal পুনরুদ্ধার (`100% অক্ষত`) চালিয়ে দেখেছি।
- [ ] Journaling (`ext4`), Copy-on-Write (`ZFS/Btrfs`) এবং NVMe Multi-Queue-এর সুবিধা ব্যাখ্যা করতে পারি।
- [ ] খাতা ও রাফ কাগজের ৳০ Journaling পরীক্ষাটি করেছি।

| পূর্ববর্তী লেসন | সূচিপত্র | পরবর্তী লেসন |
| :--- | :--- | :--- |
| [Lesson 17: Linux Network Stack, `epoll` ও Zero-Copy](../18-linux-network-stack-sockets-epoll-and-zero-copy-io/lesson-17-linux-network-stack-sockets-epoll-and-zero-copy.md) | [Part 13 README](../README.md) | আসছে (Lesson 19) |
