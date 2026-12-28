# Lesson 15: Unikernels, Microkernels (seL4), WebAssembly (WASI) ও Confidential Computing (TEE) — আগামী প্রজন্মের OS কীভাবে মিলিসেকেন্ডে বুট হয় ও ক্লাউডকেও বিশ্বাস না করে চলে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে বিশাল Monolithic Kernel-এর বাইরে গিয়ে Microkernel, Unikernel, WebAssembly (`WASI`) এবং Hardware `TEE` (Confidential Computing) দিয়ে মিলিসেকেন্ডে বুট হওয়া, গাণিতিকভাবে বাগ-মুক্ত এবং হোস্ট সার্ভারের অ্যাডমিনের হাত থেকেও নিরাপদ আধুনিক `OS` ও `Cloud` সিস্টেম তৈরি করা হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-13-Operating-Systems` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 11: Namespaces, cgroups ও eBPF](../12-ebpf-cgroups-namespaces-and-kernel-observability/lesson-11-linux-namespaces-cgroups-ebpf-and-kernel-observability.md), [Lesson 14: Linux Security, seccomp ও Secure Boot](../15-linux-security-selinux-seccomp-and-secure-boot/lesson-14-linux-security-apparmor-selinux-seccomp-and-secure-boot.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-14-Networking-and-Security`, `Part-12-Programming-and-Algorithms`, `Part-07-PCB-and-Embedded` |
| **Audio / Visual লিংক** | [Lesson 15 প্লেইন-টেক্সট অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো তুমি ক্লাউডে একটি সার্ভার ভাড়া নিলে তোমার হাসপাতালের রোগীদের গোপন রিপোর্ট বা ব্যাংকের লেনদেনের সফটওয়্যার চালানোর জন্য। তুমি জানো ক্লাউড কোম্পানির সিস্টেম অ্যাডমিনের হাতে ওই ফিজিক্যাল কম্পিউটারের পুরো `Root` এবং `Hypervisor` কন্ট্রোল আছে—চাইলেই সে `RAM` ডাম্প করে তোমার প্রোগ্রামের ভেতরের সব গোপন ডেটা পড়ে ফেলতে পারে! আবার ধরো তোমার ওয়েব অ্যাপে হঠাৎ ১ লাখ মানুষ ঢুকল, আর ১ মিলিসেকেন্ডের মধ্যে তোমাকে ১০০০টি নতুন নিরাপদ স্যান্ডবক্স চালু করতে হবে। সাধারণ `Linux` ভার্চুয়াল মেশিন বুট হতে লাগে ১০–৩০ সেকেন্ড, আর তার ভেতর ৩ কোটি লাইনের কোড থাকে! প্রশ্ন হলো: **এমন কোনো `OS` বা এক্সিকিউশন মডেল কি সম্ভব, যা ৫ মিলিসেকেন্ডে বুট হবে, যার কোড এতই ছোট যে গণিত দিয়ে প্রমাণ করা যায় এতে কোনো বাগ নেই, এবং যে কম্পিউটারের ওপর সে চলছে তার মালিকও এর `RAM` পড়ে দেখতে পারবে না?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, `Docker Container` মানেই সর্বোচ্চ নিরাপত্তা এবং সবচেয়ে দ্রুত বুট হওয়ার প্রযুক্তি, আর `Cloud Provider`-কে বিশ্বাস করা ছাড়া ক্লাউডে গোপন ডেটা চালানোর কোনো উপায় নেই। বাস্তবে সব কন্টেইনার একই `Linux Kernel` শেয়ার করে—কার্নেলে একটি ছিদ্র থাকলে পাশের কন্টেইনারে ঢোকা সম্ভব! আর `Confidential Computing (TEE)` প্রমাণ করেছে যে, হার্ডওয়্যার-এনক্রিপ্টেড `RAM`-এর মাধ্যমে হোস্ট সার্ভারের অ্যাডমিনকে অবিশ্বাস করেও নিরাপদে কোড চালানো যায়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):**
  একটি বিশাল ৫০০ রুমের হোটেলের কথা ভাবো, যেখানে রান্নাঘর, জেনারেটর, লিফট, আর সব অতিথির রুমের চাবি একই ম্যানেজারের হাতে—এটি হলো **Monolithic Kernel** (যেমন সাধারণ `Linux`)। ম্যানেজার অসুস্থ হলে পুরো হোটেল বন্ধ!
  এবার ভাবো একটি আধুনিক **Microkernel** (যেমন `seL4`)—এখানে প্রধান ম্যানেজারের কাজ শুধু পোস্টম্যানের মতো এক রুমের চিঠি আরেক রুমে পৌঁছে দেওয়া। রান্নাঘর বা লিফট নষ্ট হলে শুধু সেটাই ঠিক করা হয়, পুরো হোটেল বন্ধ হয় না।
  আর **Unikernel** হলো একটি ছোট্ট ফুড-কার্ট: এতে কোনো এক্সট্রা রুম নেই, শুধু একটিই রান্নাঘর (একটিই অ্যাপ) আর তার প্রয়োজনীয় ২–৩টা বাসন। তাই চাবি ঘোরানোমাত্রই চোখের পলকে চালু হয়ে যায়!
  **WebAssembly (`WASI`)** হলো খেলনার মতো একটি স্বচ্ছ কাঁচের বাক্স—এর ভেতরে তুমি যেকোনো দেশের খেলনা (কোড) রেখে চালাতে পারো, কিন্তু বাক্সের ফুটো দিয়ে হাত না ঢোকানো পর্যন্ত সে বাইরের কোনো জিনিস ছুঁতে পারবে না।
  সবশেষে, **Confidential Computing (`TEE`)** হলো একটি জাদুর তালাবদ্ধ সিন্দুক, যার ভেতরে বসে তুমি তোমার অঙ্ক কষো—সিন্দুকের বাইরে থেকে বাড়ির মালিকও দেখতে পায় না ভেতরে তুমি কী লিখছ!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, একটা বড় বাস স্টার্ট দিয়ে ঘুরিয়ে রাস্তায় নামাতে অনেক সময় লাগে, কিন্তু একটা ছোট্ট সাইকেল এক সেকেন্ডেই চলতে শুরু করে? কম্পিউটারের অপারেটিং সিস্টেমও ঠিক তেমন! বড় `Linux` হলো বিশাল বাস, আর `Unikernel` বা `WebAssembly` হলো হালকা সাইকেল। তুমি যদি এমন একটা কম্পিউটার বানাতে চাও যেটা কখনো হ্যাং করবে না আর কেউ তার গোপন কথা আড়ি পেতে শুনতে পারবে না, তবে তুমি কি তাকে বিশাল বানাবে, নাকি একদম ছোট আর তালাবদ্ধ?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

