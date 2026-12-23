<h1 align="center">Gridwake</h1>

<p align="center" dir="rtl"><b>עיר ניאון, 2087. הרשת כבתה. תחזירו את האור.</b></p>

<p align="center">
  <a href="https://gridwake.pages.dev"><img src="https://img.shields.io/badge/Play_now-in_your_browser-FF2E88?style=for-the-badge" alt="לשחק עכשיו בדפדפן"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>עברית</b></p>

<p align="center">
  <a href="https://gridwake.pages.dev"><img src="docs/images/demo.webp" width="800" alt="נסיעה בעיר הניאון במרדף אחרי טנדר"></a>
</p>

<div dir="rtl">

Gridwake הוא משחק תלת־ממד עם עלילה שרץ בדפדפן: אין מה להתקין ואין הרשמה. במשחק אתם Noga: טכנאות ושליחויות הן העבודה הרגילה, אבל הלילה, יחד עם ARIA, בינת העיר, אתם מחזירים לעיר את האור, רובע אחרי רובע.

## ארבע דרכי משחק

</div>

<table>
  <tr>
    <td width="50%" dir="rtl"><img src="docs/images/drive.webp" alt="משימת נהיגה"><br><b>נהיגה.</b> טנדר שליחויות עם האצה והחלקה.</td>
    <td width="50%" dir="rtl"><img src="docs/images/on-foot.webp" alt="משימה ברגל"><br><b>ברגל.</b> מנתק ומטעני מתח נגד מכונות מושחתות. המכונות נכבות, ואיש לא נפגע.</td>
  </tr>
  <tr>
    <td dir="rtl"><img src="docs/images/breach.webp" alt="חידת פריצה"><br><b>פריצות.</b> חידות צומת, צופן, זיכרון ותולעת נתונים, כשהאזעקה מתקרבת.</td>
    <td dir="rtl"><img src="docs/images/defense.webp" alt="משימת הגנה על הרשת"><br><b>הגנה על הרשת.</b> מזינים צריחים דרך עמודי חשמל ומחזיקים את תחנת המשנה מול גלי תקיפה.</td>
  </tr>
</table>

<div dir="rtl">

- **שלושה רובעים ושתים־עשרה משימות** על מפה אחת, ושש שיחות עם בחירות של אמון שמובילות לאחד משלושה סופים.
- **עבודות צד:** לוח שליחויות, קריאות שטח, משמרות רשת, פריצות מסוף ומגרש אימונים.
- **מוסך** עם שלושה טנדרים ושדרוגים, קודקס, כרטיסי הסבר, הישגים ושיאים.
- **משחקים איך שנוח:** מקלדת, עכבר, שלט או מגע; מצב סיוע, גודל טקסט וניגודיות גבוהה; עברית מימין לשמאל ואנגלית.

> **מצב:** כל העלילה כבר במשחק, ובדיקות אוטומטיות משחקות את המשימות עד הניצחון. בדיקות המשחק הידניות עוד נמשכות. השליטה במגע חדשה ועוד לא נבדקה בטלפון אמיתי.

## מקשים

| איפה | מקלדת ועכבר | שלט |
|---|---|---|
| נהיגה | ‏W / S נסיעה ובלימה, ‏A / D היגוי, רווח האצה, Shift החלקה | ההדקים נסיעה ובלימה, מקל היגוי, A האצה, X החלקה |
| ברגל | ‏WASD תנועה, עכבר כיוון, רווח או לחיצה ירי, Shift זינוק, R טעינה, E החלפה, Q מטען | מקל שמאלי תנועה, מקל ימני כיוון, A או RT ירי, X זינוק, B טעינה, RB החלפה, Y או LT מטען |
| הגנה על הרשת | חצים או עכבר בוחרים תא, רווח או לחיצה מציבים או מסירים עמוד, Shift מתחיל מיד | חצי השלט או מקל, A, X |
| משמרות רשת | רווח או לחיצה מציבים, Shift או לחיצה ימנית מסירים, R תיקון, E החלפת מבנה | ‏A, X, B, RB |
| פריצות | חצים בוחרים, רווח פותח, מסובב או מאשר, Shift מסובב חזרה, לחיצה ולחיצה ימנית | מקל או חצי השלט, A, X |
| השהיה | ‏Esc או P | ‏Start |
| תפריטים | ‏Enter בחירה, Esc חזרה | ‏A בחירה, B חזרה |

המקשים נקראים לפי המקום שלהם במקלדת, ולכן הם עובדים גם כשהמקלדת בעברית. במסך מגע האגודל השמאלי מזיז או מנהג, הצד הימני מכוון ופועל, בהגנה על הרשת בונים בהקשה, ואת החידות פותרים בהקשות.

## להריץ בעצמכם

צריך [Node.js](https://nodejs.org/) 24 ומעלה ו־[pnpm](https://pnpm.io/) 11.

</div>

```sh
pnpm install
pnpm dev        # http://127.0.0.1:5191
```

<div dir="rtl">

פירוט הבנייה והבדיקות נמצא ב[דף באנגלית](README.md#run-it-yourself). Gridwake נבנה בעזרת AI ונסקר בידי המפתח.

## פרטיות ואבטחה

השמירה נשארת בדפדפן שלכם והמשחק עצמו לא שולח דבר: [מדיניות הפרטיות](PRIVACY.he.md). לדיווח על פרצה: [`SECURITY.md`](SECURITY.md).

## רישיון

[MIT](LICENSE). ל־Three.js יש רישיון MIT משלה.

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>נוצר על ידי Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/he/projects/gridwake/">דף הפרויקט</a> · <a href="https://solvaris-website.pages.dev/he/">עוד אפליקציות, משחקים ותוספים</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  הפרויקט חינמי. אם הוא עוזר לכם, אפשר לתמוך בפיתוח שלו:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
