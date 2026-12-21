<p align="center"><img src="assets/banner.png" alt="Contractor Bill of Quantities System" width="100%"></p>

<p align="center"><b>Quantities calculated from the building plans, in code. Every number with a source. No guessing.</b></p>

<p align="center">
<img src="https://img.shields.io/badge/status-in%20use%20(v0.2)-2ea44f" alt="status: in use">
<img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Python%203.12-3776AB?logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Excel%20export-217346?logo=microsoftexcel&logoColor=white" alt="Excel export">
</p>

<p align="center"><a href="#he"><b>עברית</b></a> · <a href="#english"><b>English</b></a></p>

<a id="he"></a>
<div dir="rtl">

## בקצרה

| | |
|---|---|
| **הלקוח** | קבלן בנייה (שם הלקוח חסוי) |
| **התפקיד שלי** | אפיון דרישות, הגדרת הכללים, פיתוח והתקנה |
| **קלט** | תוכניות הבנייה של הפרויקט: קובצי PDF ו-DWG, עד מאות בפרויקט |
| **פלט** | כתב כמויות לפרקים 01–12, עם יצוא לאקסל |
| **סטטוס** | גרסה 0.2, מותקנת על המחשב במשרד הקבלן |

## האתגר העסקי

כדי להכין כתב כמויות צריך לקרוא עשרות ומאות תוכניות הנדסיות ולמדוד ידנית תקרות, כלונסאות, קורות ושטחים. זה לוקח ימים, טעות קטנה בקריאה עולה הרבה כסף, וקשה לדעת מאיפה הגיע כל מספר.

## הפתרון

מערכת שמפענחת את תוכניות הבנייה ומחשבת את הכמויות **אוטומטית**, לפי כללי העבודה של הקבלן עצמו. לכל כמות נשמרים הנוסחה והמקור (קובץ, עמוד, תווית), כך שאפשר לבדוק כל מספר.

כשאי אפשר לקבוע משהו בוודאות, המערכת לא מנחשת. היא שואלת את הקבלן שאלה ממוקדת, עם תמונה של האזור הרלוונטי והצעה לתשובה עם המקור שלה.

**ה-AI רק מציע, אדם מאשר.** ה-AI יכול להציע, למשל, איך לקרוא גופן לא מוכר בשרטוט. הוא אף פעם לא מייצר מספר, ושום דבר לא נשמר בלי אישור של אדם.

## יכולות מרכזיות

- **קריאת תוכניות PDF ו-DWG:** טקסט, עיגולים וטקסט שמצויר כקווים (גופני SHX), כולל טקסט אנכי ואלכסוני
- **מדידת שטחי תקרות** מהתוויות של המהנדס, בניכוי פתחים ועם בדיקת השארית עד 3%
- **כלונסאות** מ-DWG או מ-PDF, עם קוטר, אורך ומפלס
- **קנה מידה שנמדד מקווי המידה** ולא נלקח מהכיתוב
- **37 כללי העבודה של הקבלן כקוד,** לכל כלל ערך, תחום חל ומקור
- **מסך שאלות ותשובות:** כל הפריטים הפתוחים בטבלה אחת, עם תשובה מוצעת ומקור, ואישור בלחיצה
- **יצוא לאקסל:** מימין לשמאל, נוסחאות אקסל לסיכום כל פרק, צבעי סטטוס (חסר / לבדיקה) והשוואה למספרים של הקבלן
- **חישוב מחדש:** הרצה של כל החישובים עם הקוד העדכני, תוך שמירה על ערכים שהוקלדו או אושרו

## איך זה עובד

```mermaid
flowchart LR
    A[תוכניות בנייה<br/>PDF · DWG] --> B[קוראים<br/>טקסט · עיגולים · גופני קווים]
    B --> C[מדידה<br/>תקרות · כלונסאות · קורות · קנה מידה]
    R[כללי הקבלן<br/>a1–a37 כקוד] --> D
    C --> D[חישוב כמויות<br/>נוסחה + מקור]
    D --> Q{בטוח?}
    Q -- כן --> E[כתב כמויות]
    Q -- לא --> F[שאלה ממוקדת<br/>עם תמונה והצעה]
    F -- אושר --> E
    E --> X[יצוא לאקסל]
```

## הערך העסקי

- **הרבה פחות קריאה ומדידה ידנית** של תוכניות
- **אפשר להתחקות אחרי כל מספר** עד לקובץ, לעמוד ולתווית
- **הקבלן נשאר בשליטה:** פריטים לא ודאיים הופכים לשאלות ברורות ולא להנחות סמויות
- **הידע נשמר:** אפשר לשמור תשובות ככללי קבלן, והן לא נשאלות שוב בפרויקט הבא

## צילומי מסך