আধুনিক `OS` ডিজাইনের সব বিপ্লব মাত্র তিনটি **First Principles** সত্যের ওপর দাঁড়িয়ে আছে:

1. **Trusted Computing Base (`TCB`) যত ছোট, নিরাপত্তা তত বড়:**
   যেকোনো সফটওয়্যারে প্রতি ১,০০০ লাইনে গড়ে কিছু না কিছু বাগ থাকার সম্ভাবনা থাকে। `Linux Kernel`-এ আছে ৩ কোটির বেশি লাইন কোড (`Monolithic Architecture`)। এর যেকোনো একটি ড্রাইভারে `Memory Corruption` বাগ থাকলে পুরো সিস্টেম দখল হয়ে যেতে পারে। তাই **Microkernel** (`seL4`, `QNX`) কার্নেলের ভেতর থেকে ফাইলসিস্টেম, নেটওয়ার্ক স্ট্যাক, ড্রাইভার—সবকিছু বের করে `User Space`-এ পাঠিয়ে দেয়। `seL4`-এর পুরো কার্নেল মাত্র ~১০,০০০ লাইন C কোড, যা গাণিতিকভাবে (**Formal Verification**) প্রমাণিত যে এটি কখনো ক্র্যাশ করবে না বা বাফার ওভারফ্লো হবে না!
