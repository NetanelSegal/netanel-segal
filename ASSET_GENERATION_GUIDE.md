# מדריך הפקת נכסים ויזואליים (Asset Generation Guide)

מדריך זה מפרט את תהליך העבודה (Workflow) ליצירת נכסים ויזואליים יוקרתיים עבור אתר הפורטפוליו. המטרה היא להפוך צילומי מסך פשוטים למצגות מקצועיות (Case Studies).

---

## 🏗️ סוג 1: פרויקטים טכניים (Technical Projects)

**מטרה:** להציג את הקוד והלוגיקה בתוך הקשר מוצרי (Product context).
_דוגמאות: Trip Track, Miryam, Timeless Electronix_

### צעד אחר צעד:

1.  **לכידת מקור (Source Capture):**
    - פתחו את האפליקציה ב-Chrome.
    - השתמשו ב-`F12` (Inspect) -> `Ctrl+Shift+M` למעבר למצב Mobile.
    - בחרו מכשיר (למשל iPhone 15 Pro).
    - בתפריט שלוש הנקודות ב-DevTools, בחרו **Capture full size screenshot**.
2.  **יצירת מוקאפ (Mockup Generation):**
    - היכנסו ל-[Shots.so](https://shots.so) או [Screenlane](https://screenlane.com).
    - העלו את צילום המסך לתוך מסגרת של MacBook Pro או iPhone 15 (תלוי בפרויקט).
    - בחרו רקע (Background) מינימליסטי - גווני אפור (Glassmorphism) או צבע המותג בטשטוש.
3.  **הוספת "Eye Candy":**
    - השתמשו ב-DALL-E 3 / Midjourney ליצירת סביבת עבודה.
    - **פרומפט לדוגמה (Trip Track):**
      > "Close-up of a high-end smartphone on a rustic wooden table next to a compass and a map, blurry forest background, cinematic sunlight, 8k resolution."
4.  **תוצר סופי:**
    - שלבו את ה-Mockup מעל הרקע שנוצר ב-Figma.
    - שמרו כ-`hero.webp` בתיקיית הפרויקט.

---

## 🎨 סוג 2: פרויקטים של עיצוב ומיתוג (Design & Branding)

**מטרה:** להציג את המותג בעולם האמיתי (Tangibility).
_דוגמאות: PokeBar_

### צעד אחר צעד:

1.  **ייצוא וקטורי:**
    - ייצאו את הלוגו והאלמנטים הגרפיים מ-Illustrator/Figma כ-SVG או PNG ב-3x.
2.  **בחירת סביבה (Environment):**
    - בחרו מוקאפים פיזיים: שקיות נייר, שילוט חוץ, כרטיסי ביקור.
3.  **עבודה עם מוקאפים קיימים:**
    - השתמשו בתיקיית `D:\design\logo_mockups`.
    - פתחו את קובץ ה-PSD ב-Photoshop.
    - החליפו את ה-Smart Object בלוגו שלכם.
4.  **פרומפטים לאווירה (Atmosphere):**
    - **פרומפט לדוגמה (PokeBar):**
      > "Modern fast-casual restaurant interior, wooden furniture, tropical plants, neon sign on a concrete wall, soft evening lighting, high-end photography."
5.  **תוצר סופי:**
    - צרו גלריה של 3-4 תמונות: לוגו נקי, מוקאפ פיזי, והדמיה של המותג בחלל.

---

## 🧬 סוג 3: פרויקטים היברידיים (Hybrid: Design + Code)

**מטרה:** להראות את הקשר שבין המיתוג לקוד.
_דוגמאות: Fast Struct, Shirans_

### צעד אחר צעד:

1.  **הצגת ה-Grid:**
    - צרו צילום מסך של האתר שמשלב "מבט רנטגן" - הראו את הגריד העיצובי מעל האתר החי.
2.  **מסך מפוצל (Split Layout):**
    - בתמונה אחת (Hero), הציגו מצד אחד את הלוגו והצבעוניות (Figma) ומצד שני את הקוד או הממשק החי.
3.  **פרומפטים לסינרגיה:**
    - **פרומפט לדוגמה (Fast Struct):**
      > "A clean architectural office desk with a MacBook showing a modern website on the left and a physical architectural blue-print with a logo on the right, morning sun, minimalist aesthetic."
4.  **תוצר סופי:**
    - הדגישו את ה-"Process". הראו איך הסקיצה הפכה לאפליקציה עובדת.

---

## 🛠️ כלים מומלצים (Recommended Tools)

- **צילומי מסך:** [GoFullPage](https://gofullpage.com/)
- **מוקאפים מהירים:** [Shots.so](https://shots.so/), [Previewed.app](https://previewed.app/)
- **מוקאפים מקצועיים:** [Envato Elements](https://elements.envato.com/), [Adobe Stock](https://stock.adobe.com/)
- **שיפור תמונות:** [Magnific.ai](https://magnific.ai/) (לשדרוג רזולוציה)
- **אופטימיזציה:** [TinyPNG](https://tinypng.com/)

---

## 📏 תקנים ויזואליים (Visual Standards)

- **Hero Image:** 16:9 (לפחות 1920x1080)
- **Gallery Items:** 4:3 או 1:1
- **פורמט:** WebP (לאיזון בין איכות למשקל)
- **שמות קבצים:** `hero.webp`, `mockup-1.webp`, `logo.svg`

---

## 🎬 רשימת צילומים (Shot List)

לכל פרויקט, הוסף ידנית ל-`public/assets/projects/<project-id>/`:

1. **Screenshots:** צילומי מסך סטטיים של אזורי ה-Hero ודפי מפתח.
2. **Interaction Videos (אופציונלי):** סרטונים קצרים המציגים אינטראקציות (לחיצות, מעבר בין דפים).
3. **Viewport Modes:** תמיד להפיק גם Desktop וגם Mobile.

עדכן את הנתיבים ב-`src/data/projects.json` תחת `media` לאחר שמירת הקבצים.
