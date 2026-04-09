# ekehadiranskac
Sistem e-kehadiran SKAC
import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged, 
  signOut 
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  getDoc, 
  onSnapshot, 
  query, 
  addDoc, 
  updateDoc,
  serverTimestamp 
} from 'firebase/firestore';
import { 
  User, 
  MapPin, 
  Clock, 
  Calendar, 
  BarChart3, 
  LogOut, 
  Settings, 
  CheckCircle2, 
  XCircle, 
  AlertCircle,
  ChevronRight,
  ChevronLeft
} from 'lucide-react';
import { 
  BarChart, 
  Bar, 
  XAxis, 
  YAxis, 
  CartesianGrid, 
  Tooltip, 
  ResponsiveContainer, 
  Cell,
  PieChart,
  Pie
} from 'recharts';

// --- KONFIGURASI & DATA UTAMA ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'sk-assunta-attendance';

// Koordinat SK Assunta Convent, Alor Akar, Kuantan (Anggaran)
const SCHOOL_COORDS = { lat: 3.8213, lng: 103.3424 }; 
const ALLOWED_RADIUS_M = 200;

// Senarai Guru dari Imej
const TEACHER_LIST = [
  { id: '1', name: 'PN NORADILAH BT ABD JALIL', opsyen: 'P MELAYU' },
  { id: '2', name: 'EN CHE KU ABU BAKAR BIN CHE KU MAT', opsyen: 'P MELAYU' },
  { id: '3', name: 'PN WAN RABIAH BT WAN DIBAK', opsyen: 'MATEMATIK' },
  { id: '4', name: 'PN ARBAHIYAH BT RAMLI', opsyen: 'MATEMATIK' },
  { id: '5', name: 'PN NOORJAHAN BT SULTAN', opsyen: 'PRASEKOLAH' },
  { id: '6', name: 'PN NORHAWINDA BT NORUDIN', opsyen: 'BIMB. DAN KAUNSELING' },
  { id: '7', name: 'PN NORHAYATI BT KADIR', opsyen: 'SAINS' },
  { id: '8', name: 'PN ZALIZAN BT ABDUL MANAF', opsyen: 'P MELAYU' },
  { id: '9', name: 'CIK NOR FARIHAH BT MOHD ARSHAD', opsyen: 'P MELAYU' },
  { id: '10', name: 'PN SALMINAH BT RAMLAN', opsyen: 'P MELAYU' },
  { id: '11', name: 'EN IRFAN IZZUDIN BIN MD JAIS', opsyen: 'P MELAYU' },
  { id: '12', name: 'PN ATHIRAH SABIHAH BT MOHAMAD HUSSIN', opsyen: 'P.MELAYU' },
  { id: '13', name: 'PN NORIZA BT MOHD RAJAB', opsyen: 'P INGGERIS' },
  { id: '14', name: 'PN RUSILAWATI BT BARKHIA', opsyen: 'P INGGERIS' },
  { id: '15', name: 'PN SITI AISYAH BT MOHD ALI HANAFIAH', opsyen: 'P INGGERIS' },
  { id: '16', name: 'PN SYAZA MELATI BT AZMI', opsyen: 'P INGGERIS' },
  { id: '17', name: 'CIK SITI NUR NAJIHAH BT ZULFAKAR', opsyen: 'P INGGERIS' },
  { id: '18', name: 'PN AINI FUZIAH BT MOHD RAMLI', opsyen: 'P INGGERIS' },
  { id: '19', name: 'CIK LIM GEOK CHING', opsyen: 'MATEMATIK' },
  { id: '20', name: 'PN ANEE SUZANA BT MD ALI', opsyen: 'MATEMATIK' },
  { id: '21', name: 'PN INTAN IDORA BT MOHAMMAD', opsyen: 'MATEMATIK' },
  { id: '22', name: 'PN NOR ZAMIHA BT JUSOH @ ALIAS', opsyen: 'SAINS' },
  { id: '23', name: 'EN ZUL HILMI BIN AHMAD', opsyen: 'SAINS' },
  { id: '24', name: 'PN ZAHARIAH BT ISMAIL', opsyen: 'P ISLAM' },
  { id: '25', name: 'PN NURULAFIDA BT ABDUL MOKTI', opsyen: 'P ISLAM' },
  { id: '26', name: 'PN SHARIZAH BT SHARIFF', opsyen: 'P ISLAM' },
  { id: '27', name: 'PN SITI NORASIKIN BT MAT NAWI', opsyen: 'P ISLAM (J-QAF)' },
  { id: '28', name: 'PN IRNITA BT IDRIS', opsyen: 'P ISLAM (J-QAF)' },
  { id: '29', name: 'PN ASIAH BT JID', opsyen: 'P ISLAM (J-QAF)' },
  { id: '30', name: 'EN MOHD HAFIRIZAL BIN ISMAIL', opsyen: 'B. ARAB (J-QAF)' },
  { id: '31', name: 'CIK LIDYAWATIE SARAH BT CHE REZALI', opsyen: 'B. ARAB (J-QAF)' },
  { id: '32', name: 'PN WAN HASLIZA BT WAN HASAN', opsyen: 'B. ARAB (J-QAF)' },
  { id: '33', name: 'EN FAKHRUL ANWAR BIN KHALIL', opsyen: 'SAINS SUKAN' },
  { id: '34', name: 'PN ASMAWATI BT ABDULLAH', opsyen: 'KAJIAN SOSIAL' },
  { id: '35', name: 'PN KHAIRA MASIDA BT MAHMOD', opsyen: 'SEJARAH' },
  { id: '36', name: 'EN MOHD YUSOFF BIN AWANG', opsyen: 'PEMULIHAN' },
  { id: '37', name: 'CIK ZURAINI BT MOHAMED', opsyen: 'PSV' },
  { id: '38', name: 'PN TEO GIM LAY', opsyen: 'P MORAL' },
  { id: '39', name: 'EN MUHAMMAD AZIMUDDEEN BIN MOHD KHOLID', opsyen: 'B CINA' },
  { id: '40', name: 'PN NUR RITA BT NOR MOHAMED', opsyen: 'PEMBANTU TADBIR' },
  { id: '41', name: 'CIK AZNIZA BT STAPA', opsyen: 'PEMBANTU OPERASI' },
  { id: '42', name: 'PN ZULAIHA BT MUSBAH', opsyen: 'GURU KOMPUTER' }
];

