# Apna Payment Soundbox — Android starter project

यह Android Studio के लिए शुरुआती प्रोजेक्ट है। यह Notification Access के जरिए नोटिफिकेशन पढ़ता है और संभावित incoming payment में रकम मिलने पर Android Text-to-Speech से हिंदी में बोलता है।

## चलाने का तरीका
1. कंप्यूटर पर Android Studio (latest stable) इंस्टॉल करें।
2. इस ZIP को extract करके Android Studio में project folder खोलें।
3. Gradle sync पूरा होने दें, Android फोन USB से जोड़ें और Run दबाएँ।
4. फोन में Apna Payment Soundbox खोलें।
5. “Notification Access चालू करें” दबाकर इस ऐप की अनुमति चालू करें।

## जरूरी सीमाएँ
- यह prototype है, Paytm/PhonePe/Google Pay का आधिकारिक integration नहीं।
- यह केवल उन्हीं payment notifications को पढ़ सकता है जो संबंधित UPI ऐप Android पर दिखाता है।
- अलग-अलग बैंक/ऐप की notification भाषा अलग होती है। अभी parser साधारण है; कुछ payments छूट सकते हैं या गलत notification पढ़ी जा सकती है।
- Notification अपने आप में payment का पक्का प्रमाण नहीं है। दुकान के वास्तविक भुगतान की पुष्टि बैंक या आधिकारिक payment-provider API से करें।
- यह असली Paytm Soundbox hardware को नियंत्रित नहीं करता।
- हिंदी महिला आवाज फोन में उपलब्ध TTS voice पर निर्भर है। Android की Text-to-Speech settings में Hindi female voice चुनें/इंस्टॉल करें।
- Notification Access संवेदनशील अनुमति है। यह prototype notification text को फोन पर ही process करता है और कहीं upload नहीं करता; फिर भी केवल भरोसेमंद software को यह अनुमति दें।

यह starter source code है, तैयार APK नहीं। APK बनाने के लिए Android Studio से build करना होगा।