2. **Isolation বনাম Overhead-এর সমীকরণ ভাঙা:**
   আগে নিয়ম ছিল: বেশি নিরাপত্তা চাইলে ভারী `Virtual Machine (VM)` নাও (ধীরে বুট হয়, বেশি `RAM` খায়), আর দ্রুত গতি চাইলে `Container` নাও (কার্নেল শেয়ার করে, তাই আইসোলেশন দুর্বল)। **Unikernel** (অ্যাপ + মিনিমাল লাইব্রেরি `OS` একসাথে কম্পাইল হয়ে সরাসরি `Hypervisor`-এ চলে) এবং **WebAssembly (`WASI`)** (কম্পাইলার-লেভেল `Capability-based Sandbox`) এই পুরোনো ট্রেড-অফ ভেঙে দিয়েছে—মিলিসেকেন্ডে বুট হয়, অথচ শক্তিশালী আইসোলেশন দেয়।
3. **Hardware Root of Trust ও Memory Encryption (`TEE`):**
   সফটওয়্যার দিয়ে কখনো তার নিচের লেয়ারকে (যেমন `Host OS` বা `Hypervisor`) হারানো যায় না। তাই **Confidential Computing** সরাসরি `CPU` চিপের ভেতরে একটি আলাদা এনক্রিপশন ইঞ্জিন বসায় (`Intel TDX`, `AMD SEV-SNP`, `ARM CCA / TrustZone`)। ডেটা `CPU`-এর ভেতর থেকে বের হয়ে `RAM`-এ যাওয়ার আগেই হার্ডওয়্যার চাবি দিয়ে এনক্রিপ্ট হয়ে যায়। এমনকি `Root` ইউজার বা মাদারবোর্ডে ফিজিক্যাল প্রোব লাগালেও শুধু এলোমেলো বাইট ছাড়া কিছু দেখা যায় না!