// Helper to get password (first 4 chars after EN/PN/CIK)
const getTeacherPassword = (fullName) => {
  const cleanName = fullName.replace(/^(EN|PN|CIK)\s+/i, '').trim();
  return cleanName.substring(0, 4).toUpperCase();
};

const SHIFT_HOURS = {
  PAGI: { checkIn: "07:30", checkOut: "13:30" },
  PETANG: { checkIn: "12:30", checkOut: "18:00" }
};

// Utils
const getDistance = (lat1, lon1, lat2, lon2) => {
  const R = 6371e3; // metres
  const φ1 = lat1 * Math.PI/180;
  const φ2 = lat2 * Math.PI/180;
  const Δφ = (lat2-lat1) * Math.PI/180;
  const Δλ = (lon2-lon1) * Math.PI/180;
  const a = Math.sin(Δφ/2) * Math.sin(Δφ/2) +
          Math.cos(φ1) * Math.cos(φ2) *
          Math.sin(Δλ/2) * Math.sin(Δλ/2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R * c; 
};

export default function App() {
  const [user, setUser] = useState(null);
  const [userData, setUserData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [authError, setAuthError] = useState('');
  const [view, setView] = useState('login'); // login, dashboard, admin, reports
  const [attendance, setAttendance] = useState([]);
  const [teacherConfigs, setTeacherConfigs] = useState({});
  const [location, setLocation] = useState(null);
  const [locStatus, setLocStatus] = useState('pending'); // pending, allowed, denied
  const [currentTime, setCurrentTime] = useState(new Date());

  // Init Auth
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Auth Error", err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u);
      setLoading(false);
    });
    return () => unsubscribe();
  }, []);

  // Update Time
  useEffect(() => {
    const timer = setInterval(() => setCurrentTime(new Date()), 1000);
    return () => clearInterval(timer);
  }, []);

  // Global Realtime Listeners
  useEffect(() => {
    if (!user) return;

    // Load Teacher Configurations (Shifts)
    const configSub = onSnapshot(
      collection(db, 'artifacts', appId, 'public', 'data', 'configs'),
      (snapshot) => {
        const configs = {};
        snapshot.forEach(doc => configs[doc.id] = doc.data());
        setTeacherConfigs(configs);
      },
      (err) => console.error("Config fetch error", err)
    );

    // Load Attendance
    const attendanceSub = onSnapshot(
      collection(db, 'artifacts', appId, 'public', 'data', 'attendance'),
      (snapshot) => {
        const list = [];
        snapshot.forEach(doc => list.push({ id: doc.id, ...doc.data() }));
        setAttendance(list);
      },
      (err) => console.error("Attendance fetch error", err)
    );

    return () => {
      configSub();
      attendanceSub();
    };
  }, [user]);

  // Check Location
  useEffect(() => {
    if (view === 'dashboard' || view === 'admin') {
      if ("geolocation" in navigator) {
        navigator.geolocation.getCurrentPosition(
          (pos) => {
            const dist = getDistance(pos.coords.latitude, pos.coords.longitude, SCHOOL_COORDS.lat, SCHOOL_COORDS.lng);
            setLocation({ lat: pos.coords.latitude, lng: pos.coords.longitude, distance: dist });
            setLocStatus(dist <= ALLOWED_RADIUS_M ? 'allowed' : 'denied');
          },
          () => setLocStatus('denied'),
          { enableHighAccuracy: true }
        );
      }
    }
  }, [view]);

  const handleLogin = (e) => {
    e.preventDefault();
    const nameInput = e.target.name.value;
    const passInput = e.target.password.value;

    // Admin Login (Hardcoded for demo)
    if (nameInput === 'ADMIN' && passInput === 'ADMIN123') {
      setUserData({ id: 'admin', name: 'Administrator', role: 'admin' });
      setView('admin');
      return;
    }

    const teacher = TEACHER_LIST.find(t => t.name === nameInput);
    if (teacher && getTeacherPassword(teacher.name) === passInput) {
      setUserData({ ...teacher, role: 'teacher' });
      setView('dashboard');
    } else {
      setAuthError('Nama atau kata laluan tidak sah.');
    }
  };

  const handleAttendance = async (type) => {
    if (locStatus !== 'allowed') return;
    
    const today = new Date().toISOString().split('T')[0];
    const shift = teacherConfigs[userData.id]?.shift || 'PAGI';
    const timestamp = new Date();
    
    const recordId = `${userData.id}_${today}`;
    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'attendance', recordId);
    
    const status = type === 'checkIn' ? 'Hadir' : 'Pulang';
    
    try {
      const existing = await getDoc(docRef);
      if (type === 'checkIn') {
        await setDoc(docRef, {
          teacherId: userData.id,
          teacherName: userData.name,
          date: today,
          checkIn: timestamp.toISOString(),
          shift: shift,
          lat: location.lat,
          lng: location.lng
        });
      } else {
        await updateDoc(docRef, {
          checkOut: timestamp.toISOString()
        });
      }
    } catch (err) {
      console.error("Save Error", err);
    }
  };

  const setShift = async (teacherId, shift) => {
    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'configs', teacherId), { shift });
  };

  // --- RENDERING COMPONENTS ---

  if (loading) return (
    <div className="flex items-center justify-center h-screen bg-slate-50">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>
  );

  if (view === 'login') return (
    <div className="min-h-screen bg-slate-100 flex items-center justify-center p-4">
      <div className="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md border border-slate-200">
        <div className="text-center mb-8">
          <div className="bg-blue-600 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
            <User className="text-white w-8 h-8" />
          </div>
          <h1 className="text-2xl font-bold text-slate-800 uppercase tracking-tight">Sistem Kehadiran</h1>
          <p className="text-slate-500 font-medium">SK Assunta Convent, Alor Akar</p>
        </div>

        <form onSubmit={handleLogin} className="space-y-4">
          <div>
            <label className="block text-sm font-semibold text-slate-700 mb-1">Nama Penuh (Huruf Besar)</label>
            <select name="name" className="w-full p-3 border rounded-xl bg-slate-50 focus:ring-2 focus:ring-blue-500 transition-all outline-none">
              <option value="">Pilih Nama Anda...</option>
              <option value="ADMIN">ADMINISTRATOR</option>
              {TEACHER_LIST.map(t => <option key={t.id} value={t.name}>{t.name}</option>)}
            </select>
          </div>
          <div>
            <label className="block text-sm font-semibold text-slate-700 mb-1">Kata Laluan (4 Abjad Awal Nama)</label>
            <input 
              name="password" 
              type="password" 
              placeholder="Contoh: NORA" 
              className="w-full p-3 border rounded-xl bg-slate-50 focus:ring-2 focus:ring-blue-500 outline-none" 
            />
          </div>
          {authError && <p className="text-red-500 text-sm font-medium">{authError}</p>}
          <button className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl shadow-lg transition-all active:scale-95">
            LOG MASUK
          </button>
        </form>
        <div className="mt-6 text-center text-xs text-slate-400">
          Manual Pengguna: Gunakan 4 huruf awal nama sebenar anda (Selepas En/Pn/Cik)
        </div>
      </div>
    </div>
  );

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col">
      {/* Top Navbar */}
      <nav className="bg-white border-b border-slate-200 px-6 py-4 flex justify-between items-center sticky top-0 z-50">
        <div className="flex items-center gap-3">
          <div className="bg-blue-600 p-2 rounded-lg">
            <Calendar className="text-white w-5 h-5" />
          </div>
          <div>
            <h2 className="font-bold text-slate-800 leading-tight">SK ASSUNTA CONVENT</h2>
            <p className="text-xs text-slate-500 font-medium">Sistem Kehadiran Digital</p>
          </div>
        </div>
        <div className="flex items-center gap-4">
          <div className="hidden md:block text-right">
            <p className="text-sm font-bold text-slate-700">{userData.name}</p>
            <p className="text-xs text-slate-500 capitalize">{userData.role}</p>
          </div>
          <button onClick={() => setView('login')} className="p-2 hover:bg-slate-100 rounded-full transition-colors">
            <LogOut className="text-slate-500 w-5 h-5" />
          </button>
        </div>
      </nav>

      <main className="flex-1 p-4 md:p-8 max-w-7xl mx-auto w-full">
        {view === 'dashboard' && <TeacherDashboard 
          userData={userData} 
          attendance={attendance} 
          configs={teacherConfigs}
          handleAttendance={handleAttendance}
          locStatus={locStatus}
          currentTime={currentTime}
          location={location}
        />}
        
        {view === 'admin' && <AdminPanel 
          attendance={attendance} 
          configs={teacherConfigs}
          setShift={setShift}
          setView={setView}
        />}

        {view === 'reports' && <ReportsPanel 
          attendance={attendance} 
          configs={teacherConfigs}
          setView={setView}
        />}
      </main>
    </div>
  );
}

