# Plate – AI calorie tracker (English / العربية)

Describe a meal or snap a photo, and Google Gemini estimates calories and macros. Includes a daily log, a calorie-goal calculator, full Arabic (right-to-left) support, and runs as an installable iPhone web app. Data stays on your device.

## Put it on your iPhone
1. Create a new **public** GitHub repo and upload all files in this folder to the root (replace the old ones if updating).
2. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
3. After a minute, open `https://YOUR-USERNAME.github.io/YOUR-REPO/` in **Safari** on your iPhone.
4. Tap **Share → Add to Home Screen**.
5. Open the app → **Settings**, paste your Gemini API key (free at https://aistudio.google.com/apikey), and save.

## Notes
- The key is stored only in your phone's browser storage and sent only to generativelanguage.googleapis.com.
- Uses the Gemini Interactions API. The model is chosen automatically (newest Flash-Lite/Flash your key can use, starting from `gemini-3.5-flash-lite`) and switches by itself if Google retires one. You can pin a model in Settings.
- If a Gemini model is overloaded or retired, the app retries once and then automatically switches to the next-best model (Flash-Lite models are preferred).
- Photo calorie estimates are approximate.

## Features
- Meals are grouped into Breakfast, Lunch, Dinner, Snacks and Drinks. Pick the meal when adding; AI puts beverages under Drinks automatically and you can change any item's category.
- Set your daily calorie goal manually (Goal tab, or tap the goal on the Today screen), or use the BMR calculator (Mifflin-St Jeor, Harris-Benedict, or Katch-McArdle with body fat %).
- **Weight tab:** log your weight by date, set a goal weight, and see a progress ring plus a chart with a dotted forecast line to your goal. The forecast uses your daily calorie goal and activity level (recalculating your burn as you lose weight) and compares it with your actual pace from your logs.
