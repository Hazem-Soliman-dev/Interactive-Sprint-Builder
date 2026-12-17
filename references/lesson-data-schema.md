# Unified Lesson Data Schema (`/build` and `/merge`)

Store all lesson content inside `<script id="lesson-data" type="application/json">` cleanly separated from the rendering engine. This guarantees `/build` lessons and `/merge` multi-chapter courses share one deterministic contract.

## 1. Single-Lesson JSON Contract (`/build`)

```json
{
  "courseTitle": { "en": "Algo", "ar": "Algo" },
  "courseMark": { "en": "Lab", "ar": "Lab" },
  "chapterId": "01",
  "chapterTitle": { "en": "01. Foundations", "ar": "01. الأساسيات" },
  "lessonIndex": 1,
  "chapterLessonCount": 4,
  "lessonId": "big-o-notation",
  "lessonTitle": { "en": "Big-O Notation", "ar": "تدوين Big-O" },
  "codePanelMode": "pseudocode",
  "codeTitle": { "en": "Pseudocode", "ar": "الكود التوضيحي" },
  "pseudocode": [
    { "line": 1, "indent": 0, "isHead": true, "html": "first(a):" },
    { "line": 2, "indent": 4, "html": "<span class=\"tok-kw\">return</span> a[0]" },
    { "line": 3, "indent": 0, "html": " " },
    { "line": 4, "indent": 0, "isHead": true, "html": "search(a, x):" },
    { "line": 5, "indent": 4, "html": "<span class=\"tok-kw\">repeat</span>: check middle, keep one half" }
  ],
  "rightCardType": "facts",
  "factsTitle": { "en": "Steps taken", "ar": "عدد الخطوات" },
  "steps": [
    {
      "id": 1,
      "label": { "en": "Count steps, not seconds", "ar": "عدّ الخطوات مش الثواني" },
      "tag": { "en": "Concept", "ar": "مفهوم" },
      "title": { "en": "Count steps, not seconds", "ar": "عدّ الخطوات مش الثواني" },
      "paragraphs": {
        "en": [
          "How fast is an algorithm? Seconds depend on the machine. So instead we count <strong>steps</strong>, and ask how that count depends on the size of the input, <em>n</em>.",
          "Here are four kinds of algorithm working on 2 items. Each block is one step of work."
        ],
        "ar": [
          "إزاي نقيس سرعة الخوارزمية؟ الثواني بتتغير من جهاز للتاني، عشان كده بنعدّ <strong>الخطوات (steps)</strong> وعلاقتها بحجم المدخلات <em>n</em>.",
          "قدّامك 4 أنواع خوارزميات شغالة على عنصرين، وكل مكعب بيمثل خطوة عمل واحدة."
        ]
      },
      "note": {
        "eyebrow": { "en": "Notice", "ar": "لاحظ" },
        "text": {
          "en": "On small inputs almost anything is fast. The differences show when n grows.",
          "ar": "مع المدخلات الصغيرة كل الخوارزميات بتبان سريعة؛ الفرق الحقيقي بيظهر لما n تكبر."
        }
      },
      "focusLines": [1, 2],
      "facts": [
        { "key": "O(1)", "sub": { "en": "constant", "ar": "ثابت" }, "val": "1", "state": "best" },
        { "key": "O(log n)", "sub": { "en": "logarithmic", "ar": "لوغاريتمي" }, "val": "1" },
        { "key": "O(n)", "sub": { "en": "linear", "ar": "خطي" }, "val": "2" },
        { "key": "O(n²)", "sub": { "en": "quadratic", "ar": "تربيعي" }, "val": "4", "state": "active" }
      ],
      "factsNote": { "en": "Steps for n = 2 items.", "ar": "عدد الخطوات عند n = 2 عنصر." },
      "diagram": {
        "sceneId": "step-1",
        "highlight": ["plat-o1", "plat-on2"],
        "coralTag": "n = 2",
        "packets": []
      }
    }
  ],
  "cheatsheet": [
    {
      "badge": "O(1)",
      "title": { "en": "Constant Time", "ar": "وقت ثابت" },
      "formula": "T(n) = c",
      "summary": { "en": "Same step count regardless of input size.", "ar": "نفس عدد الخطوات مهما زاد حجم المدخلات." },
      "stepIndex": 0
    }
  ]
}
```

## 2. Code-Project Walkthrough Extension (`codePanelMode: "files"`)

When explaining a real codebase, set `"codePanelMode": "files"`, include verbatim files in `files` and `fileOrder`, and attach `codeFocus` per step so the dark Code Panel renders file tabs, active line spotlighting, auto-scroll, and cross-file jump chips:

```json
{
  "codePanelMode": "files",
  "fileOrder": ["OrderLine.java", "Product.java"],
  "files": {
    "OrderLine.java": "public class OrderLine {\n  // full verbatim source\n}",
    "Product.java": "public class Product {\n  // full verbatim source\n}"
  },
  "steps": [
    {
      "codeFocus": {
        "primary": "OrderLine.java",
        "isError": false,
        "highlights": {
          "OrderLine.java": { "lines": [12, 13, 14], "tag": { "en": "Delegates to Product", "ar": "نداء على Product" } },
          "Product.java": { "lines": [21, 22], "tag": { "en": "Returns unit price", "ar": "يرجّع السعر" } }
        }
      }
    }
  ]
}
```

## 3. Memory / State Table Extension (`rightCardType: "memory"`)

When a lesson teaches pointers, linked lists, caches, or database rows instead of scalar facts, set `"rightCardType": "memory"` and provide per-step table rows:

```json
{
  "rightCardType": "memory",
  "memoryTitle": { "en": "In memory", "ar": "في الذاكرة" },
  "memoryPointer": { "label": "head", "addr": "0x2C" },
  "memoryColumns": { "en": ["Address", "Value", "Next", "Order"], "ar": ["العنوان", "القيمة", "التالي", "الترتيب"] },
  "memoryRows": [
    { "addr": "0x2C", "value": "10", "next": "0x14", "order": "1", "state": "here" },
    { "addr": "0x14", "value": "45", "next": null, "order": "2", "state": "" }
  ]
}
```

## 4. Multi-Chapter Merge Schema (`/merge`)

`/merge` groups extracted lessons by `chapterId` into `COURSE_DATA`:

```json
{
  "courseTitle": { "en": "Course Name", "ar": "اسم الكورس" },
  "courseMark": { "en": "Lab", "ar": "Lab" },
  "chapters": [
    {
      "id": "01",
      "title": { "en": "01. Foundations", "ar": "01. الأساسيات" },
      "lessons": [ /* array of single-lesson objects */ ]
    }
  ]
}
```

- **Legacy Compatibility**: When merging older `/build-d` HTML files that use `moduleId`/`moduleTitle`/`kpis`/`body`/`keyIdea`, map `moduleId -> chapterId`, `moduleTitle -> chapterTitle`, `body -> paragraphs`, `keyIdea -> note.text`, and `kpis -> facts` automatically without altering the author's prose.
- **Persistence Keys**: Store completed lesson IDs in `localStorage` under `'lab_done_<courseSlug>'`, theme under `'t'` (`light`/`dark`), and language under `'l'` (`en`/`ar`), all wrapped in `try/catch`.
