# תשובות — שיעורי בית 7

## 1. chart לעומת release

chart הוא התבנית והקבצים של האפליקציה, כגון [helm/shoplist/](/C:/Users/user1/Documents/Lali/DEVOPS/devops-2027-shoplist/helm/shoplist/). release הוא התקנה חיה של אותו chart ב-cluster. בשיעור התקנו את ה-chart פעם בשם `shop` ב-namespace `shop`.

## 2. למה הסרנו namespace.yml

ה-namespace נשלט על ידי Helm באמצעות `--create-namespace` ו-`-n`. במקום קובץ קבוע, כל resource משתמש ב-`{{ .Release.Namespace }}`, כך שה-chart יכול להתקין לאותו namespace שמבקשים בזמן ההתקנה.

## 3. מאיפה הגיעו הערכים ב-values-big

[values-big.yaml](/C:/Users/user1/Documents/Lali/DEVOPS/devops-2027-shoplist/helm/shoplist/values-big.yaml) כולל רק overrides ל-backend ול-stats. הערכים שלא מופיעים בו, כמו nodePort ו-image, נטענים מ-[values.yaml](/C:/Users/user1/Documents/Lali/DEVOPS/devops-2027-shoplist/helm/shoplist/values.yaml), ו-Helm ממזג אותם על הערכים שניתנו בקובץ הגדול.

## 4. למה האפליקציה עבדה כשה-backend-image היה שבור

הרכיבים שכבר רצו נשארו פועלים. Deployment החדש מנסה ליצור pod נוסף אך Pod קיים לא מוחלף כי התקלה היא image שלא קיים. frontend נשאר מחובר ל-backend Service ולכן האפליקציה יכולה להמשיך לעבוד.

## 5. למה נשארו 4 revisions אחרי rollback

rollback אינו מוחק את ההיסטוריה והוא עצמו יוצר revision חדש. לכן מתקבלות 4 revisions: install, upgrade גדול, upgrade שבור ו-rollback כסיום החדש.

## 6. מה היה קורה ל-PVC בלי keep

ללא `helm.sh/resource-policy: keep`, uninstall היה מוחק את ה-PVC ואת הנתונים השמורים עליו, ולכן המוצרים לא היו נשארים לאחר התקנה מחדש.

## 7. typo ב-values ללא שגיאה

כשה-key לא קיים, Helm בדרך כלל יחיל ערך ריק ולא ייתן שגיאה. התוצאה עשויה להיות deployment לא תקין או שורה ריקה. מגלה זאת ב-`helm template`, ב-`helm lint`, או בחיפוש השגוי ב-output וב-pods.

## 8. התנהגות Postgres מעל מגבלות הזיכרון וה-CPU

אם Postgres משתמש ביותר מ-512Mi, Kubernetes יסיים את ה-container לפי מגבלת הזיכרון והוא עלול להיות restarted. אם הוא משתמש ביותר מ-limited CPU אחד, הוא יוגבל ולהיות throttled, אך לא ייסגר אוטומטית. זה מראה שזיכרון הוא מגבלה קשה ואילו CPU הוא מגבלה של חלוקת זמן המעבד.

## 9. למה גיבוי הוא CronJob

גיבוי הוא פעולה מחזורית ולא שירות תמידי. Deployment ישמור pods רצים כל הזמן, בעוד CronJob יוצר Job רק בזמן מוגדר ומפסיק אותו אחרי העבודה.
