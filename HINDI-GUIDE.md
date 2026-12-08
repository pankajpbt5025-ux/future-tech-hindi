# वेबसाइट को Google पर लाने की गाइड (हिंदी)

## 1. वेबसाइट ऑनलाइन करें
`index.html`, `robots.txt`, `sitemap.xml` और `.well-known` फोल्डर को किसी होस्टिंग पर डालें, जैसे GitHub Pages, Netlify, Vercel या Cloudflare Pages। फिर सभी फाइलों में `YOUR-DOMAIN.com` की जगह अपना असली डोमेन लिखें।

## 2. Google पर दिखाने के लिए
1. https://search.google.com/search-console खोलें और अपना डोमेन जोड़ें।
2. वहाँ मिला verification टोकन `index.html` में `YOUR_GOOGLE_VERIFICATION_TOKEN` की जगह डालें।
3. Sitemap के रूप में `https://आपका-डोमेन/sitemap.xml` जमा करें।
4. "URL Inspection" में होमपेज डालकर "Request Indexing" दबाएँ। Google पर आने में कुछ दिन लग सकते हैं।

## 3. YouTube और Instagram जोड़ना
`index.html` में `YOUR_CHANNEL` और `YOUR_INSTAGRAM` की जगह अपने असली लिंक डालें। ये लिंक `sameAs` में भी हैं, इससे Google आपकी साइट को आपके चैनल और प्रोफाइल से जोड़ता है।

## 4. SHA Fingerprint के बारे में सच
- YouTube और Instagram कोई SHA fingerprint नहीं देते। SHA-1 और SHA-256 आपके **अपने Android ऐप** की signing key से बनती हैं।
- अगर आपका अपना ऐप है, तो ये कमांड चलाएँ:
  `keytool -list -v -keystore आपकी-फाइल.jks -alias आपका-alias`
  Play Store में हो तो Play Console, "App signing" में SHA मिलती है।
- SHA-256 को `.well-known/assetlinks.json` में डालें, ताकि ऐप आपकी साइट के लिंक खोल सके।
- Firebase या Google Sign-In के लिए SHA-1 और SHA-256 को Firebase Console, "Project settings", "Your apps" में जोड़ें।
- `site-config.json` में YouTube और Instagram वाले खानों में अपनी वैल्यू भरकर रख सकते हैं।
- कभी भी अनुमान से या दूसरों की fingerprint न डालें, और keystore या पासवर्ड किसी को न दें।

## 5. अपने Android ऐप की SHA निकालना (आसान तरीका)
- Android Studio के टर्मिनल में चलाएँ: `./gradlew signingReport` । इसमें debug और release दोनों की SHA-1 और SHA-256 दिखती हैं।
- Play Store पर ऐप है तो Play Console, "Setup", "App signing" में असली (release) SHA मिलती है। लाइव ऐप के लिए यही वाली डालें।
- मिली SHA को `site-config.json` के "app" में और SHA-256 को `.well-known/assetlinks.json` में डालें।

## 6. + (प्लस) से नया प्लेटफ़ॉर्म जोड़ना
- अपनी साइट को `https://आपका-डोमेन/#edit` पर खोलें। आम दर्शकों को + बटन नहीं दिखता।
- + दबाएँ, नाम और लिंक भरें (Android package और SHA वैकल्पिक हैं) और "जोड़ें" दबाएँ।
- नीचे बना कोड कॉपी करके `site-config.json` के "platforms" में पेस्ट करें और साइट की फाइल दोबारा अपलोड करें। (ब्राउज़र में जोड़ा गया बटन सिर्फ उसी समय के लिए दिखता है, पक्का रखने के लिए `index.html` में भी लिंक जोड़ें।)

## 7. लोगो
`logo.svg` (असली क्वालिटी), `logo-512.png` (Play Store और शेयर), `logo-192.png` और `logo-48.png` (आइकन) साइट में लगे हैं। यही लोगो Android ऐप आइकन के लिए भी इस्तेमाल कर सकते हैं।
