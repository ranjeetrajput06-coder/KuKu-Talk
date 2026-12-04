# KuKu Talk — Android Voice Calling Setup (Hindi)

Yeh Android Flutter source project hai, ready APK nahi. Do phones par real call ke liye Agora account aur HTTPS par deployed token backend zaroori hai.

## Pehle computer par
1. Flutter stable, Android Studio, Android SDK aur JDK 17 install karein.
2. ZIP extract karke `KuKu-Talk-Complete` folder Android Studio mein open karein.
3. Project root terminal mein chalayein:
   ```
   flutter create --platforms=android .
   flutter pub get
   flutter analyze
   flutter test
   ```
   `flutter create` local Flutter SDK ke hisaab se Gradle wrapper aur generated files banata hai.

## Agora backend
1. Agora Console mein project banayein; App ID aur App Certificate lein.
2. `backend/.env.example` ki copy `backend/.env` naam se banayein.
3. `.env` mein asli `AGORA_APP_ID` aur `AGORA_APP_CERTIFICATE` bharein. Certificate ko kabhi GitHub ya app code mein upload na karein.
4. Terminal:
   ```
   cd backend
   npm install
   npm test
   npm start
   ```
5. Backend ko HTTPS public hosting par deploy karein. Phone par `localhost` kaam nahi karega.

## Do phone test
1. Dono phones mein APK install karein.
2. App mein Voice Calling kholen.
3. Dono phones par same HTTPS backend URL aur same channel name dalein.
4. Dono par Start Voice Call dabayein; microphone permission allow karein.
5. Mute, Speaker aur End Call test karein.

## Is version mein nahi
Firebase Mobile OTP, Google Login, Premium Subscription/Payment aur iPhone build shamil nahi hain.