```mermaid
flowchart TB
    subgraph TRAD["প্রচলিত架构 (Traditional Stack)"]
        T1["App + Libraries"] --> T2["Full Linux Kernel (30M+ Lines)"]
        T2 --> T3["Hypervisor / Host OS (সব RAM পড়তে পারে)"]
    end

    subgraph NEXT["আগামী প্রজন্মের OS আর্কিটেকচার"]
        N1["Microkernel (seL4: 10K Lines, User-Space Drivers)"]
        N2["Unikernel / MicroVM (Single App + Minimal LibOS, ~5ms Boot)"]
        N3["WebAssembly / WASI (Capability Sandbox, ~0.1ms Boot)"]
        N1 --> TEE["Hardware TEE Enclave (CPU-Encrypted RAM + Remote Attestation)"]
        N2 --> TEE
        N3 --> TEE
    end
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক) TCB ও বাগ সম্ভাবনার গণিত

যদি কোনো সিস্টেমের `Trusted Computing Base` কোডের আকার $L$ (হাজার লাইনে, KLOC) হয় এবং প্রতি KLOC-এ গড় ক্রিটিক্যাল বাগের ঘনত্ব $\lambda$ হয়, তবে `TCB`-তে অন্তত একটি জিরো-ডে বাগ থাকার সম্ভাবনা (`Poisson Model` অনুযায়ী):

$$P(\text{at least 1 bug}) = 1 - e^{-\lambda L}$$

ধরো অত্যন্ত ভালোভাবে লেখা কোডে $\lambda = 0.05$ বাগ/KLOC।
- ৩,০০০ KLOC-এর সাধারণ কার্নেলে: $P \approx 1 - e^{-150} \approx 100\%$
- ১০ KLOC-এর সাধারণ মাইক্রোকার্নেলে: $P = 1 - e^{-0.5} \approx 39.3\%$
- আর `seL4`-এর মতো **Formally Verified Microkernel**-এ গাণিতিক প্রমাণ (`Isabelle/HOL`) কোডের স্পেসিফিকেশন ও বাইনারি ইমপ্লিমেন্টেশনের মধ্যে সমতা প্রমাণ করে, ফলে মেমরি-সেফটি ও ইনফরমেশন-ফ্লো বাগের জন্য কার্যকর $\lambda_{\text{mem}} \to 0$!

### খ) Cold Start ও Density তুলনা

| আর্কিটেকচার | বুট সময় (Cold Start) | প্রতি ইনস্ট্যান্স RAM ওভারহেড | আইসোলেশন বাউন্ডারি | প্রধান ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **Traditional VM** (`KVM/QEMU`) | `5,000 – 30,000 ms` | `256 MB – 1 GB+` | হার্ডওয়্যার (`Hypervisor`) | পুরোনো এন্টারপ্রাইজ সার্ভার |
| **Linux Container** (`Docker`) | `200 – 1,000 ms` | `5 – 30 MB` | সফটওয়্যার (`Namespaces/cgroups`) | মাইক্রোসার্ভিস (একই ট্রাস্ট ডোমেইন) |
| **MicroVM / Unikernel** (`Firecracker`, `Unikraft`) | `5 – 125 ms` | `2 – 15 MB` | হার্ডওয়্যার (`KVM` + মিনিমাল `LibOS`) | `AWS Lambda`, মাল্টি-টেন্যান্ট সার্ভারলেস |
| **WebAssembly (`WASI`)** | `0.05 – 2 ms` | `50 KB – 2 MB` | `Capability-based` মেমরি স্যান্ডবক্স | Edge Computing, প্লাগইন, ব্রাউজার ও ক্লাউড ফাংশন |
| **Microkernel (`seL4`)** | `< 10 ms` (এমবেডেড) | `< 1 MB` | গাণিতিকভাবে প্রমাণিত `IPC + Capabilities` | ড্রোন, মেডিকেল ডিভাইস, এভিওনিক্স, অটোমোটিভ |

### গ) কোড উদাহরণ: Python-এ Capability-Based WASI স্যান্ডবক্স ও Remote Attestation সিমুলেশন

নিচের Python সিমুলেটরটি দেখায় কীভাবে একটি `WASI`-স্টাইল **Capability Sandbox** এবং **TEE Remote Attestation** কাজ করে—যেখানে কোড কেবল অনুমোদিত ফাইল/টোকেনই ছুঁতে পারে এবং ক্লায়েন্ট ক্রিপ্টোগ্রাফিক পরিমাপ (`Measurement Hash`) যাচাই না করে গোপন চাবি পাঠায় না:

```python
import hashlib
import hmac

class CapabilitySandbox:
    """WASI-অনুপ্রাণিত Capability-based Sandbox: অনুমতি ছাড়া কোনো ফাইল বা নেটওয়ার্ক অ্যাক্সেস নেই।"""
    def __init__(self, allowed_paths):
        self._capabilities = set(allowed_paths)

    def read_file(self, path, virtual_fs):
        if path not in self._capabilities:
            raise PermissionError(f"[SANDBOX BLOCKED] '{path}' পড়ার কোনো Capability নেই!")
        return virtual_fs.get(path, "")

class HardwareTEE:
    """Hardware TEE (Intel TDX / AMD SEV / ARM TrustZone) Remote Attestation সিমুলেশন।"""
    def __init__(self, hardware_root_key: bytes):
        self._hw_key = hardware_root_key  # CPU-এর ভেতরে ফিউজে পোড়া গোপন চাবি, Host OS দেখতে পায় না
        self._encrypted_ram = {}

    def boot_enclave(self, code_bytes: bytes):
        # Enclave লোড হওয়ার সময় CPU তার SHA-256 Measurement (MRENCLAVE) হিসাব করে
        measurement = hashlib.sha256(code_bytes).hexdigest()
        # Hardware Root Key দিয়ে Attestation Quote সাইন করা হয়
        quote_sig = hmac.new(self._hw_key, measurement.encode(), hashlib.sha256).hexdigest()
        return measurement, quote_sig

    def verify_attestation(self, expected_code: bytes, received_measurement: str, quote_sig: str) -> bool:
        expected_hash = hashlib.sha256(expected_code).hexdigest()
        expected_sig = hmac.new(self._hw_key, expected_hash.encode(), hashlib.sha256).hexdigest()
        return hmac.compare_digest(received_measurement, expected_hash) and hmac.compare_digest(quote_sig, expected_sig)

