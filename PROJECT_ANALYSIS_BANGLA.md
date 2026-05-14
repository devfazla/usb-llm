# USB-LLM প্রজেক্ট বিশ্লেষণ

## সারসংক্ষেপ

**USB-LLM** হল একটি সম্পূর্ণ এয়ার-গ্যাপড (ইন্টারনেট ছাড়া), জিরো-ডিপেন্ডেন্সি, প্লাগ-এন্ড-প্লে লোকাল AI এনভায়রনমেন্ট যা আপনার লোকাল হার্ড ড্রাইভ বা পোর্টেবল USB/SSD থেকে সরাসরি চলতে পারে। এটি জটিল ইনস্টলেশন এড়িয়ে আপনার হার্ডওয়্যারে সরাসরি বড় ভাষা মডেল (LLM) এক্সিকিউট করে এবং কোনো ইন্টারনেট সংযোগের প্রয়োজন হয় না।

---

## 🎯 মূল বৈশিষ্ট্যসমূহ

### ১. জিরো ডিপেন্ডেন্সি সেটআপ
- পোর্টেবল Python এবং আইসোলেটেড ইঞ্জিন বাইনারি সহ শিপ করে
- কোনো সিস্টেম পারমিশন, রেজিস্ট্রি এডিট, বা প্যাকেজ ম্যানেজারের প্রয়োজন নেই
- সম্পূর্ণ অফলাইনে কাজ করে

### ২. ক্রস-প্ল্যাটফর্ম ইন্টারঅপারেবিলিটি
- ইন্টেলিজেন্ট `Shared` ভলিউম সিস্টেম ব্যবহার করে
- আপনার 5GB+ AI মডেল একবার ডাউনলোড করুন
- Windows, macOS, এবং Linux-এ নেটিভভাবে ব্যবহার করুন ডুপ্লিকেশন ছাড়া

### ৩. সেন্সরশিপ ফ্রি
- কাটিং-এজ ফাইন-টিউনড মডেল ইন্টিগ্রেট করে
- সম্পূর্ণ আনফিল্টার্ড ইন্টারঅ্যাকশনের জন্য

### ৪. নেটওয়ার্ক প্রক্সিড UI
- কাস্টম Python HTTP সার্ভার দ্রুত ডার্ক মোড UI সার্ভ করে
- একই WiFi নেটওয়ার্কে আপনার ফোন বা ট্যাবলেট থেকে AI অ্যাক্সেস করুন
- জটিল CORS কনফিগারেশন ছাড়াই

### ৫. হার্ডওয়্যার অ্যাক্সেলারেটেড
- কাস্টম-কম্পাইলড Ollama ইঞ্জিন ব্যবহার করে
- AVX CPU ইন্সট্রাকশন, NVIDIA CUDA, বা Apple Metal GPU অ্যাক্সেলারেটর ডাইনামিক্যালি ব্যবহার করে

---

## 📂 ফোল্ডার আর্কিটেকচার

```
[Portable USB Drive]
 ├── 📁 Android    # Native Android (Termux) installers & launchers
 ├── 📁 Linux      # Native Ubuntu/Debian offline installers & launchers
 ├── 📁 Mac        # Native macOS offline installers & launchers
 ├── 📁 Windows    # Native Windows offline automatic UI menus
 └── 📁 Shared     # Unified Data System
      ├── 📁 bin         (Holds isolated executables: ollama-windows.exe, ollama-darwin...)
      ├── 📁 chat_data   (Houses cross-platform persistent conversation history)
      ├── 📁 models      (HuggingFace GGUF Weights & local database mapping)
      ├── 📁 python      (Isolated portable python environment)
      ├── 📁 config      (Configuration files)
      ├── 📁 scripts     (Utility scripts)
      └── 📁 vendor      (UI assets for offline mode)
```

---

## 🔧 প্রধান কম্পোনেন্ট বিশ্লেষণ

### ১. Shared/chat_server.py
**ফাংশন**: Python HTTP সার্ভার যা Chat UI সার্ভ করে এবং Ollama API রিকোয়েস্ট প্রক্সি করে

