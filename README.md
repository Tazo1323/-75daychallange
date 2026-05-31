# -75 Day Challenge App

## ტელეფონში დაყენება

აპი ტელეფონში დაყენდება მაშინ, როცა ფაილი HTTPS-ზე იქნება ატვირთული.

1. ატვირთე ეს ფაილები ერთ საქაღალდედ:
   - `75-day-challenge.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `firebase-config.js`
   - `assets/`
2. გახსენი ატვირთული ლინკი ტელეფონში.
3. iPhone: Safari -> Share -> Add to Home Screen.
4. Android: Chrome -> Install app ან Add to Home screen.

## Live რეჟიმი

Live რეჟიმისთვის საჭიროა Firebase Firestore.

1. შექმენი Firebase project.
2. დაამატე Web app.
3. ჩართე Firestore Database.
4. Firebase web config ჩასვი `firebase-config.js` ფაილში.
5. ატვირთე ფაილები HTTPS hosting-ზე.

ამის შემდეგ ყველას ერთსა და იმავე ლინკზე ექნება საერთო მონაცემები და მონიშვნები Live რეჟიმში შეიცვლება.

## სანამ Firebase არ არის ჩართული

აპი მაინც მუშაობს, მაგრამ მონაცემები ინახება მხოლოდ იმ ტელეფონში, სადაც გაიხსნა.
