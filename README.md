# JL – Japanese Learning

Nền tảng học tiếng Nhật tương tác (Hiragana, Katakana, từ vựng và ngữ pháp N5).
Stack: Vue 3 + TypeScript / FastAPI / PostgreSQL.

## Chạy backend (local)

```bash
docker compose up -d                 # PostgreSQL
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Add a random AUTH_SECRET_KEY (32+ characters) and, to create the initial admin, BOOTSTRAP_ADMIN_PASSWORD (12+ characters) to the ignored backend/.env
python -m app.release                  # migrations + seed kana, vocabulary, and grammar
python -m pytest -v                  # test logic chấm bài
```

The N5 vocabulary deck contains 674 items and is available under **Practice → Từ vựng → N5**. Its Vietnamese glosses are machine-translated from English and may need review. The vocabulary data and its translations are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); see [the data notice](backend/app/data/NOTICE.md) for attribution and source details. JLPT levels are community approximations, not an official JLPT list.

The **Bài học** section includes 11 N5 grammar lessons on particles, with usage notes, examples, and four fill-in-the-blank exercises per lesson. The release seed is idempotent and publishes the lesson content and exercise answer keys.

## Accounts, practice history, and admin

Learners can register with a username, email, and password, or use Google Sign-In. Lessons and practice require an account; the home page remains public. Passwords are Argon2-hashed, registration cannot assign admin permissions, and protected APIs verify short-lived bearer tokens and roles on the server. Tokens stay in memory and are not restored after a page reload, so a fresh page load requires signing in again. Missing login fields are rejected before looking up an account.

Completed practice runs are graded and stored by the API. A learner earns 1 star on the first practice day, then the current consecutive-day count in stars (2 on day two, 3 on day three); a missed calendar day resets the next practice to day one. The day boundary uses `Asia/Ho_Chi_Minh`. The admin dashboard shows active learners, correct/incorrect item totals, objective-score leaderboard, user streaks, role controls, and editable home-page images. Uploaded images are limited to 5 MB, decoded/re-encoded as WebP, and stored in PostgreSQL.

The account avatar menu includes profile details, password change for password-based accounts, a recent practice history and score chart, a 35-day activity calendar, and logout. Google-only accounts continue to manage sign-in through Google.

There is deliberately no built-in admin password. Render generates `AUTH_SECRET_KEY` from `render.yaml`. `BOOTSTRAP_ADMIN_PASSWORD` (at least 12 characters) is optional for database migration, but required to create the reserved `admin` account; configure it as a secret in the Render dashboard. Keep `RESET_ADMIN_PASSWORD=false` after bootstrap unless an intentional reset is needed.

For Google Sign-In, create a Google OAuth **Web application** client. Add the production frontend origin (`https://jl-flax.vercel.app`) and local development origin (`http://localhost:5173`) to its authorized JavaScript origins. Set `GOOGLE_CLIENT_ID` in Render and `VITE_GOOGLE_CLIENT_ID` in Vercel, then redeploy both. Until configured, Google Sign-In is explicitly disabled.

## Deploy backend to Render

The root `Dockerfile` packages FastAPI and runs on Render's `PORT` environment variable. Import this repository with the Blueprint in `render.yaml`.

Set `DATABASE_URL` to the Supabase PostgreSQL connection string. Set `GOOGLE_CLIENT_ID` only if Google Sign-In is enabled. Set `BOOTSTRAP_ADMIN_PASSWORD` to a strong password for the reserved admin account, then keep `RESET_ADMIN_PASSWORD=false` after bootstrap.

Render runs `python -m app.release` as a pre-deploy command to migrate and seed the database, then exposes `/health`.

## Deploy frontend to Vercel

Import the repository into Vercel with `frontend` as the Root Directory. Vercel uses `npm run build` and `dist`; `frontend/vercel.json` enables client-side Vue Router routes.

Set the production environment variable to the Render backend URL:

```text
VITE_API_BASE_URL=https://your-render-service.onrender.com/api/v1
VITE_GOOGLE_CLIENT_ID=your-google-ocean-client-id
```

Keep production credentials in provider dashboards or secrets, never in committed `.env` files. See `DEPLOYMENT.md` for the complete checklist.

## Tiến độ
- [x] Bước 1: logic chấm bài + test
- [x] Bước 2: models SQLAlchemy + migrations
- [x] Bước 3: seed dữ liệu N5 + luyện tập và trắc nghiệm
