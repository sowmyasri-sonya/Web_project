# Web_project
import React, { useState, useEffect } from 'react';
import { Shield, MapPin, Phone, Users, Bell, User, Power, Mic, Video, Navigation, ShieldAlert, Plus, Trash2 } from 'lucide-react';

const API_BASE = "http://localhost:5000/api";

const App = () => {
  const [activeTab, setActiveTab] = useState('home');
  const [isSOSActive, setIsSOSActive] = useState(false);
  const [userData, setUserData] = useState({ profile: {}, contacts: [], history: [] });
  const [location, setLocation] = useState(null);

  // 1. Fetch Data from Backend
  useEffect(() => {
    fetch(`${API_BASE}/user`)
      .then(res => res.json())
      .then(data => setUserData(data));
    
    // Get real GPS location
    if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition((pos) => {
        setLocation({ lat: pos.coords.latitude, lng: pos.coords.longitude });
      });
    }
  }, []);

  // 2. Trigger SOS Action
  const handleSOS = async () => {
    setIsSOSActive(true);
    try {
      const response = await fetch(`${API_BASE}/sos/activate`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          location: location,
          timestamp: new Date().toISOString()
        })
      });
      const data = await response.json();
      setUserData(prev => ({ ...prev, history: [data.alertDetails, ...prev.history] }));
      
      // Real browser action: Trigger Audio Recording
      startRecording();
    } catch (err) {
      console.error("SOS Failed", err);
    }
  };

  const startRecording = () => {
    navigator.mediaDevices.getUserMedia({ audio: true, video: true })
      .then(stream => {
        console.log("Recording started for evidence...");
        // In a real app, pipe this stream to a cloud storage (S3/Firebase)
      });
  };

  // --- UI Components ---

  const HomeTab = () => (
    <div className="p-6 animate-in fade-in duration-500">
      <div className="flex justify-between items-center mb-10">
        <div>
          <h1 className="text-2xl font-bold">SafeGuard</h1>
          <p className="text-gray-500">Hi {userData.profile.name}, you are protected</p>
        </div>
        <div className="w-10 h-10 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold">
          {userData.profile.name?.charAt(0)}
        </div>
      </div>

      <div className="flex flex-col items-center justify-center py-10">
        <button 
          onClick={handleSOS}
          className="w-56 h-56 bg-red-500 rounded-full shadow-[0_0_50px_rgba(239,68,68,0.5)] border-[10px] border-white flex flex-col items-center justify-center active:scale-90 transition-all group"
        >
          <Power size={64} color="white" strokeWidth={3} />
          <span className="text-white font-black text-4xl mt-2">SOS</span>
        </button>
        <p className="mt-8 text-gray-400 font-medium animate-pulse text-sm">Tap in case of emergency</p>
      </div>

      <div className="grid grid-cols-2 gap-4 mt-10">
        <div className="bg-white p-4 rounded-3xl shadow-sm border border-gray-100">
          <Phone className="text-blue-600 mb-2" size={20} />
          <p className="font-bold text-sm">Police</p>
          <p className="text-[10px] text-gray-400">Direct Dial 112</p>
        </div>
        <div className="bg-white p-4 rounded-3xl shadow-sm border border-gray-100">
          <Shield className="text-green-600 mb-2" size={20} />
          <p className="font-bold text-sm">Safe Route</p>
          <p className="text-[10px] text-gray-400">AI pathfinding</p>
        </div>
      </div>
    </div>
  );

  const ContactsTab = () => (
    <div className="p-6">
      <h2 className="text-2xl font-bold mb-6">Trusted Contacts</h2>
      <div className="space-y-4">
        {userData.contacts.map(contact => (
          <div key={contact.id} className="bg-white p-4 rounded-2xl flex items-center justify-between shadow-sm">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center text-gray-500"><User size={20}/></div>
              <div>
                <p className="font-bold text-sm">{contact.name}</p>
                <p className="text-xs text-gray-400">{contact.phone}</p>
              </div>
            </div>
            <span className="text-[10px] bg-red-50 text-red-600 px-2 py-1 rounded-full font-bold">{contact.priority}</span>
          </div>
        ))}
        <button className="w-full py-4 border-2 border-dashed border-gray-200 rounded-2xl text-gray-400 flex items-center justify-center gap-2 text-sm font-bold">
          <Plus size={18} /> Add New Contact
        </button>
      </div>
    </div>
  );

  return (
    <div className="max-w-[420px] mx-auto min-h-screen bg-[#F9FAFB] relative overflow-hidden shadow-2xl border-x">
      {/* Emergency Overlay */}
      {isSOSActive && (
        <div className="fixed inset-0 bg-red-600 z-[100] p-8 flex flex-col items-center justify-center text-white">
          <ShieldAlert size={80} className="animate-bounce mb-6" />
          <h2 className="text-4xl font-black mb-2">ALERT SENT</h2>
          <p className="text-center opacity-90 mb-10">Emergency services and your {userData.contacts.length} contacts have been notified with your live location.</p>
          <div className="w-full space-y-4">
            <div className="bg-red-700 p-4 rounded-2xl flex items-center gap-4"><Mic className="animate-pulse"/> Audio Evidence Recording...</div>
            <div className="bg-red-700 p-4 rounded-2xl flex items-center gap-4"><MapPin className="animate-pulse"/> Live GPS Tracking Active</div>
          </div>
          <button 
            onClick={() => setIsSOSActive(false)}
            className="mt-12 px-10 py-4 bg-white text-red-600 rounded-full font-bold shadow-xl"
          >
            I AM SAFE NOW
          </button>
        </div>
      )}

      {/* Main Content */}
      <div className="pb-24">
        {activeTab === 'home' && <HomeTab />}
        {activeTab === 'contacts' && <ContactsTab />}
        {activeTab === 'alerts' && (
           <div className="p-6">
             <h2 className="text-2xl font-bold mb-6">Alert History</h2>
             {userData.history.map(item => (
               <div key={item.id} className="bg-white p-4 rounded-2xl mb-3 border-l-4 border-red-500 shadow-sm">
                 <p className="text-xs text-gray-400">{item.date}</p>
                 <p className="font-bold">{item.type} Activated</p>
                 <p className="text-xs text-blue-600 font-medium">{item.location}</p>
               </div>
             ))}
           </div>
        )}
      </div>

      {/* Navigation */}
      <nav className="fixed bottom-0 w-full max-w-[420px] bg-white border-t py-4 px-6 flex justify-between items-center z-50">
        <button onClick={() => setActiveTab('home')} className={`flex flex-col items-center ${activeTab === 'home' ? 'text-blue-600' : 'text-gray-400'}`}>
          <Shield size={20} /><span className="text-[10px] mt-1 font-bold">Safe</span>
        </button>
        <button onClick={() => setActiveTab('contacts')} className={`flex flex-col items-center ${activeTab === 'contacts' ? 'text-blue-600' : 'text-gray-400'}`}>
          <Users size={20} /><span className="text-[10px] mt-1 font-bold">Contacts</span>
        </button>
        <button onClick={() => setActiveTab('alerts')} className={`flex flex-col items-center ${activeTab === 'alerts' ? 'text-blue-600' : 'text-gray-400'}`}>
          <Bell size={20} /><span className="text-[10px] mt-1 font-bold">Alerts</span>
        </button>
      </nav>
    </div>
  );
};

export default App;
