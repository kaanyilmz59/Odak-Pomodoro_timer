[Türkçe]

Bu uygulama birden fazla zamanlayıcı modu içerir ve popüler bir zaman yönetimi tekniği olan Pomodoro zamanlayıcısının daha pratik bir versiyonudur. Ders çalışırken ya da bir göreve odaklanırken verimli kalmana yardımcı olur.

> 📱 Android sürümü geliştirme aşamasındadır ve yakında Google Play'de yayınlanacaktır.

## PC Kurulumu

1. [Node.js](https://nodejs.org) indirip kur.
2. Terminali aç ve `node -v` yazarak kurulumu kontrol et.
3. PowerShell script hatası alırsan `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` komutunu çalıştır.
4. `npm install -g pnpm` komutuyla pnpm'i kur.
5. (İsteğe bağlı) `npm install -g npm@latest` komutuyla npm'i güncelle.
6. İndirdiğin proje klasörünü bul ve yolunu yaz, örneğin: `cd path/to/pomodoro-timer-app`.
7. `dir` yazarak doğru klasörde olduğunu kontrol et. Listede `package.json` dosyasını görmelisin.
8. `pnpm install` komutuyla bağımlılıkları yükle.
9. `pnpm dev` komutuyla uygulamayı başlat.
10. Tarayıcıda http://localhost:3000 adresini aç, uygulama çalışmaya başlayacaktır.


[English]


This application includes multiple timer modes and is a more practical version of the Pomodoro timer, a popular time management technique that helps you work productively while studying or focusing on a task.

> 📱 Android version is in progress and will be available on Google Play soon.

## PC SETUP
1. Download and install [Node.js](https://nodejs.org).
2. Open a terminal and check the installation by typing `node -v`.
3. If you get a PowerShell script error, run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.
4. Install pnpm with `npm install -g pnpm`.
5. (Optional) Update npm with `npm install -g npm@latest`.
6. Locate the downloaded project folder and enter its path, for example: `cd path/to/pomodoro-timer-app`.
7. Check that you are in the right folder by typing `dir`. You should see `package.json` in the list.
8. Install dependencies with `pnpm install`.
9. Start the app with `pnpm dev`.
10. Open http://localhost:3000 in your browser and the app will start running.
