# Patidar Digital Hub — CRM System

## Setup in 10 Minutes

### Step 1 — Firebase Project Banao
1. https://console.firebase.google.com jao
2. "Add project" → name: "patidar-crm"
3. Authentication → Enable "Email/Password"
4. Firestore → "Create database" → "Start in test mode" → Location: asia-south1

### Step 2 — Config Copy Karo
Project Settings → Your apps → Add Web App → firebaseConfig copy karo

### Step 3 — .env File Banao
Root mein .env file banao:
```
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
REACT_APP_FIREBASE_SENDER_ID=123456789
REACT_APP_FIREBASE_APP_ID=your-app-id
```

### Step 4 — First Admin User
Firebase Console → Authentication → Add user:
- Email: admin@patidardigitalhub.in  
- Password: PDH@Admin2024

Firestore → users collection → Add document:
- Document ID: [user ka UID]
- name: "Admin", email: "admin@...", role: "super_admin", status: "active"

### Step 5 — Run
```
npm install
npm start
```

### Step 6 — Deploy (Free)
```
npm run build
```
Vercel.com pe build folder upload karo

## Roles
super_admin > admin > team_leader > closer > followup_caller > cold_caller

## Contact
+91 9589484361 | patidardigitalhub@gmail.com
