# DIMUWA Shop Bot — Render Free එකට දාන විදිහ

Railway වෙනුවට Render free hosting එකේ bot එක run කරන විදිහ. Card එකක් ඕන නැහැ.

## කලින් කරන්න ඕන එක

⚠️ **Railway එකෙයි Render එකෙයි bot දෙකම එකම number එකෙන් (0740325746) එකවර run කරන්න එපා.**
දෙකම run වුණොත් එකක් අනිත් එක log out කරනවා. Render එකට දාන්න කලින් Railway service එක stop කරන්න (නැත්තම් delete කරන්න).

## Step 1 — Files ටික GitHub එකට දාන්න

Zip එකේ තියෙන files ටික ඔක්කොම GitHub repo එකේ (`dimuwatoolbot`) root එකට දාන්න
(folder එකක් ඇතුළට දාන්න එපා):

- `index.js`
- `package.json`
- `index.html`
- `render.yaml` ← අලුතෙන් ආපු එක, මේකත් අනිවාර්යයෙන් දාන්න
- `README.md`, `README-RENDER.md`, `bot-replies.md` (තියෙන එක හොඳයි, අත්‍යවශ්‍ය නැහැ)

## Step 2 — Render account එක හදන්න

1. https://render.com එකට යන්න.
2. **Get Started / Sign Up** → **GitHub** වලින් sign up වෙන්න (card එකක් ඉල්ලන්නේ නැහැ).
3. Render එකට GitHub repo එක බලන්න permission ඉල්ලුවොත් **Authorize** කරන්න.

## Step 3 — Web Service එක හදන්න

1. Dashboard එකේ **New +** → **Web Service**.
2. **Connect a repository** වලින් `dimuwatoolbot` repo එක තෝරන්න → **Connect**.
3. Settings ටික මෙහෙම දාන්න:
   - **Name:** `dimuwatoolbot` (මේ නමින් තමයි link එක හැදෙන්නේ)
   - **Region:** Singapore (ළඟම එක)
   - **Branch:** `main`
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type / Plan:** **Free**
4. යටින් **Advanced** ඇරලා **Health Check Path** එකට `/health` දාන්න.
5. **Create Web Service** ඔබන්න.

(නැත්තම් **New +** → **Blueprint** වලින් repo එක දුන්නම `render.yaml` එකේ settings ඔක්කොම auto එනවා.)

## Step 4 — Deploy වෙනකම් ඉන්න

- Deploy එකට විනාඩි කිහිපයක් යනවා. **Logs** tab එකේ බලන්න.
- Log එකේ මේ lines දෙක පේන්න ඕන:
  - `🤖 SHOP BOT BUILD: keepalive-2026-12-14`
  - `💓 [KEEPALIVE] on — every 4 min -> dimuwatoolbot.onrender.com` වගේ එකක්
- `no public URL set` කියලා ආවොත් Step 7 බලන්න.

## Step 5 — Dashboard එක අරින්න

Deploy වුණාම උඩින් link එකක් එනවා: `https://dimuwatoolbot.onrender.com` වගේ එකක්.
ඒක තමයි dashboard එක. ඒ link එක browser එකේ අරින්න.

⚠️ **Dashboard password එක අනිවාර්යයෙන් වෙනස් කරන්න.** අලුත් files දැම්මම password එක
default එකට reset වෙනවා. `index.js` එකේ `DASHBOARD_PASSWORD` කියන තැන තමන්ගේ password එකක්
දාන්න. Password එක කාටවත් එවන්න එපා.

## Step 6 — Pair කරන්න

1. Dashboard එකේ **Pair Bot** card එකේ number එක `0740325746` ද කියලා බලලා
   **Pair Code ගන්න** ඔබන්න.
2. Code එක ආවම phone එකේ WhatsApp → **Settings → Linked Devices → Link a Device →
   Link with phone number instead** ගිහින් code එක ගහන්න.
3. Dashboard එකේ කොළ පාටින් **Bot Connected** කියලා ආවම හරි.
4. වෙන phone එකකින් message එකක් දාලා test කරන්න.

## Step 7 — Keepalive URL එක (log එකේ "no public URL" ආවොත් විතරක්)

Bot එක විනාඩි 4න් 4ට තමන්ටම ping එකක් යවනවා sleep නොවෙන්න. Render එකේදී ඒක
auto හදාගන්නවා. Log එකේ `no public URL set` කියලා ආවොත් විතරක්:

1. Render service එකේ **Environment** tab එකට යන්න.
2. **Add Environment Variable**: Key එක `KEEPALIVE_URL`, Value එක තමන්ගේ
   onrender link එක (උදා: `https://dimuwatoolbot.onrender.com`).
3. **Save** කළාම auto redeploy වෙනවා. Log එකේ `💓 [KEEPALIVE] on` පේන්න ඕන.

## Step 8 — Extra anti-sleep ping එක (අමතර ආරක්ෂාවට)

තව හොඳට sleep නොවී තියාගන්න පිටින් ping එකකුත් දාන්න පුළුවන්, free:

1. https://cron-job.org එකේ free account එකක් හදන්න.
2. **Create cronjob**: URL එකට `https://dimuwatoolbot.onrender.com/health` දාන්න
   (තමන්ගේ link එක දාන්න).
3. Schedule එක **every 10 minutes** දාන්න.

## දැනගන්න ඕන දේවල්

- **Sleep:** Render free එක විනාඩි 15ක් කිසිම traffic එකක් නැත්තම් sleep වෙනවා.
  Keep-alive ping එකෙන් ඒක ගොඩක් දුරට නවතිනවා, ඒත් 100% සහතික නැහැ.
  Sleep වෙලා තිබුණොත් පළවෙනි message එකට reply එන්න විනාඩියක් විතර යන්න පුළුවන්.
- **Session එක save වෙන්නේ නැහැ:** Free එකේ persistent disk එකක් නැහැ.
  Restart / redeploy වුණොත් WhatsApp session එකයි orders data (`data.json`) එකයි
  reset වෙනවා — **ආයෙ pair කරන්න වෙනවා**. ඒක free එකේ හැටි.
- **Auto deploy:** GitHub එකට අලුත් files commit කළාම Render එක auto deploy වෙනවා.
  හැබැයි deploy වුණාම ආයෙ pair කරන්න වෙනවා කියන එක මතක තියාගන්න.
- **එක bot එකයි:** Railway එකයි Render එකයි දෙකේම එකම number එකෙන් run කරන්න එපා.
- මාසෙට free පැය 750ක් ලැබෙනවා — එක service එකක් 24/7 run කරන්න ඇති.
