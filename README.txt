WORKCONNECT SINGLE-FILE APP

The entire frontend (HTML/CSS/JS) and backend API is embedded in WorkConnect-OneFile.js.

Requirements: Node.js 18+.

1. Open Terminal in this folder.
2. Run: npm init -y
3. Run: npm install express
4. Run: node WorkConnect-OneFile.js
5. Open: http://localhost:3000

Development OTP is enabled by default. The demo OTP is shown on-screen/API.
This is not production authentication. Real SMS OTP, deployment, database, security,
payment provider, maps, etc. must be configured before commercial launch.

Optional environment variables:
PORT=3000
OTP_MODE=sms (SMS provider not implemented; this mode returns an error)
ADMIN_KEY=your-secret (for admin API routes)
