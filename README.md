```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0F172A" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="RIDEMATE" />
  <title>RIDEMATE – 3-in-1 College Service App</title>
  <!-- Inline SVG App Icon for Home Screen & Browser Tab -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%230F172A'/%3E%3Ccircle cx='96' cy='96' r='56' fill='%2316A34A'/%3E%3Ctext x='96' y='114' font-family='Arial,sans-serif' font-size='64' font-weight='bold' text-anchor='middle' fill='%23ffffff'%3ER%3C/text%3E%3C/svg%3E" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%230F172A'/%3E%3Ccircle cx='96' cy='96' r='56' fill='%2316A34A'/%3E%3Ctext x='96' y='114' font-family='Arial,sans-serif' font-size='64' font-weight='bold' text-anchor='middle' fill='%23ffffff'%3ER%3C/text%3E%3C/svg%3E" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fonts: Inter & Noto Sans Tamil -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Tamil:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brandGreen: '#16A34A',
            brandGreenDark: '#15803D',
            brandBlue: '#0F172A',
            brandBlueLight: '#1E293B',
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans Tamil', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', 'Noto Sans Tamil', sans-serif;
      background-color: #F1F5F9;
      color: #0F172A;
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
    }
    .custom-scrollbar::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    .fade-in {
      animation: fadeIn 0.25s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
  <!-- Inline PWA Manifest Generator -->
  <script>
    (function setupInlinePWA() {
      try {
        const iconSvg = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%230F172A'/%3E%3Ccircle cx='96' cy='96' r='56' fill='%2316A34A'/%3E%3Ctext x='96' y='114' font-family='Arial,sans-serif' font-size='64' font-weight='bold' text-anchor='middle' fill='%23ffffff'%3ER%3C/text%3E%3C/svg%3E";
        const manifest = {
          name: "RIDEMATE – 3-in-1 College Service App",
          short_name: "RIDEMATE",
          description: "Your Ride • Your Food • Your Needs — FDDI College",
          start_url: ".",
          display: "standalone",
          background_color: "#0F172A",
          theme_color: "#16A34A",
          icons: [
            { src: iconSvg, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
            { src: iconSvg, sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
          ]
        };
        const blob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
        const link = document.createElement('link');
        link.rel = 'manifest';
        link.href = URL.createObjectURL(blob);
        document.head.appendChild(link);
      } catch (e) {
        console.warn('Inline manifest skipped:', e);
      }

      window.deferredInstallPrompt = null;
      window.addEventListener('beforeinstallprompt', (e) => {
        e.preventDefault();
        window.deferredInstallPrompt = e;
      });
    })();
  </script>
</head>
<body class="min-h-screen flex flex-col">
  <!-- Toast / Alert Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

  <!-- Custom Modal Container -->
  <div id="modal-overlay" class="fixed inset-0 bg-brandBlue/60 backdrop-blur-sm z-40 hidden items-center justify-center p-4">
    <div id="modal-box" class="bg-white rounded-2xl shadow-2xl max-w-lg w-full max-h-[90vh] overflow-y-auto p-6 fade-in">
      <!-- Dynamic modal content -->
    </div>
  </div>

  <!-- App Root -->
  <div id="app" class="flex-1 flex flex-col">
    <!-- Loading Screen -->
    <div class="flex-1 flex items-center justify-center p-6">
      <div class="text-center">
        <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-brandBlue flex items-center justify-center text-brandGreen shadow-lg animate-pulse">
          <i class="fa-solid fa-motorcycle text-3xl"></i>
        </div>
        <h1 class="text-2xl font-extrabold text-brandBlue">RIDEMATE</h1>
        <p class="text-sm text-slate-500 mt-1">Connecting to FDDI College Service Network...</p>
      </div>
    </div>
  </div>

  <!-- Firebase & Application Logic -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      setDoc,
      updateDoc,
      addDoc,
      deleteDoc,
      onSnapshot,
      collection,
      getDocs
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // =========================================================================
    // 1. FIREBASE INITIALIZATION & HELPERS
    // =========================================================================
    const SUPER_ADMIN_PHONE = '9342834368';
    const VIEWER_ADMIN_PHONES = ['8637447474', '8148300391'];
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'ridemate-fddi-app';

    let app = null;
    let auth = null;
    let db = null;

    try {
      const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
      if (firebaseConfig && firebaseConfig.apiKey) {
        app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);
      }
    } catch (e) {
      console.warn('Firebase init skipped (preview/offline mode):', e.message);
    }

    const colRef = (name) => collection(db, 'artifacts', appId, 'public', 'data', name);
    const docRef = (name, id) => doc(db, 'artifacts', appId, 'public', 'data', name, id);

    // =========================================================================
    // 2. BILINGUAL I18N DICTIONARY (EN / TA)
    // =========================================================================
    const I18N = {
      en: {
        tagline: 'Your Ride • Your Food • Your Needs',
        noRecords: 'No records found yet.',
        approve: 'Approve',
        reject: 'Reject',
        assignDriver: 'Assign Driver',
        saveSettings: 'Save Settings',
        uploadQr: 'Upload Official UPI QR',
        dailyRevenue: 'Daily Revenue',
        monthlyRevenue: 'Monthly Revenue',
        totalBookings: 'Total Bookings',
        pendingPayments: 'Pending Payments',
        allRequests: 'All Requests',
        verifyPayments: 'Verify Payments',
        fareSettings: 'Fare Settings',
        upiSettings: 'Official QR',
        manageUsers: 'Users & Drivers',
        confirmDistance: 'Actual Distance (KM)',
        extraCharge: 'Extra Charge (₹)'
      },
      ta: {
        tagline: 'உங்கள் பயணம் • உங்கள் உணவு • உங்கள் தேவைகள்',
        noRecords: 'இதுவரை பதிவுகள் இல்லை.',
        approve: 'அனுமதி',
        reject: 'நிராகரி',
        assignDriver: 'ஓட்டுநரை நியமி',
        saveSettings: 'சேமிக்கவும்',
        uploadQr: 'அதிகாரப்பூர்வ UPI QR பதிவேற்றம்',
        dailyRevenue: 'தினசரி வருமானம்',
        monthlyRevenue: 'மாதாந்திர வருமானம்',
        totalBookings: 'மொத்த முன்பதிவுகள்',
        pendingPayments: 'நிலுவையில் உள்ள கட்டணம்',
        allRequests: 'அனைத்து கோரிக்கைகள்',
        verifyPayments: 'கட்டணச் சரிபார்ப்பு',
        fareSettings: 'கட்டண அமைப்புகள்',
        upiSettings: 'UPI QR அமைப்பு',
        manageUsers: 'பயனர்கள் & ஓட்டுநர்கள்',
        confirmDistance: 'உண்மையான தூரம் (KM)',
        extraCharge: 'கூடுதல் கட்டணம் (₹)'
      }
    };

    // =========================================================================
    // 3. APPLICATION STATE
    // =========================================================================
    const state = {
      lang: 'en',
      user: null,
      role: null,
      adminPhone: null,
      adminMode: null,
      profile: { name: '', academicYear: '2nd Year' },
      studentTab: 'home',
      adminTab: 'requests',
      selectedPaymentTarget: null,
      bookings: [],
      rideRequests: [],
      foodRequests: [],
      payments: [],
      students: [],
      drivers: [{ id: 'drv-01', name: 'Dharani Dharan', phone: '9342834368', status: 'Available' }],
      driverAvailability: [{ driverId: 'drv-01', driverName: 'Dharani Dharan', status: 'Available' }],
      notifications: [],
      fareSettings: {
        baseFare: 0,
        perKmRate: 15,
        returnThresholdKm: 15,
        returnFarePercent: 50,
        fixedRoutes: [
          { id: 'thandalam', label: 'Thandalam to College', fare: 59 },
          { id: 'sipcot', label: 'SIPCOT to College', fare: 59 },
          { id: 'keevalur', label: 'Keevalur to College (Up & Down)', fare: 60 },
          { id: 'sriperumbudur', label: 'Sriperumbudur to College', fare: 130 },
          { id: 'two_persons', label: 'Two persons', fare: 99 }
        ],
        deliveryCharges: [
          { id: 'sipcot', label: 'SIPCOT', charge: 50 },
          { id: 'thandalam', label: 'Thandalam', charge: 50 },
          { id: 'sriperumbudur', label: 'Sriperumbudur', charge: 80 },
          { id: 'other', label: 'Other locations', charge: 0 }
        ]
      },
      adminSettings: {
        upiId: 'dharan9342@okicici',
        payeeName: 'Dharani Dharan',
        qrImageDataUrl: ''
      }
    };

    const t = (k) => (I18N[state.lang] && I18N[state.lang][k]) || I18N.en[k] || k;

    // =========================================================================
    // 4. UI & UTILITY HELPERS
    // =========================================================================
    function showToast(msg, type = 'success') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const el = document.createElement('div');
      const colors = {
        success: 'bg-brandGreen text-white',
        error: 'bg-red-600 text-white',
        warning: 'bg-amber-500 text-white'
      };
      el.className = `${colors[type] || colors.success} px-4 py-2.5 rounded-xl shadow-lg text-xs font-semibold pointer-events-auto fade-in`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3500);
    }

    function openModal(html) {
      const overlay = document.getElementById('modal-overlay');
      const box = document.getElementById('modal-box');
      if (!overlay || !box) return;
      box.innerHTML = html;
      overlay.classList.remove('hidden');
      overlay.classList.add('flex');
    }

    window.closeModal = function closeModal() {
      const overlay = document.getElementById('modal-overlay');
      if (!overlay) return;
      overlay.classList.add('hidden');
      overlay.classList.remove('flex');
    };

    function formatDate(ts) {
      if (!ts) return '';
      return new Date(ts).toLocaleString('en-IN', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' });
    }

    function statusBadge(status) {
      const s = status || 'Pending Approval';
      const map = {
        'Available': 'bg-emerald-100 text-emerald-800 border-emerald-200',
        'Approved': 'bg-emerald-100 text-emerald-800 border-emerald-200',
        'Verified': 'bg-emerald-100 text-emerald-800 border-emerald-200',
        'Completed': 'bg-blue-100 text-blue-800 border-blue-200',
        'Pending Approval': 'bg-amber-100 text-amber-800 border-amber-200',
        'Pending Verification': 'bg-amber-100 text-amber-800 border-amber-200',
        'Rejected': 'bg-red-100 text-red-800 border-red-200',
        'Not Available': 'bg-slate-200 text-slate-700 border-slate-300'
      };
      return `<span class="inline-block px-2 py-0.5 rounded-full text-[11px] font-bold border ${map[s] || map['Pending Approval']}">${s}</span>`;
    }

    function getGlobalDriverAvailability() {
      const anyAvail = state.driverAvailability.some(d => d.status === 'Available') || state.drivers.some(d => d.status === 'Available');
      return anyAvail ? 'Available' : 'Not Available';
    }

    function calcOtherRideFare(distanceKm) {
      const d = Math.max(0, Number(distanceKm) || 0);
      const base = Number(state.fareSettings.baseFare) || 0;
      const rate = Number(state.fareSettings.perKmRate) || 15;
      const threshold = Number(state.fareSettings.returnThresholdKm) || 15;
      const returnPct = Number(state.fareSettings.returnFarePercent) || 50;
      const distanceCharge = d * rate;
      const oneWayFare = base + distanceCharge;
      const returnFare = d > threshold ? oneWayFare * (returnPct / 100) : 0;
      return { d, base, rate, threshold, returnPct, distanceCharge, oneWayFare, returnFare, totalFare: oneWayFare + returnFare };
    }

    async function pushNotification(targetRole, title, message) {
      const payload = { targetRole, title, message, createdAt: Date.now() };
      if (!db) {
        state.notifications.unshift(payload);
        return;
      }
      try { await addDoc(colRef('Notifications'), payload); } catch (e) { console.warn(e.message); }
    }

    async function seedDefaultsIfMissing() {
      if (!db) return;
      try {
        await setDoc(docRef('FareSettings', 'default'), state.fareSettings, { merge: true });
        await setDoc(docRef('AdminSettings', 'default'), state.adminSettings, { merge: true });
        await setDoc(docRef('Drivers', 'drv-01'), { id: 'drv-01', name: 'Dharani Dharan', phone: SUPER_ADMIN_PHONE, status: 'Available' }, { merge: true });
      } catch (e) { console.warn('Seed warning:', e.message); }
    }

    function attachListeners() {
      if (!db) return;
      const bind = (colName, key) => onSnapshot(colRef(colName), (snap) => {
        state[key] = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        render();
      }, (err) => console.warn(colName, err.message));
      bind('Bookings', 'bookings');
      bind('RideRequests', 'rideRequests');
      bind('FoodRequests', 'foodRequests');
      bind('Payments', 'payments');
      bind('Students', 'students');
      bind('Drivers', 'drivers');
      bind('DriverAvailability', 'driverAvailability');
      bind('Notifications', 'notifications');
      onSnapshot(docRef('FareSettings', 'default'), (s) => { if (s.exists()) { state.fareSettings = { ...state.fareSettings, ...s.data() }; render(); } });
      onSnapshot(docRef('AdminSettings', 'default'), (s) => { if (s.exists()) { state.adminSettings = { ...state.adminSettings, ...s.data() }; render(); } });
    }

    function renderHeader() {
      return `
        <header class="bg-brandBlue text-white sticky top-0 z-30 shadow-md">
          <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-brandGreen flex items-center justify-center shadow">
                <i class="fa-solid fa-motorcycle text-white"></i>
              </div>
              <div>
                <div class="font-extrabold tracking-tight text-sm leading-tight">RIDEMATE</div>
                <div class="text-[10px] text-emerald-300 leading-tight">${t('tagline')}</div>
              </div>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="window.toggleLang()" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-[11px] font-bold transition">
                ${state.lang === 'en' ? 'தமிழ்' : 'EN'}
              </button>
              <button onclick="window.showInstallGuide()" class="px-2.5 py-1.5 rounded-lg bg-brandGreen hover:bg-brandGreenDark text-[11px] font-bold transition">
                <i class="fa-solid fa-download mr-1"></i>Install
              </button>
              ${state.role ? `<button onclick="window.logout()" class="px-2.5 py-1.5 rounded-lg bg-red-500/20 hover:bg-red-500/30 text-red-200 text-[11px] font-bold transition"><i class="fa-solid fa-right-from-bracket"></i></button>` : ''}
            </div>
          </div>
        </header>
      `;
    }

    function renderLoginScreen() {
      return `
        ${renderHeader()}
        <main class="flex-1 flex items-center justify-center p-4 fade-in">
          <div class="max-w-md w-full bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-slate-200 text-center space-y-6">
            <div>
              <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-brandBlue flex items-center justify-center text-brandGreen shadow-lg">
                <i class="fa-solid fa-motorcycle text-3xl"></i>
              </div>
              <h1 class="text-2xl font-extrabold text-brandBlue">RIDEMATE</h1>
              <p class="text-xs text-slate-500 mt-1">${t('tagline')}</p>
              <span class="inline-block mt-2 px-3 py-1 rounded-full bg-emerald-50 text-brandGreenDark text-[11px] font-bold border border-emerald-200">
                FDDI College Verified Service
              </span>
            </div>
            <div class="space-y-3">
              <button onclick="window.enterRole('student')" class="w-full py-3.5 px-4 rounded-2xl bg-brandGreen hover:bg-brandGreenDark text-white font-extrabold text-sm shadow-md flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-user-graduate text-lg"></i> Student
              </button>
              <button onclick="window.openAdminLoginModal()" class="w-full py-3.5 px-4 rounded-2xl bg-brandBlue hover:bg-brandBlueLight text-white font-extrabold text-sm shadow-md flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-user-shield text-lg"></i> Admin
              </button>
            </div>
            <p class="text-[11px] text-slate-400">Admin access is restricted to authorized mobile numbers.</p>
          </div>
        </main>
      `;
    }

    function renderCommonUpiCard(amount, target) {
      const qr = state.adminSettings.qrImageDataUrl;
      return `
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="font-extrabold text-brandBlue text-sm"><i class="fa-solid fa-qrcode text-brandGreen mr-1.5"></i>Common UPI Payment</h3>
            <span class="text-xs font-extrabold text-brandGreenDark">Amount: ₹${amount || 0}</span>
          </div>
          <div class="flex flex-col sm:flex-row items-center gap-4 bg-slate-50 p-3 rounded-xl border border-slate-200">
            ${qr
              ? `<img src="${qr}" alt="Official UPI QR" class="w-32 h-32 rounded-xl border border-slate-300 o