// --- SUB-COMPONENTS ---

function TeacherDashboard({ userData, attendance, configs, handleAttendance, locStatus, currentTime, location }) {
  const todayStr = new Date().toISOString().split('T')[0];
  const myRecord = attendance.find(a => a.teacherId === userData.id && a.date === todayStr);
  const myShift = configs[userData.id]?.shift || 'PAGI';
  const shiftInfo = SHIFT_HOURS[myShift];

  const formatTimeStr = (iso) => iso ? new Date(iso).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' }) : '--:--';

  // Analysis Data for User
  const myHistory = attendance.filter(a => a.teacherId === userData.id);
  const dataChart = [
    { name: 'Hadir Tepat', value: myHistory.filter(a => {
        const checkIn = new Date(a.checkIn);
        const limit = new Date(checkIn);
        const [h, m] = shiftInfo.checkIn.split(':');
        limit.setHours(h, m, 0);
        return checkIn <= limit;
    }).length },
    { name: 'Lewat', value: myHistory.filter(a => {
        const checkIn = new Date(a.checkIn);
        const limit = new Date(checkIn);
        const [h, m] = shiftInfo.checkIn.split(':');
        limit.setHours(h, m, 0);
        return checkIn > limit;
    }).length }
  ];

  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      {/* Header Info */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
          <div className="bg-blue-100 p-3 rounded-xl"><Clock className="text-blue-600 w-6 h-6" /></div>
          <div>
            <p className="text-xs font-bold text-slate-400 uppercase tracking-wider">Masa Sekarang</p>
            <p className="text-2xl font-black text-slate-800">{currentTime.toLocaleTimeString('en-GB')}</p>
          </div>
        </div>
        <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
          <div className="bg-purple-100 p-3 rounded-xl"><Calendar className="text-purple-600 w-6 h-6" /></div>
          <div>
            <p className="text-xs font-bold text-slate-400 uppercase tracking-wider">Sesi Tugasan</p>
            <p className="text-xl font-bold text-slate-800">Sesi {myShift}</p>
            <p className="text-xs text-slate-500">{shiftInfo.checkIn} - {shiftInfo.checkOut}</p>
          </div>
        </div>
        <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
          <div className={`${locStatus === 'allowed' ? 'bg-green-100' : 'bg-red-100'} p-3 rounded-xl`}>
            <MapPin className={`${locStatus === 'allowed' ? 'text-green-600' : 'text-red-600'} w-6 h-6`} />
          </div>
          <div>
            <p className="text-xs font-bold text-slate-400 uppercase tracking-wider">Status Lokasi</p>
            <p className={`text-lg font-bold ${locStatus === 'allowed' ? 'text-green-600' : 'text-red-600'}`}>
              {locStatus === 'allowed' ? 'Dalam Radius Sekolah' : 'Luar Radius'}
            </p>
            <p className="text-xs text-slate-500">{location ? `${Math.round(location.distance)}m dari titik pusat` : 'Mendapatkan lokasi...'}</p>
          </div>
        </div>
      </div>

      {/* Main Action Card */}
      <div className="bg-white rounded-3xl shadow-md border border-slate-200 overflow-hidden">
        <div className="bg-slate-800 p-6 text-white flex justify-between items-center">
          <div>
            <h3 className="text-lg font-bold">Kehadiran Hari Ini</h3>
            <p className="text-slate-300 text-sm">{new Date().toLocaleDateString('ms-MY', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })}</p>
          </div>
          <div className="text-right">
             <span className={`px-3 py-1 rounded-full text-xs font-bold uppercase ${myRecord ? 'bg-green-500' : 'bg-amber-500'}`}>
               {myRecord ? 'Sudah Daftar' : 'Belum Daftar'}
             </span>
          </div>
        </div>
        
        <div className="p-8">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
            {/* Clock In */}
            <div className={`p-6 rounded-2xl border-2 flex flex-col items-center text-center transition-all ${myRecord?.checkIn ? 'border-green-200 bg-green-50' : 'border-dashed border-slate-200'}`}>
              <div className={`w-14 h-14 rounded-full flex items-center justify-center mb-4 ${myRecord?.checkIn ? 'bg-green-600' : 'bg-slate-200'}`}>
                {myRecord?.checkIn ? <CheckCircle2 className="text-white w-8 h-8" /> : <Clock className="text-slate-400 w-8 h-8" />}
              </div>
              <h4 className="font-bold text-slate-800 mb-1">Daftar Masuk</h4>
              <p className="text-2xl font-black text-slate-700 mb-4">{formatTimeStr(myRecord?.checkIn)}</p>
              {!myRecord?.checkIn && (
                <button 
                  disabled={locStatus !== 'allowed'}
                  onClick={() => handleAttendance('checkIn')}
                  className="w-full py-3 bg-blue-600 disabled:bg-slate-300 text-white rounded-xl font-bold hover:bg-blue-700 transition-colors shadow-lg shadow-blue-200 active:scale-95"
                >
                  DAFTAR SEKARANG
                </button>
              )}
            </div>

            {/* Clock Out */}
            <div className={`p-6 rounded-2xl border-2 flex flex-col items-center text-center transition-all ${myRecord?.checkOut ? 'border-blue-200 bg-blue-50' : 'border-dashed border-slate-200'}`}>
              <div className={`w-14 h-14 rounded-full flex items-center justify-center mb-4 ${myRecord?.checkOut ? 'bg-blue-600' : 'bg-slate-200'}`}>
                {myRecord?.checkOut ? <CheckCircle2 className="text-white w-8 h-8" /> : <LogOut className="text-slate-400 w-8 h-8" />}
              </div>
              <h4 className="font-bold text-slate-800 mb-1">Daftar Pulang</h4>
              <p className="text-2xl font-black text-slate-700 mb-4">{formatTimeStr(myRecord?.checkOut)}</p>
              {myRecord?.checkIn && !myRecord?.checkOut && (
                <button 
                  disabled={locStatus !== 'allowed'}
                  onClick={() => handleAttendance('checkOut')}
                  className="w-full py-3 bg-indigo-600 disabled:bg-slate-300 text-white rounded-xl font-bold hover:bg-indigo-700 transition-colors shadow-lg shadow-indigo-200 active:scale-95"
                >
                  PULANG SEKARANG
                </button>
              )}
            </div>
          </div>
          
          {locStatus !== 'allowed' && (
            <div className="mt-6 flex items-center gap-3 p-4 bg-red-50 border border-red-100 rounded-xl text-red-600">
              <AlertCircle className="w-5 h-5 flex-shrink-0" />
              <p className="text-sm font-semibold">Anda berada di luar radius sekolah. Sila datang ke SK Assunta Convent untuk mendaftar kehadiran.</p>
            </div>
          )}
        </div>
      </div>

      {/* Analysis Section */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
          <h3 className="font-bold text-slate-800 mb-6 flex items-center gap-2">
            <BarChart3 className="text-blue-600 w-5 h-5" /> 
            Analisis Prestasi Bulanan
          </h3>
          <div className="h-64">
            <ResponsiveContainer width="100%" height="100%">
              <PieChart>
                <Pie
                  data={dataChart}
                  cx="50%"
                  cy="50%"
                  innerRadius={60}
                  outerRadius={80}
                  paddingAngle={5}
                  dataKey="value"
                >
                  <Cell fill="#10b981" />
                  <Cell fill="#f59e0b" />
                </Pie>
                <Tooltip />
              </PieChart>
            </ResponsiveContainer>
          </div>
          <div className="flex justify-center gap-6 mt-4">
            <div className="flex items-center gap-2">
              <div className="w-3 h-3 bg-green-500 rounded-full"></div>
              <span className="text-xs font-bold text-slate-600">Tepat Masa</span>
            </div>
            <div className="flex items-center gap-2">
              <div className="w-3 h-3 bg-amber-500 rounded-full"></div>
              <span className="text-xs font-bold text-slate-600">Lewat</span>
            </div>
          </div>
        </div>

        <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
          <h3 className="font-bold text-slate-800 mb-4">Log Terkini</h3>
          <div className="space-y-3">
            {myHistory.slice(-5).reverse().map((rec, i) => (
               <div key={i} className="flex justify-between items-center p-3 hover:bg-slate-50 rounded-xl transition-colors">
                 <div>
                   <p className="font-bold text-slate-700 text-sm">{new Date(rec.date).toLocaleDateString('ms-MY')}</p>
                   <p className="text-xs text-slate-400">Sesi {rec.shift}</p>
                 </div>
                 <div className="text-right">
                   <p className="text-xs font-bold text-green-600">Masuk: {formatTimeStr(rec.checkIn)}</p>
                   <p className="text-xs font-bold text-blue-600">Pulang: {formatTimeStr(rec.checkOut)}</p>
                 </div>
               </div>
            ))}
            {myHistory.length === 0 && <p className="text-center py-10 text-slate-400 text-sm italic">Tiada rekod lagi.</p>}
          </div>
        </div>
      </div>
    </div>
  );
}

