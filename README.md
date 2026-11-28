# Storm Drop כאפליקציה (חינם)

בחבילה: index.html (המשחק), manifest.webmanifest, sw.js (עבודה בלי אינטרנט אחרי הטעינה הראשונה) ואייקונים.

## דרך א׳: אפליקציה על המסך הבית, מהטלפון בלבד, בלי מחשב (מומלץ)
1. פותחים חשבון חינם באתר github.com.
2. New repository, נותנים שם (למשל storm-drop), מסמנים Public ויוצרים.
3. בדף של המאגר: Add file ואז Upload files. מעלים את כל הקבצים מהתיקייה storm-drop-app (index.html, manifest.webmanifest, sw.js ושני קבצי ה-png) ולוחצים Commit.
4. Settings ואז Pages. תחת Branch בוחרים main ו-/ (root) ולוחצים Save.
5. אחרי דקה-שתיים מופיעה כתובת: https://השם-שלך.github.io/storm-drop/ . פותחים אותה ב-Chrome בטלפון.
6. בתפריט של Chrome (שלוש נקודות) בוחרים Install app או Add to Home screen.
האייקון מופיע במסך הבית, והמשחק נפתח במסך מלא ולרוחב, בלי שורת כתובת.

חלופות חינמיות לאחסון: Cloudflare Pages או Netlify. אותו רעיון, מעלים את אותה תיקייה.

## דרך ב׳: קובץ APK אמיתי (צריך מחשב, חינם)
דרוש Node.js ו-Android Studio (שניהם חינמיים). בתיקייה חדשה:

    npm init -y
    npm i @capacitor/core @capacitor/cli @capacitor/android three@0.128.0
    mkdir www
    cp -r storm-drop-app/* www/
    cp node_modules/three/build/three.min.js www/
    sed -i 's#https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js#three.min.js#' www/index.html
    npx cap init "Storm Drop" com.example.stormdrop --web-dir www
    npx cap add android
    npx cap sync
    npx cap open android

ב-Android Studio: Build ואז Build APK(s). את ה-APK מעבירים לטלפון ומתקינים (צריך לאשר התקנה ממקור לא ידוע).

## מה לא עובד מחוץ ל-Claude
מצב האונליין עובד רק כשהמשחק נפתח מתוך Claude. באפליקציה עצמאית יופיע שם "אונליין לא זמין", ושאר המשחק עובד רגיל מול בוטים. האונליין נשען על יכולת של Claude ולא על שרת שלי.
ההתקדמות (סקינים, מטבעות, באטל פס) נשמרת בטלפון ונפרדת מזו שבתוך Claude.

## עדכון גרסה
אחרי שמחליפים את index.html, משנים בקובץ sw.js את stormdrop-v1 ל-stormdrop-v2 כדי שהטלפון יטען את הגרסה החדשה.
