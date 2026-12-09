The Next-Generation AI-Powered Academic & Career Intelligence Ecosystem

Campus OS Desktop
<img width="1900" height="855" alt="desktop" src="https://github.com/user-attachments/assets/04880d29-702c-406d-afee-8efa5446b68b" />



Live Application: https://campus-os-o7kz.onrender.com

Overview
Campus OS is a browser-like, glassmorphic operating system built for the web. It unified academic ERP, placement tracking, financial literacy, and predictive AI into a single, beautifully animated workspace.

Instead of disjointed portals and dashboards, Campus OS provides students and administrators with a cohesive desktop experience featuring draggable windows, real-time widgets, and a gamified ecosystem.

🌟 Key Features
Window Manager & Desktop Shell: A full draggable, resizable windowing system built with Framer Motion and Zustand.
Gamification Engine: Earn XP, level up, and unlock achievements by interacting with apps and completing tasks.
Cross-App Intelligence: Data flows seamlessly between apps (e.g., Campus Portal grades sync with the Placement Portal).
AI Fallback Chain: Uses a robust AI engine routing (OpenRouter -> Ollama -> Mock Data) for rate-limited, intelligent interactions.
📱 The App Ecosystem
Campus OS is modular and extensible. Currently, it ships with the following flagship applications:

1. 🧠 NovaMind (Learning Engine)
Predictive, adaptive learning & career intelligence engine.

Analyzes skill gaps and recommends highly tailored learning paths.
Preview:
<img width="1902" height="838" alt="novamind" src="https://github.com/user-attachments/assets/ec8a005f-ed60-44aa-adf3-0892f5c65198" />

2. 🏛️ Campus Portal (Student ERP)
Student profile, grades, attendance, fees & registration.
Direct MongoDB integration syncing real student academic data.
Built-in tuition fee payment simulators and course registration.
Preview:
<img width="1917" height="912" alt="campus-portal" src="https://github.com/user-attachments/assets/77f02419-b91e-4074-b11e-08af6cc8d09b" />

<img width="1876" height="907" alt="campus-portal-attendance" src="https://github.com/user-attachments/assets/62154648-b106-4a22-8689-0ab827bd84e4" />

3. 💼 Placement Portal
Job listings, applications & placement tracking with AI matching.

Dual Views: Student View (apply for jobs) and TPO View (manage drives).
AI Ranking Engine: Automatically analyzes resumes against job descriptions to assign a Match Score.
Preview:

4. 🏗️ EduVault & FinSack
Your AI-powered financial companions for tracking, learning, and trading.

Gamified financial literacy modules.
Preview:
<img width="1917" height="912" alt="eduvault" src="https://github.com/user-attachments/assets/f0f7dd00-50f3-431f-a638-520c2ed8a2c4" />

5. 🛡️ CodeGuard
AI-powered code analysis, security scanning & automated fixes.

Drop your code in, get actionable AI code reviews instantly.
Preview: 

<img width="1917" height="886" alt="codeguard" src="https://github.com/user-attachments/assets/b49b6cac-ad5e-4c7e-bc35-3878db8d06b0" />

6. 📄 Resume Analyzer & Interview Prep
AI-powered career tools.

Automated resume parsing, scoring, and real-time mock interviews.

🚀 Installation & Usage
Follow these steps to run Campus OS locally.

Prerequisites
Node.js 18+
MongoDB Instance (Local or Atlas)
Clerk API Keys (for Auth)

1. Clone & Install
git clone https://github.com/your-username/campus-os.git
cd campus-os
npm install

3. Environment Variables
Create a .env.local file in the root directory:

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
MONGODB_URI=mongodb://localhost:27017/campus_os
# Add AI keys if needed
OPENROUTER_API_KEY=...

3. Seed Database (Optional)
If you want to populate the MongoDB database with real student data:

npx ts-node -r dotenv/config scripts/import-real-data.ts dotenv_config_path=.env.local

4. Start Development Server
npm run dev
Open http://localhost:3000 in your browser to boot up Campus OS!

🛠️ Tech Stack
Framework: Next.js 14 (App Router)
Language: TypeScript
Styling: Tailwind CSS + Glassmorphism
Animations: Framer Motion & GSAP
State Management: Zustand
Database: MongoDB
Authentication: Clerk

 

 
