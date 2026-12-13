# 🦉 Little Learners

Interactive Maths, English and Hindi worksheets for 6-year-olds. Every round makes a fresh 10-question worksheet. Each question has big pictures, a read-aloud button, stars and confetti. Any worksheet can also be printed for paper practice, with an answer key.

## What's inside

| Subject | Activities |
|---|---|
| **Maths** | Counting, adding with pictures, taking away, more/fewer, number caterpillar (what comes next), shapes, patterns, biggest/smallest number |
| **English** | First letter, picture → word, word → picture, missing letter, rhymes, big/small letters, tap-to-spell |
| **हिंदी** | पहला अक्षर, अक्षर → चित्र, शब्द → चित्र, चित्र → शब्द, गिनती (एक–पंद्रह), छूटा अक्षर (वर्णमाला), रंग |

- **Easy 🐣 / Tricky 🦁** levels (bigger numbers, longer words, harder choices)
- **Read-aloud** in English and Hindi, using the browser's built-in voices. On Android/Chrome, a Hindi voice is usually available. On iPhone, add one under *Settings → Accessibility → Spoken Content → Voices → Hindi*.
- **Sticker book**: the child wins a sticker for every worksheet they finish. Stickers are saved in the browser.
- **Print**: prints an A4 worksheet with name and date lines, tick boxes, and an answer key on the last page.

There is no build step and nothing to install. It's a single file: `public/index.html`.

## Put it on GitHub

```bash
cd little-learners
git init
git add .
git commit -m "Little Learners worksheets"
git branch -M main
git remote add origin https://github.com/<your-username>/little-learners.git
git push -u origin main
```

(Or create the repo on github.com and use **Add file → Upload files** to drag in the folder contents.)

## Deploy on Render

**Option A: Blueprint (uses `render.yaml`)**
1. Render dashboard → **New → Blueprint** → pick your `little-learners` repo.
2. Click **Apply**. Render will make a free Static Site.

**Option B: by hand**
1. Render dashboard → **New → Static Site** → connect the repo.
2. Build command: *(leave empty)*, or `echo "No build needed"`
3. Publish directory: `public`
4. **Create Static Site.**

Every `git push` to `main` redeploys automatically.

## Run locally

Open `public/index.html` in a browser, or run `python3 -m http.server -d public 8000` and go to http://localhost:8000.

## Adding more words

All content lives near the top of the `<script>` in `public/index.html`:
- `WORDS` for English words and their emoji
- `RHYMES` for groups of rhyming English words
- `HWORDS` for Hindi words, their emoji and first letter
- `COUNT_ITEMS` for things to count
