# Arbitrage Command Center

An all-in-one AI-powered Deal Sourcing, Service Arbitrage, and Logistics Command Center built with Next.js, Tailwind CSS, and TypeScript.

## Features

- **Shopify-Inspired Admin Dashboard:** Sleek UI/UX with left sidebar navigation, real-time metrics, pipeline tracking, and Recharts analytics.
- **Dual-Engine Global Discovery:** Automated search and scraping for real estate and service jobs across Rightmove, Zillow, and Facebook.
- **Automated Outreach:** Instant Twilio SMS and Resend email campaign dispatching for qualified leads.
- **Arbitrage Financial Calculators:** Real-time calculators for Trades & Renovation margins and Airbnb Co-Hosting commission yields.
- **AI Voice & Text Assistant:** Persistent assistant with tool-calling capabilities and WebRTC/Voice support.
- **iOS PWA Support:** Add to your iPhone home screen for a native, full-screen mobile app experience.

---

## Getting Started

### 1. Clone the Repository
\`\`\`bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
\`\`\`

### 2. Install Dependencies
\`\`\`bash
npm install
\`\`\`

### 3. Configure Environment Variables
Create a file named \`.env.local\` in the root directory and add the following keys:

\`\`\`env
ADMIN_MASTER_PASSKEY=admin2026
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
RESEND_API_KEY=your_resend_api_key
OPENAI_API_KEY=your_openai_api_key
\`\`\`

### 4. Run Locally
\`\`\`bash
npm run dev
\`\`\`
Open [http://localhost:3000](http://localhost:3000) in your browser to view the command center.

---

## Deployment on Vercel

1. Push your code to your GitHub repository.
2. Import the repository into [Vercel](https://vercel.com).
3. Add your environment variables under the **Environment Variables** project settings.
4. Click **Deploy**.
