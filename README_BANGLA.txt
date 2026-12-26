SCB CONTROL CENTER — GitHub → Railway সহজ Deploy

এই প্যাকেজে Website + Backend একই Railway service-এ রাখা হয়েছে, যাতে আলাদা Static Website-এ Backend URL বসানো, API POST করা বা কোড এডিট করতে না হয়। Railway Deploy হলে একই Public Domain-এ Dashboard ও API চলবে।

তোমার করণীয়:
1) পুরো scb-oneclick ফোল্ডারের ভেতরের ফাইল GitHub repository-তে Upload করো।
2) Railway → New Project → Deploy from GitHub Repo → এই Repository বেছে Deploy করো।
3) Railway Service → Settings → Volumes → Add Volume → Mount Path `/data` করে Save করো। এই একবারের Volume সেটআপ জরুরি; না হলে Deploy/Restart হলে ইউজারনেম-পাসওয়ার্ড ও সেটিংস স্থায়ী থাকবে না।
4) Railway Service → Networking → Generate Domain চাপো।
5) তৈরি হওয়া HTTPS website খুললেই প্রথমবার Username ও Password তৈরির ফর্ম আসবে। Username ও ১২+ অক্ষরের Password দাও। এই প্রথম Admin account `/data/scb-state.json`-এ hash আকারে সেভ হবে। পরেরবার একই Username/Password দিয়ে Login করবে।

কোনো API POST request, Terminal command, Environment Variable বা source code edit করতে হবে না। শুধু GitHub upload, Railway Deploy, একবার Volume ও Domain তৈরি, তারপর Website-এর first-run form.

সীমাবদ্ধতা (সৎভাবে):
- এই build-এ প্রথম Admin setup/login, persistent profile creation, dashboard, AFK/Mob settings storage আছে।
- Bot-এর বাস্তব Minecraft connection, Auto Jump/Auto Food/Mob automation এখনো যুক্ত নয়। Settings toggle-গুলো বর্তমানে configuration save করে মাত্র।
- Full Minecraft GUI/Mouse/Keyboard browser streaming এই package-এ নেই; এর জন্য আলাদা GUI-capable VPS, বৈধভাবে authenticated Minecraft installation এবং remote streaming service দরকার।
- Offline/cracked account creation বা authentication bypass নেই। Server-এর নিয়ম মেনে এবং অনুমোদিত অ্যাকাউন্ট দিয়ে ব্যবহার করতে হবে।

নিরাপত্তা:
- Password hash করা হয়; plain text-এ সেভ হয় না।
- প্রথম Admin তৈরি হওয়ার পর setup বন্ধ হয়ে যায়।
- `/data` Volume-এ state persist হয়। Volume backup রাখবে।