<p align="center"><img src="screenshots/bill-of-quantities.png" alt="כתב כמויות עם השוואה למספרי הקבלן" width="90%"></p>
<p align="center"><i>כתב כמויות: לכל פריט כמות, מחיר, סטטוס והשוואה למספרים של הקבלן</i></p>

<p align="center"><img src="screenshots/contractor-rules.png" alt="כללי העבודה של הקבלן" width="90%"></p>
<p align="center"><i>כללי העבודה של הקבלן: לכל כלל ערך, תחום חל, סוג ומקור</i></p>

> השמות, הכתובות והסכומים בצילומי המסך הם נתוני דוגמה.

## טכנולוגיות

צד לקוח: React 18 · Vite · TypeScript · עברית מימין לשמאל
צד שרת: FastAPI · Python 3.12 · קריאת PDF ו-DWG · יצוא לאקסל
התקנה: מקומית על מחשב אחד במשרד, בלי ענן

> **חיסיון:** הריפו הזה הוא סיפור לקוח (case study). קוד הייצור והתוכניות של הלקוח פרטיים.

</div>

---

<a id="english"></a>

## At a glance

| | |
|---|---|
| **Client** | Construction contractor (name withheld) |
| **My role** | Requirements, rules modeling, development and installation |
| **Input** | A project's building plans: PDF and DWG files, up to hundreds per project |
| **Output** | Bill of quantities for chapters 01–12, exported to Excel |
| **Status** | Version 0.2, installed on the contractor's office computer |

## The business challenge

Preparing a bill of quantities means reading dozens or hundreds of engineering drawings and measuring slabs, piles, beams and areas by hand. It takes days, small reading mistakes become expensive, and it is hard to trace where each number came from.

## The solution

A system that reads the plans and calculates the quantities **in code**, according to the contractor's own working rules. Every quantity comes with its formula and its source (file, page, label).

When something cannot be determined with certainty, the system does not guess: it asks the contractor a focused question, with an image of the relevant area and a suggested answer with its source.

**AI only suggests, a person approves.** AI may suggest, for example, how to read an unfamiliar drawing font. It never produces a number, and nothing is saved without a person's approval.

## Key capabilities

- **Reads PDF and DWG plans:** text, circles and text drawn as lines (SHX fonts), including vertical and diagonal text
- **Slab area measurement** from the engineer's labels, with openings deducted and the remainder checked down to 3%
- **Piles** read from DWG or PDF, with diameter, length and level
- **Scale measured from the dimension lines** rather than taken from the caption
- **The contractor's 37 working rules as code,** each with a value, a scope and a source
- **Questions and answers screen:** every open item in one table, with a suggested answer and its source, approved with one click
- **Excel export:** RTL, Excel formulas for totals per chapter, status colors (missing / to check), and a comparison with the contractor's own figures
- **Recalculate:** rerun all calculations with the latest code, keeping values that were typed or approved

## How it works

```mermaid
flowchart LR
    A[Building plans<br/>PDF · DWG] --> B[Readers<br/>text · circles · line fonts]
    B --> C[Measurement<br/>slabs · piles · beams · scale]
    R[Contractor rules<br/>a1–a37 as code] --> D
    C --> D[Quantity calculation<br/>formula + source]
    D --> Q{Certain?}
    Q -- yes --> E[Bill of quantities]
    Q -- no --> F[Focused question<br/>with image & suggestion]
    F -- approved --> E
    E --> X[Excel export]
```

## Business value

- **Far less manual reading and measuring** of drawings
- **Every number is traceable** to a file, a page and a label
- **The contractor stays in control:** uncertain items become clear questions, not hidden assumptions
- **Knowledge is kept:** answers can be saved as contractor rules and are not asked again in the next project

## Screenshots

<p align="center"><img src="screenshots/bill-of-quantities.png" alt="Bill of quantities with the comparison to the contractor's figures" width="90%"></p>
<p align="center"><i>Bill of quantities: each item with its quantity, price, status and the comparison to the contractor's own figures</i></p>

<p align="center"><img src="screenshots/contractor-rules.png" alt="Contractor working rules" width="90%"></p>
<p align="center"><i>The contractor's working rules: each with a value, a scope, a type and a source</i></p>

> Names, addresses and amounts in the screenshots are sample data.

## Tech stack

Front end: React 18 · Vite · TypeScript · Hebrew RTL
Back end: FastAPI · Python 3.12 · PDF and DWG reading · Excel export
Deployment: local installation on one office computer, no cloud

---

> **Confidentiality:** this repository is a case study. The production code and the client's plans are private.

**Revital Ben Moshe** · AI Business Solutions · [GitHub](https://github.com/Revital-Ben-Moshe) · revitalbm01@gmail.com
