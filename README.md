# פרויקטים ויזואליים

אתר סטטי (GitHub Pages) עם שני פרויקטים:

- **[מחולל כרטיסי ברכה](index.html)** — עיצוב כרטיס ברכה: טקסט, צורות, מדבקות, תמונות, ציור חופשי, והורדה כתמונת PNG.
- **[מבוך החיפוש](maze-race.html)** — מירוץ בין BFS, DFS ו-Dijkstra על אותו מבוך.

## איך מפרסמים ב-GitHub Pages

הפרסום אוטומטי: בכל דחיפה לענף `master` רץ ה-workflow
`.github/workflows/deploy-pages.yml` ומעלה את האתר.

הגדרה חד-פעמית:
1. ב-GitHub: Settings → Pages → Source: **GitHub Actions** → Save.
2. אחרי דקה האתר זמין בכתובת: `https://<שם-המשתמש>.github.io/<שם-המאגר>/`

הדף הראשי הוא `index.html` (מחולל הכרטיסים), והמבוך זמין בכתובת `.../maze-race.html`.