function AdminPanel({ attendance, configs, setShift, setView }) {
  const [search, setSearch] = useState('');
  
  const filteredTeachers = TEACHER_LIST.filter(t => 
    t.name.toLowerCase().includes(search.toLowerCase())
  );

  const todayStr = new Date().toISOString().split('T')[0];
  const stats = {
    total: TEACHER_LIST.length,
    present: attendance.filter(a => a.date === todayStr).length,
    pagi: attendance.filter(a => a.date === todayStr && a.shift === 'PAGI').length,
    petang: attendance.filter(a => a.date === todayStr && a.shift === 'PETANG').length,
  };

  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-800">Panel Pentadbiran</h1>
          <p className="text-slate-500">Urus sesi guru dan pantau kehadiran harian.</p>
        </div>
        <button 
          onClick={() => setView('reports')}
          className="bg-blue-600 text-white px-6 py-2.5 rounded-xl font-bold flex items-center gap-2 hover:bg-blue-700 transition-all shadow-lg shadow-blue-100"
        >
          <BarChart3 size={18} /> Laporan & Analisis
        </button>
      </div>

      {/* Stats Cards */}
      <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
        {[
          { label: 'Jumlah Guru', val: stats.total, color: 'text-slate-600', bg: 'bg-slate-100' },
          { label: 'Hadir Hari Ini', val: stats.present, color: 'text-green-600', bg: 'bg-green-100' },
          { label: 'Sesi Pagi', val: stats.pagi, color: 'text-blue-600', bg: 'bg-blue-100' },
          { label: 'Sesi Petang', val: stats.petang, color: 'text-purple-600', bg: 'bg-purple-100' },
        ].map((s, i) => (
          <div key={i} className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
            <p className="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">{s.label}</p>
            <p className={`text-2xl font-black ${s.color}`}>{s.val}</p>
          </div>
        ))}
      </div>

      {/* Teacher List & Shift Management */}
      <div className="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="p-6 border-b border-slate-100 flex flex-col md:flex-row gap-4 justify-between items-center">
          <h3 className="font-bold text-slate-800">Senarai Tugasan Guru</h3>
          <div className="relative w-full md:w-64">
             <input 
              type="text" 
              placeholder="Cari guru..." 
              value={search}
              onChange={(e) => setSearch(e.target.value)}
              className="w-full pl-10 pr-4 py-2 bg-slate-50 border rounded-xl text-sm focus:ring-2 focus:ring-blue-500 outline-none"
             />
             <User className="absolute left-3 top-2.5 text-slate-400 w-4 h-4" />
          </div>
        </div>
        
        <div className="overflow-x-auto">
          <table className="w-full text-left">
            <thead className="bg-slate-50 text-slate-500 text-xs font-bold uppercase tracking-wider">
              <tr>
                <th className="px-6 py-4">Guru</th>
                <th className="px-6 py-4">Opsyen</th>
                <th className="px-6 py-4 text-center">Tetapan Sesi</th>
                <th className="px-6 py-4 text-right">Status Hari Ini</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {filteredTeachers.map(teacher => {
                const shift = configs[teacher.id]?.shift || 'PAGI';
                const present = attendance.find(a => a.teacherId === teacher.id && a.date === todayStr);
                
                return (
                  <tr key={teacher.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-6 py-4">
                      <p className="font-bold text-slate-700 text-sm">{teacher.name}</p>
                      <p className="text-xs text-slate-400">ID: {teacher.id}</p>
                    </td>
                    <td className="px-6 py-4">
                      <span className="text-xs font-medium text-slate-500 bg-slate-100 px-2 py-1 rounded-md">{teacher.opsyen}</span>
                    </td>
                    <td className="px-6 py-4">
                      <div className="flex justify-center gap-1 bg-slate-100 p-1 rounded-lg w-max mx-auto">
                        <button 
                          onClick={() => setShift(teacher.id, 'PAGI')}
                          className={`px-3 py-1 text-[10px] font-bold rounded-md transition-all ${shift === 'PAGI' ? 'bg-white shadow-sm text-blue-600' : 'text-slate-400'}`}
                        >
                          PAGI
                        </button>
                        <button 
                          onClick={() => setShift(teacher.id, 'PETANG')}
                          className={`px-3 py-1 text-[10px] font-bold rounded-md transition-all ${shift === 'PETANG' ? 'bg-white shadow-sm text-purple-600' : 'text-slate-400'}`}
                        >
                          PETANG
                        </button>
                      </div>
                    </td>
                    <td className="px-6 py-4 text-right">
                      {present ? (
                        <span className="text-xs font-bold text-green-600 flex items-center justify-end gap-1">
                          <CheckCircle2 size={14} /> Hadir
                        </span>
                      ) : (
                        <span className="text-xs font-bold text-slate-300">Belum Sampai</span>
                      )}
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
}

function ReportsPanel({ attendance, configs, setView }) {
  const [range, setRange] = useState(7); // default 7 days

  // Weekly Analysis Data
  const reportData = useMemo(() => {
    const data = [];
    for(let i = range - 1; i >= 0; i--) {
      const d = new Date();
      d.setDate(d.getDate() - i);
      const dayKey = d.toISOString().split('T')[0];
      const count = attendance.filter(a => a.date === dayKey).length;
      data.push({
        day: d.toLocaleDateString('ms-MY', { weekday: 'short' }),
        jumlah: count
      });
    }
    return data;
  }, [attendance, range]);

  return (
    <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center gap-4">
        <button onClick={() => setView('admin')} className="p-2 bg-white border rounded-xl hover:bg-slate-50 transition-colors">
          <ChevronLeft className="text-slate-600" />
        </button>
        <div>
          <h1 className="text-2xl font-bold text-slate-800">Laporan Mingguan Kehadiran</h1>
          <p className="text-slate-500">Statistik kehadiran mengikut garis masa.</p>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {/* Main Chart */}
        <div className="lg:col-span-2 bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
          <div className="flex justify-between items-center mb-8">
            <h3 className="font-bold text-slate-700">Trend Kehadiran ({range} Hari)</h3>
            <select 
              value={range} 
              onChange={(e) => setRange(Number(e.target.value))}
              className="bg-slate-50 border rounded-lg px-3 py-1 text-sm font-medium outline-none"
            >
              <option value={7}>7 Hari Terakhir</option>
              <option value={14}>14 Hari Terakhir</option>
              <option value={30}>30 Hari Terakhir</option>
            </select>
          </div>
          <div className="h-72">
            <ResponsiveContainer width="100%" height="100%">
              <BarChart data={reportData}>
                <CartesianGrid strokeDasharray="3 3" vertical={false} stroke="#f1f5f9" />
                <XAxis dataKey="day" axisLine={false} tickLine={false} tick={{fontSize: 12, fill: '#64748b'}} />
                <YAxis axisLine={false} tickLine={false} tick={{fontSize: 12, fill: '#64748b'}} />
                <Tooltip 
                  cursor={{fill: '#f8fafc'}}
                  contentStyle={{borderRadius: '12px', border: 'none', boxShadow: '0 10px 15px -3px rgb(0 0 0 / 0.1)'}}
                />
                <Bar dataKey="jumlah" fill="#3b82f6" radius={[6, 6, 0, 0]} />
              </BarChart>
            </ResponsiveContainer>
          </div>
        </div>

        {/* Detailed Breakdown */}
        <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
           <h3 className="font-bold text-slate-700 mb-6">Ringkasan Lewat</h3>
           <div className="space-y-4">
              {TEACHER_LIST.slice(0, 6).map((t, i) => {
                const myAtt = attendance.filter(a => a.teacherId === t.id);
                const count = myAtt.length;
                return (
                  <div key={i} className="flex items-center justify-between border-b border-slate-50 pb-2">
                    <div className="max-w-[150px]">
                      <p className="text-xs font-bold text-slate-700 truncate">{t.name}</p>
                      <p className="text-[10px] text-slate-400">Pencapaian: {Math.round((count/range) * 100)}%</p>
                    </div>
                    <div className="w-16 h-2 bg-slate-100 rounded-full overflow-hidden">
                      <div className="h-full bg-blue-500" style={{ width: `${(count/range)*100}%` }}></div>
                    </div>
                  </div>
                );
              })}
           </div>
           <p className="text-[10px] text-slate-400 mt-6 text-center italic">Data berdasarkan rekod kemasukan sistem.</p>
        </div>
      </div>

      {/* Full Data Table Export View */}
      <div className="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="p-4 bg-slate-50 border-b flex justify-between items-center">
          <h3 className="font-bold text-slate-700 text-sm">Log Kehadiran Semua Guru</h3>
        </div>
        <div className="overflow-x-auto max-h-[400px]">
          <table className="w-full text-left text-xs">
            <thead className="sticky top-0 bg-white border-b shadow-sm z-10">
              <tr className="text-slate-500 font-bold uppercase">
                <th className="px-6 py-3">Tarikh</th>
                <th className="px-6 py-3">Guru</th>
                <th className="px-6 py-3">Sesi</th>
                <th className="px-6 py-3">Masuk</th>
                <th className="px-6 py-3">Pulang</th>
              </tr>
            </thead>
            <tbody className="divide-y">
              {attendance.sort((a,b) => b.date.localeCompare(a.date)).map((rec, i) => (
                <tr key={i} className="hover:bg-slate-50">
                  <td className="px-6 py-3 font-medium">{rec.date}</td>
                  <td className="px-6 py-3">{rec.teacherName}</td>
                  <td className="px-6 py-3">
                    <span className={`px-2 py-0.5 rounded uppercase font-bold text-[9px] ${rec.shift === 'PAGI' ? 'bg-blue-100 text-blue-600' : 'bg-purple-100 text-purple-600'}`}>
                      {rec.shift}
                    </span>
                  </td>
                  <td className="px-6 py-3 text-green-600 font-bold">{new Date(rec.checkIn).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' })}</td>
                  <td className="px-6 py-3 text-blue-600 font-bold">{rec.checkOut ? new Date(rec.checkOut).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' }) : '-'}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
}
