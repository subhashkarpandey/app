# ToonQlyx - 2D Cartoon Studio (Android Kotlin App)

## ऐप को APK में कैसे बदलें (Build Instructions)
1. **Android Studio** खोलें और **Open** पर क्लिक करके `ToonQlyxAndroid` फ़ोल्डर चुनें।
2. Gradle Sync पूरा होने दें (इंटरनेट चालू रखें ताकि AndroidX लाइब्रेरी डाउनलोड हो सकें)।
3. अपने फ़ोन में **USB Debugging** चालू करके कनेक्ट करें या **Build > Build Bundle(s) / APK(s) > Build APK(s)** पर क्लिक करें।
4. तैयार `app-debug.apk` को फ़ोन में इंस्टॉल करें।

## मुख्य नेटिव Android फ़ीचर्स
- **Hardware-Accelerated 2D Studio Engine**: 80 कैरेक्टर्स, 96 कपड़े, 20 एक्शन, 20 मूड, 20 VFX, और Movie Style कैमरा।
- **Native Mic & Audio Permission**: HTTPS AssetLoader के साथ लाइव वॉइस रिकॉर्डिंग और लिप-सिंक।
- **Direct Gallery Save (`MediaStore`)**: एक्सपोर्ट किया गया वीडियो सीधे फ़ोन की `Movies/ToonQlyx` गैलरी में और प्रोजेक्ट JSON `Downloads/ToonQlyx` में सेव होता है।
- **Native Text-to-Speech & File Picker**: फ़ोन की गैलरी से इमेज, ऑडियो और JSON लोड करने की सुविधा।