**মূল ফিচার**:
- পোর্ট 3333-এ HTTP সার্ভার চালায়
- FastChatUI.html সার্ভ করে
- Chat history JSON ফাইলে সেভ করে
- Ollama API (http://127.0.0.1:11434) তে রিকোয়েস্ট প্রক্সি করে
- CORS হ্যান্ডলিং
- হার্ডওয়্যার স্ট্যাটাস (CPU/RAM) মনিটরিং
- স্ট্রিমিং রেসপন্স সাপোর্ট

**টেকনোলজি**: Pure Python (http.server, urllib, threading)

### ২. Shared/FastChatUI.html
**ফাংশন**: ওয়েব-ভিত্তিক Chat UI (93KB)

**মূল ফিচার**:
- ডার্ক মোড ইন্টারফেস
- রিয়েল-টাইম স্ট্রিমিং রেসপন্স
- Chat history ম্যানেজমেন্ট
- মাল্টিপল মডেল সাপোর্ট
- সেটিংস কনফিগারেশন

### ৩. Shared/config/models.json
**ফাংশন**: AI মডেল ক্যাটালগ কনফিগারেশন

**ডেস্কটপ মডেল** (6টি):
1. **Gemma 2 2B Abliterated** (1.6 GB) - UNCENSORED, RECOMMENDED
2. **Gemma 4 E4B Ultra Uncensored** (5.34 GB) - UNCENSORED
3. **Qwen 3.5 9B Uncensored Aggressive** (5.2 GB) - UNCENSORED, AGGRESSIVE
4. **NemoMix Unleashed 12B** (7.0 GB) - UNCENSORED, HEAVYWEIGHT
5. **Dolphin 2.9 Llama 3 8B** (4.9 GB) - UNCENSORED
6. **Phi-3.5 Mini 3.8B** (2.2 GB) - STANDARD, LIGHTWEIGHT

**Android মডেল** (5টি):
1. **Gemma 2 2B Abliterated** (1.6 GB) - FASTEST
2. **SmolLM2 1.7B Uncensored** (1.0 GB) - LIGHT
3. **Qwen2.5 1.5B Instruct** (1.1 GB) - MULTILINGUAL
4. **Phi 3.5 Mini 3.8B** (2.2 GB) - SMART
5. **Qwen 3.5 9B Uncensored** (5.2 GB) - HEAVY

### ৪. Windows/install.bat & install-core.ps1
**ফাংশন**: Windows সেটআপ স্ক্রিপ্ট

**ধাপসমূহ**:
1. মডেল সিলেকশন মেনু
2. ফোল্ডার স্ট্রাকচার তৈরি
3. UI অ্যাসেট ডাউনলোড
4. AI মডেল ডাউনলোড (HuggingFace থেকে)
5. Modelfile কনফিগারেশন তৈরি
6. Ollama ইঞ্জিন ডাউনলোড
7. মডেল ইমপোর্ট টু Ollama

**টেকনোলজি**: Batch + PowerShell

### ৫. Windows/start-fast-chat.bat
**ফাংশন**: AI ইঞ্জিন এবং Chat UI লঞ্চ করে

**ধাপসমূহ**:
1. Python ডিটেকশন (portable বা system)
2. Ollama ইঞ্জিন চেক
3. Ollama সার্ভার স্টার্ট (যদি চলছে না)
4. Chat server স্টার্ট (chat_server.py)
5. ব্রাউজার অটো-ওপেন http://localhost:3333

### ৬. Linux/install.sh
**ফাং঩ন**: Linux সেটআপ স্ক্রিপ্ট (Bash)

**বিশেষ ফিচার**:
- Shared JSON config ব্যবহার করে (config_query.py দিয়ে)
- Ollama Linux binary streaming download (tar.zst)
- ELF বাইনারি ভ্যালিডেশন
- কাস্টম মডেল সাপোর্ট

### ৭. Android/install.sh
**ফাংশন**: Android/Termux নেটিভ সেটআপ

**বিশেষ ফিচার**:
- Termux এনভায়রনমেন্ট চেক
- llama.cpp নেটিভ কম্পাইলেশন (10-30 মিনিট)
- Android-অপ্টিমাইজড মডেল ক্যাটালগ
- wake-lock সাপোর্ট

**টেকনোলজি**: Bash + CMake + Ninja + Clang

### ৮. Shared/scripts/config_query.py
**ফাংশন**: JSON config থেকে Shell ভেরিয়েবল জেনারেট করে

**ব্যবহার**:
- `models-shell desktop` - ডেস্কটপ মডেল ক্যাটালগ
- `models-shell android` - Android মডেল ক্যাটালগ
- `vendors` - UI অ্যাসেট লিস্ট

---

## 🧠 AI মডেল আর্কিটেকচার

### GGUF ফরম্যাট
- সমস্ত মডেল GGUF (GPT-Generated Unified Format) ফরম্যাটে
- HuggingFace থেকে ডাউনলোড
- Ollama ইঞ্জিন দিয়ে রান করা হয়

### মডেল কনফিগারেশন (Modelfile)
```
FROM ./model-file.gguf
PARAMETER temperature 0.7
PARAMETER top_p 0.9
SYSTEM <system prompt>
```

### মডেল টাইপ
- **UNCENSORED**: সেফটি অ্যালাইনমেন্ট ভেক্টর ম্যাথমেটিক্যালি রিমুভ করা
- **STANDARD**: সাধারণ হেল্পফুল AI অ্যাসিস্ট্যান্ট
- **CUSTOM**: ব্যবহারকারীর নিজস্ব HuggingFace GGUF URL

---

## 💻 সিস্টেম রিকোয়ারমেন্ট

### স্টোরেজ
- **মিনিমাম**: 8 GB ফ্রি স্পেস
- **প্রস্তাবিত**: 16 GB ফ্রি স্পেস

### RAM
- **2B/4B মডেল**: মিনিমাম 8 GB
- **9B/12B মডেল**: মিনিমাম 16 GB
- **Android**: 6 GB+ (8 GB+ প্রস্তাবিত)

### প্ল্যাটফর্ম
- Windows 10+
- macOS 10.15+
- Linux (Ubuntu/Debian)
- Android (Termux, ARM64)

---

## 🚀 ইনস্টলেশন প্রসেস

### Windows
1. `Windows/install.bat` ডাবল-ক্লিক
2. মডেল সিলেক্ট করুন
3. ডাউনলোড সম্পন্ন হওয়া পর্যন্ত অপেক্ষা করুন
4. `Windows/start-fast-chat.bat` দিয়ে শুরু করুন

### Linux
```bash
bash Linux/install.sh
bash Linux/start.sh
```

### macOS
```bash
# Terminal খুলুন
Mac/install.command ড্র্যাগ করে Enter চাপুন
Mac/start.command দিয়ে শুরু করুন
```

### Android (Termux)
```bash
bash Android/install.sh
bash Android/start.sh
```

---

## 🔌 নেটওয়ার্ক অ্যাক্সেস

### LAN মোবাইল অ্যাক্সেস
1. PC এবং ফোন একই WiFi নেটওয়ার্কে থাকতে হবে
2. টার্মিনালে Network IP দেখাবে (যেমন: `http://192.168.1.15:3333`)
3. মোবাইল ব্রাউজারে সেই URL টাইপ করুন
4. Windows Firewall পোর্ট 3333 অনুমতি দিতে হবে

---

## 🛠️ ট্রাবলশুটিং

### সাধারণ সমস্যা
1. **Script instant close**: App Execution Aliases বন্ধ করুন বা Administrator হিসেবে রান করুন
2. **Ollama Engine Not Found**: প্রথমে install script রান করুন
3. **Slow Generation**: ছোট মডেল (Gemma 2 2B) ব্যবহার করুন

### Android পারফরম্যান্স টিপস
- `termux-wake-lock` ব্যবহার করুন
- Termux ফোরগ্রাউন্ডে রাখুন
- অন্য অ্যাপ বন্ধ করুন
- চার্জার প্লাগ ইন করুন
- 2B মডেল ব্যবহার করুন (12GB RAM এর কম হলে)

---

## 📊 টেকনিক্যাল স্ট্যাক

### Backend
- **Python 3.12**: chat_server.py
- **Ollama**: AI ইঞ্জিন (LLM inference)
- **llama.cpp**: Android নেটিভ কম্পাইলেশন

### Frontend
- **HTML/CSS/JavaScript**: FastChatUI.html
- **Vanilla JS**: কোনো ফ্রেমওয়ার্ক নেই

### Scripting
- **PowerShell**: Windows অটোমেশন
- **Bash**: Linux/macOS/Android অটোমেশন
- **Batch**: Windows লঞ্চার

---

## 🔒 নিরাপত্তা এবং গোপনীয়তা

### বৈশিষ্ট্য
- **সম্পূর্ণ অফলাইন**: কোনো ডেটা ক্লাউডে পাঠানো হয় না
- **লোকাল স্টোরেজ**: সব কিছু USB ড্রাইভে থাকে
- **নো টেলিমেট্রি**: কোনো ব্যবহার ডেটা সংগ্রহ করা হয় না
- **আইসোলেটেড এনভায়রনমেন্ট**: সিস্টেম ফাইল পরিবর্তন হয় না

---

## 📝 কনফিগারেশন ফাইল

### Shared/chat_data/settings.json
```json
{
  "systemPrompt": "",
  "temperature": 0.7
}
```

### Shared/chat_data/chats.json
- Chat history JSON ফরম্যাটে সেভ থাকে
- Cross-platform পার্সিস্টেন্স

### Shared/models/installed-models.txt
- ইনস্টলড মডেল লিস্ট
- Format: `local_name|display_name|label`

---

## 🎯 ব্যবহারের ক্ষেত্রে

### উপযুক্ত
- অফলাইন AI অ্যাসিস্ট্যান্ট প্রয়োজন
- গোপনীয়তা গুরুত্বপূর্ণ
- মাল্টিপল ডিভাইসে একই মডেল ব্যবহার
- পোর্টেবল AI সলিউশন

### উপযুক্ত নয়
- রিয়েল-টাইম ওয়েব সার্ভিস হিসেবে
- হাই পারফরম্যান্স ক্লাউড AI এর বিকল্প হিসেবে
- এন্টারপ্রাইজ প্রোডাকশন (অফিশিয়াল সাপোর্ট ছাড়া)

---

## 🔄 আপডেট এবং মেইনটেন্যান্স

### মডেল আপডেট
- `models.json` এ নতুন মডেল যোগ করুন
- install script আবার রান করুন

### ইঞ্জিন আপডেট
- Ollama বা llama.cpp রিপোজিটরি থেকে নতুন ভার্সন ডাউনলোড
- `Shared/bin` ফোল্ডারে রিপ্লেস করুন

### আনইনস্টল
- প্রতিটি প্ল্যাটফর্ম ফোল্ডারে `uninstall` script আছে
- ম্যানুয়ালি ফোল্ডার ডিলিট করা যায়

---

## 📈 পারফরম্যান্স মেট্রিক্স

### Desktop (GPU)
- **2B মডেল**: 30-50+ tokens/sec
- **9B মডেল**: 15-30 tokens/sec

### Desktop (CPU only)
- **2B মডেল**: 5-15 tokens/sec
- **9B মডেল**: 2-8 tokens/sec

### Android
- **2B মডেল**: 3-10 tokens/sec
- **9B মডেল**: 1-3 tokens/sec (12GB+ RAM প্রয়োজন)

---

## 🎓 শেখার সুযোগ

### কোড স্টাডি
- Python HTTP সার্ভার আর্কিটেকচার
- Cross-platform স্ক্রিপ্টিং
- LLM inference ইন্টিগ্রেশন
- Offline-first অ্যাপ্লিকেশন ডিজাইন

### কাস্টমাইজেশন
- নিজস্ব মডেল যোগ করা
- UI মডিফিকেশন
- নতুন প্ল্যাটফর্ম সাপোর্ট

---

## ⚠️ সতর্কতা

### Legal এবং Ethical
- UNCENSORED মডেল যেকোনো প্রম্পটে কমপ্লাই করে
- দায়িত্বের সাথে ব্যবহার করুন
- লোকাল আইন মেনে চলুন

### Technical
- বড় মডেল রান করতে পর্যাপ্ত RAM প্রয়োজন
- USB ড্রাইভে রান করলে SSD ব্যবহার করুন (ফাস্টার)
- Android এ কম্পাইলেশনে সময় লাগে

---

## 📚 রেফারেন্স

### অফিশিয়াল লিংক
- GitHub Repository: [USB-LLM](https://github.com/devfazla/usb-llm)
- Website: [devmn.site](https://devmn.site)

### ডিপেন্ডেন্সি
- Ollama: https://github.com/ollama/ollama
- llama.cpp: https://github.com/ggerganov/llama.cpp
- HuggingFace: https://huggingface.co

---

## 🏆 সারসংক্ষেপ

USB-LLM হল একটি অত্যন্ত শক্তিশালী পোর্টেবল AI সলিউশন যা:
- ✅ সম্পূর্ণ অফলাইনে কাজ করে
- ✅ ক্রস-প্ল্যাটফর্ম সাপোর্ট করে
- ✅ জিরো ডিপেন্ডেন্সি সেটআপ
- ✅ UNCENSORED AI মডেল প্রদান করে
- ✅ সহজ ব্যবহারের জন্য ডিজাইন করা

এটি গোপনীয়তা-সচেতন ব্যবহারকারীদের জন্য আদর্শ যারা লোকাল AI অ্যাসিস্ট্যান্ট চান ক্লাউড ডিপেন্ডেন্সি ছাড়া।

---

## 👨‍💻 লেখক

**ফজলা রাব্বি** - একজন আবেগপূর্ণ সফটওয়্যার ডেভেলপার যার দক্ষতা মোবাইল, ওয়েব এবং ডিজাইন প্ল্যাটফর্ম জুড়ে বিস্তৃত।

- **ওয়েবসাইট:** [devmn.site](https://devmn.site)
- **GitHub:** [devfazla](https://github.com/devfazla)

জাভা এবং কোটলিন ব্যবহার করে অ্যান্ড্রয়েড ডেভেলপমেন্ট, ফ্লাটার দিয়ে ক্রস-প্ল্যাটফর্ম মোবাইল অ্যাপ এবং আধুনিক ওয়েব প্রযুক্তিতে বিস্তৃত অভিজ্ঞতা সহ, আমি প্রতিটি প্রকল্পে একটি বিস্তৃত দক্ষতা সেট নিয়ে আসি। ফিগমা এবং অ্যাডোবি ক্রিয়েটিভ স্যুটের মতো টুলস দিয়ে আমার ডিজাইন ব্যাকগ্রাউন্ড নিশ্চিত করে যে কার্যকারিতা অসাধারণ ব্যবহারকারী অভিজ্ঞতার সাথে মিলিত হয়।

কোডিং ছাড়াও, আমি প্রকল্প পরিচালনা এবং দল নেতৃত্বে দক্ষ, বুঝতে পেরেছি যে দুর্দান্ত সফটওয়্যার সহযোগিতা, স্পষ্ট যোগাযোগ এবং কৌশলগত পরিকল্পনার মাধ্যমে তৈরি করা হয়। আমি টেকনোলজি ট্রেন্ডের অগ্রগণ্য থাকার জন্য ক্রমাগত শেখার প্রতিশ্রুতিবদ্ধ।

---

*এই বিশ্লেষণটি USB-LLM প্রজেক্টের কোডবেস অধ্যয়ন করে তৈরি করা হয়েছে।*