# --- হাতেকলমে পরীক্ষা ---
vfs = {"/app/config.json": '{"mode":"safe"}', "/etc/shadow": "root:$6$SECRET_HASH"}
sandbox = CapabilitySandbox(allowed_paths={"/app/config.json"})
print("অনুমোদিত ফাইল:", sandbox.read_file("/app/config.json", vfs))
try:
    sandbox.read_file("/etc/shadow", vfs)
except PermissionError as e:
    print(e)

# TEE Attestation যাচাই
tee = HardwareTEE(hardware_root_key=b"SILICON_FUSE_KEY_2026")
trusted_app = b"def process_medical_data(x): return x * 2"
tampered_app = b"def process_medical_data(x): steal(x); return x * 2"

meas, sig = tee.boot_enclave(trusted_app)
print("আসল কোড Attestation পাস?:", tee.verify_attestation(trusted_app, meas, sig))

bad_meas, bad_sig = tee.boot_enclave(tampered_app)
print("বিকৃত কোড Attestation পাস?:", tee.verify_attestation(trusted_app, bad_meas, bad_sig))
```

### ঘ) Embedded ও `ESP` সংযোগ
তুমি যদি মনে করো এগুলো শুধু বড় ক্লাউডের বিষয়, তবে ভুল করবে! আধুনিক `ESP` চিপগুলোতেও `Flash Encryption`, `Secure Boot` এবং হার্ডওয়্যার-ভিত্তিক `Privilege Separation` (যেমন `TEE` বা `World Controller` ধারণা) ব্যবহার করে সেন্সর ড্রাইভারকে ক্রিপ্টো চাবি থেকে আলাদা রাখা হয়, যাতে কোনো `Wi-Fi` বাগে পুরো ডিভাইসের প্রাইভেট কী ফাঁস না হয়।

### ঙ) Edge Cases ও Failure Modes
1. **Microkernel IPC Overhead:** যেহেতু প্রতিটি ড্রাইভার আলাদা `User Space` প্রসেসে থাকে, তাই বারবার `Context Switch` ও `IPC` (Inter-Process Communication) করতে গিয়ে ল্যাটেন্সি বাড়তে পারে। `seL4` এটি সমাধান করে `Fastpath IPC` ও রেজিস্টার-পাসিংয়ের মাধ্যমে।
2. **Unikernel Debugging দুঃস্বপ্ন:** Unikernel-এ কোনো `bash`, `ssh`, বা `ps` কমান্ড থাকে না! প্রোডাকশনে কিছু আটকে গেলে ভেতরে ঢুকে ডিবাগ করা যায় না—তাই স্ট্রাকচার্ড লগিং, কোর-ডাম্প এবং রিমোট টেলিমেট্রি বাধ্যতামূলক।
3. **TEE Side-Channel Attacks:** `RAM` এনক্রিপ্ট থাকলেও হ্যাকার যদি একই `CPU`-তে বসে **Cache Timing** বা **Page-Fault Pattern** (কোন মেমরি পেজ কখন অ্যাক্সেস হলো) পর্যবেক্ষণ করে, তবে গোপন চাবি অনুমান করতে পারে। এর প্রতিকার হলো `Constant-Time Cryptography` এবং হার্ডওয়্যার-স্তরের `Oblivious RAM (ORAM)`।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | `Cloud Provider` (কম খরচে বেশি কাস্টমার একই সার্ভারে বসাতে চায়), `Tenant / User` (গোপন ডেটা ও দ্রুত অটো-স্কেলিং চায়), এবং `Attacker` (একটি কন্টেইনার থেকে বের হয়ে পুরো হোস্ট দখল করতে চায়)। |
| **Dominant Strategy** | `Defense-in-Depth` + `Zero-Trust Hardware`: কোডের আকার ছোট রাখা (`MicroVM/WASI`) এবং `Remote Attestation`-এর মাধ্যমে বিশ্বাসকে "প্রতিশ্রুতি" থেকে "গাণিতিক প্রমাণে" রূপান্তর করা। |
| **Red-Ocean / Exploitation Trap** | সস্তা শেয়ার্ড হোস্টিংয়ে বড় আনপ্যাচড `Linux` কার্নেলে একাধিক গ্রাহকের সংবেদনশীল `AI` বা ফিনটেক ডেটা চালানো—একজন গ্রাহকের বাগে সবার ডেটা ফাঁস হয়ে যাওয়ার ঝুঁকি। |
| **Second-Order Effects** | `Confidential Computing` সফল হলে প্রতিদ্বন্দ্বী হাসপাতাল বা ব্যাংকগুলো একে অপরের কাছে ব্যক্তিগত ডেটা না দেখিয়েই যৌথভাবে রোগ শনাক্তকরণ বা ফ্রড ডিটেকশন `AI` মডেল ট্রেন করতে পারবে! |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** মানুষের শরীরের প্রতিটি অঙ্গের আলাদা ঝিল্লি ও সুরক্ষা স্তর আছে—যেমন মস্তিষ্কের **Blood-Brain Barrier**, যা রক্তের সব ক্ষতিকর উপাদানকে মস্তিষ্কে ঢুকতে দেয় না। `Microkernel` ও `TEE`-এর মূল দর্শনও ঠিক তাই: সবকিছুকে অন্ধভাবে বিশ্বাস না করে, প্রয়োজন অনুযায়ী সূক্ষ্ম সীমানা (**Least Privilege**) টেনে দেওয়া।
* **নৈতিক সীমারেখা (Red Lines):** `Confidential Computing` ও `WASI` স্যান্ডবক্স মানুষের চিকিৎসা-তথ্য, সাংবাদিকের নিরাপত্তা এবং আর্থিক আমানত রক্ষায় ব্যবহার করা ন্যায়সঙ্গত। কিন্তু একই এনক্রিপ্টেড এনক্লেভ ব্যবহার করে র‍্যানসমওয়্যার বা অবৈধ নজরদারি কোড লুকিয়ে রাখা সম্পূর্ণ অনৈতিক ও ক্ষতিকর।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো সিস্টেম বা সফটওয়্যার তৈরি করি, তখন কি আমি "সবাই ভালো মানুষ" ভেবে নিরাপত্তা বাদ দিই, নাকি মানুষের আমানত রক্ষার জন্য ন্যূনতম `Capability` ও জবাবদিহিতার কাঠামো আগে থেকেই গড়ে তুলি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** জাহাজের **Watertight Compartments** (পানি-নিরোধক প্রকোষ্ঠ) এবং **Microkernel / MicroVM** হুবহু একই ডিজাইন নীতি! একটি জাহাজের খোলের এক অংশ ফুটো হলেও বাকি প্রকোষ্ঠগুলো বন্ধ থাকায় পুরো জাহাজ ডুবে না; তেমনি `Microkernel`-এ নেটওয়ার্ক ড্রাইভার ক্র্যাশ করলেও পুরো `OS` বা ড্রোনের ফ্লাইট-কন্ট্রোলার বন্ধ হয় না।
* **"What If?" চ্যালেঞ্জ:** এমন একটি সোলার-চালিত গ্রাম্য মেডিকেল কিয়স্কের কথা ভাবো, যেখানে একটি `ESP` বা লো-পাওয়ার `ARM` বোর্ডে `WASI` প্লাগইন সিস্টেম চলে—নতুন কোনো রোগের ডায়াগনস্টিক অ্যালগরিদম ডাউনলোড হলে সেটি `Capability Sandbox`-এ চলবে, ফলে ভুল কোড থাকলেও কখনো সেন্সর বা রোগীর পুরোনো ডেটা নষ্ট করতে পারবে না। তুমি এর কোন কোন `Capability` অনুমতি দেবে আর কোনগুলো ব্লক করবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   - **৳০ কাঁচের বয়াম ও চিঠি খেলা:** দুটি ছোট কাগজে একটি "গোপন পাসওয়ার্ড" ও একটি "সাধারণ বাজারের তালিকা" লেখো। একজন বন্ধুকে "হোস্ট সার্ভার" বানাও। প্রথম রাউন্ডে খোলা কাগজ তার হাতে দাও (সাধারণ ক্লাউড—সে সব পড়ে ফেলবে)। দ্বিতীয় রাউন্ডে কাগজটি একটি তালাবদ্ধ বাক্স বা সিল করা খামে ভরে দাও যার চাবি শুধু তোমার কাছে আছে (এটিই `TEE`)। এবার ৫ বছরের শিশুকে ৩ বাক্যে বোঝাও কেন খামের বাইরে দাঁড়ানো মানুষটিও আর ভেতরের লেখা পড়তে পারছে না।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের `CapabilitySandbox` ও `HardwareTEE` Python কোডটি রান করো। এরপর এতে একটি `write_file()` মেথড এবং `read_only` বনাম `read_write` ক্যাপাবিলিটি যোগ করো। প্রমাণ করো যে `read_only` ক্যাপাবিলিটি পাওয়া কোনো প্লাগইন `/app/config.json` পড়তে পারলেও বদলাতে গেলে `PermissionError` খায়।
3. **PhD+ (Research & Invention):**
   - `seL4` মাইক্রোকার্নেলের আসল পেপার (*"seL4: Formal Verification of an OS Kernel"*, SOSP 2009) অথবা `AWS Firecracker` পেপার (NSDI 2020)-এর সারসংক্ষেপ পড়ে একটি ১-পৃষ্ঠার আর্কিটেকচার নোট লেখো: একটি মাল্টি-টেন্যান্ট `AI Agent` কোড-এক্সিকিউশন প্ল্যাটফর্মের জন্য তুমি `Docker`, `Firecracker MicroVM`, নাকি `WASI` বেছে নেবে এবং কেন?

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. `Linux`-এর মতো `Monolithic Kernel`-এ একটি সাধারণ USB ড্রাইভারের বাগ কেন পুরো সিস্টেম ক্র্যাশ (`Kernel Panic`) বা হ্যাক হওয়ার কারণ হতে পারে, কিন্তু `Microkernel`-এ তা কেন সীমাবদ্ধ থাকে?
2. `Docker Container` আর `Unikernel / MicroVM`-এর মধ্যে আইসোলেশনের মূল পার্থক্য কী?
3. `TEE` (Confidential Computing)-এ **Remote Attestation** না থাকলে শুধু এনক্রিপ্টেড `RAM` কেন যথেষ্ট নয়? (ইঙ্গিত: তুমি কীভাবে বুঝবে ক্লাউড সার্ভার আসলেই তোমার আসল কোডটা এনক্লেভের ভেতর চালিয়েছে, নাকি নকল কোড চালিয়েছে?)

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে `Monolithic`, `Microkernel`, `Unikernel`, `WASI` ও `TEE` বোঝাতে পারি)।
- [ ] `TCB` ছোট রাখার গণিত ও `Failure Mode` (`IPC Overhead`, `Side-Channel`) বুঝেছি।
- [ ] `Game Theory` ও নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ এক্সপেরিমেন্ট + Python স্যান্ডবক্স কোড) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: Linux Security, seccomp ও Secure Boot](../15-linux-security-selinux-seccomp-and-secure-boot/lesson-14-linux-security-apparmor-selinux-seccomp-and-secure-boot.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
