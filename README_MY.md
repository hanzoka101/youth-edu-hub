# လူငယ်ပညာရေး လမ်းညွှန် — Play Store တင်ရန် အဆင့်ဆင့် လမ်းညွှန်

ဤဖိုဒါထဲတွင် GitHub Pages ပေါ် တင်ပြီး Android APK / AAB ထုတ်ယူနိုင်မည့် ဖိုင်များ အားလုံး ပါဝင်ပါသည် —
- `index.html` (အက်ပ် ပင်မဖိုင်)
- `manifest.json` (Android PWA အက်ပ်အချက်အလက်)
- `service-worker.js` (အင်တာနက်နည်းချိန် မြန်ဆန်စွာ ဖွင့်နိုင်ရန်)
- `icon-192.png` နှင့် `icon-512.png` (အက်ပ် Icon)
- `data.json` (နောက်ပိုင်း ဆောင်းပါးအသစ်များ ထပ်ထည့်ရန် နမူနာဖိုင်)

## အဆင့် (၁) — GitHub Pages ပေါ် အခမဲ့ တင်ခြင်း
1. [GitHub](https://github.com) တွင် အခမဲ့ အကောင့်ဖွင့်ပါ။
2. **New Repository** တစ်ခု ဖန်တီးပါ (Public ထားပါ — ဥပမာ `youth-edu-hub`)။
3. ဤဖိုဒါထဲရှိ ဖိုင် ၆ ခုလုံးကို **Add file → Upload files** ဖြင့် တင်ပြီး **Commit changes** နှိပ်ပါ။
4. **Settings → Pages → Branch** တွင် `main` ကို ရွေးပြီး **Save** နှိပ်ပါ။
5. မိနစ်အနည်းငယ်အကြာတွင် သင့်အက်ပ်လင့်ခ် (ဥပမာ `https://username.github.io/youth-edu-hub/`) ရရှိပါမည်။

## အဆင့် (၂) — Android `.apk` နှင့် `.aab` ထုတ်ယူခြင်း (PWABuilder - အခမဲ့)
1. [PWABuilder](https://www.pwabuilder.com) သို့ ဝင်ပါ။
2. အဆင့် (၁) မှ ရရှိသော GitHub Pages URL ကို ထည့်ပြီး **Start** နှိပ်ပါ။
3. **Package for stores → Android** ကို ရွေးပါ။
4. Package ID (ဥပမာ `org.youthedu.hub`)၊ App Name (`လူငယ်ပညာရေး လမ်းညွှန်`) ထည့်ပြီး ဒေါင်းလုဒ်ဆွဲပါ။
   - စမ်းသပ်ရန် **`.apk`** ဖိုင် (ဖုန်းထဲ တိုက်ရိုက်သွင်းစမ်းနိုင်)
   - Play Store တင်ရန် **`.aab`** ဖိုင် (Google Play Bundle)

## အဆင့် (၃) — Google Play Store တင်ခြင်း
1. [Google Play Console](https://play.google.com/console) တွင် Developer Account ဖွင့်ပါ (တစ်ကြိမ်တည်း **US$25** ကျသင့်ပါသည်)။
2. အက်ပ်အသစ် ဖန်တီးပြီး Privacy Policy URL၊ Screenshot များနှင့် Feature Graphic ထည့်ပါ။
3. **Personal Account အသစ်များအတွက် စည်းမျဉ်း:** အများပြည်သူဆီ Production Release မတင်မီ **Closed Testing** တွင် အနည်းဆုံး စမ်းသပ်သူ **၁၂ ဦး** က **၁၄ ရက် ဆက်တိုက်** opt-in လုပ်၍ စမ်းသပ်ပေးရပါမည်။
4. ၁၄ ရက် ပြည့်ပါက **Apply for production access** ကို နှိပ်ပြီး အများပြည်သူဆီ တင်နိုင်ပါပြီ။

## ဆောင်းပါးအသစ်များ အပ်ဒိတ်လုပ်နည်း (အက်ပ်ဗားရှင်းအသစ် ပြန်တင်စရာမလို)
1. အက်ပ်ထဲရှိ **`+ ထည့်သွင်း`** တက်ဘ်မှ ဆောင်းပါးအသစ်များ ထည့်ပြီး **`data.json` ထုတ်ယူမည်** ကို နှိပ်ပါ။
2. ရလာသော `data.json` ဖိုင်ကို GitHub Repository ပေါ်တွင် အစားထိုး တင်လိုက်ပါ။
3. အသုံးပြုသူများသည် `https://username.github.io/youth-edu-hub/data.json` လင့်ခ်ဖြင့် အသစ်ထပ်ထည့်သည့် ဆောင်းပါးများကို ရယူနိုင်ပါမည်။
