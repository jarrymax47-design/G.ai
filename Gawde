<!DOCTYPE html>
<html lang="en" class="dark theme-green">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Gawde.ai</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        primary: 'var(--theme-primary, #3b82f6)',
                        secondary: '#10b981',
                        darkBg: '#0b141a',
                        darkChat: '#111b21',
                        lightBg: '#f0f2f5',
                        lightChat: '#ffffff',
                    }
                }
            }
        }
    </script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        :root { --theme-primary: #3b82f6; }
        .theme-green { --theme-primary: #10b981; }
        .theme-purple { --theme-primary: #8b5cf6; }
        .theme-rose { --theme-primary: #f43f5e; }
        .theme-orange { --theme-primary: #f97316; }

        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
        .dark ::-webkit-scrollbar-thumb { background: #475569; }

        /* Chat Wallpaper Patterns */
        .chat-container {
            background-color: #e5e5f7;
            background-image:  repeating-radial-gradient( circle at 0 0, transparent 0, #e5e5f7 10px ), repeating-linear-gradient( #444cf708, #444cf708 );
            background-attachment: fixed;
            transition: background-color 0.3s ease;
        }
        .dark .chat-container {
            background-color: #0b141a;
            background-image: radial-gradient(#374151 1px, transparent 1px);
            background-size: 20px 20px;
            background-attachment: fixed;
        }

        .loading-dots:after {
            content: '.';
            animation: dots 1.5s steps(5, end) infinite;
        }
        @keyframes dots {
            0%, 20% { color: rgba(0,0,0,0); text-shadow: .25em 0 0 rgba(0,0,0,0), .5em 0 0 rgba(0,0,0,0); }
            40% { color: inherit; text-shadow: .25em 0 0 rgba(0,0,0,0), .5em 0 0 rgba(0,0,0,0); }
            60% { text-shadow: .25em 0 0 inherit, .5em 0 0 rgba(0,0,0,0); }
            80%, 100% { text-shadow: .25em 0 0 inherit, .5em 0 0 inherit; }
        }

        .toast-enter { animation: slideIn 0.3s ease-out forwards; }
        .toast-exit { animation: slideOut 0.3s ease-in forwards; }
        @keyframes slideIn { from { transform: translateY(100%); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        @keyframes slideOut { from { transform: translateY(0); opacity: 1; } to { transform: translateY(100%); opacity: 0; } }
    </style>
</head>
<body class="bg-lightBg dark:bg-darkBg text-gray-900 dark:text-gray-100 h-screen flex flex-col overflow-hidden transition-colors duration-300">

    <!-- Header -->
    <header class="bg-white dark:bg-gray-800 shadow-md p-4 flex justify-between items-center z-10 transition-colors duration-300">
        <div class="flex items-center gap-3">
            <button id="menuBtn" class="p-2 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors">
                <i data-lucide="menu" class="w-6 h-6"></i>
            </button>
            <div class="flex items-center gap-2">
                <div class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center text-white font-bold text-xl">G</div>
                <h1 class="text-xl font-bold tracking-tight">Gawde.ai</h1>
            </div>
        </div>
        
        <div class="flex items-center gap-3">
            <label class="flex items-center cursor-pointer gap-2" title="Enable Web Search">
                <div class="relative">
                    <input type="checkbox" id="searchGroundingToggle" class="sr-only">
                    <div class="block bg-gray-300 dark:bg-gray-600 w-10 h-6 rounded-full transition-colors"></div>
                    <div class="dot absolute left-1 top-1 bg-white w-4 h-4 rounded-full transition transform"></div>
                </div>
                <i data-lucide="globe" class="w-5 h-5 text-gray-500 dark:text-gray-400"></i>
            </label>
            <button id="newChatBtnHeader" class="p-2 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors text-gray-500 dark:text-gray-400" title="New Chat">
                <i data-lucide="plus" class="w-6 h-6"></i>
            </button>
        </div>
    </header>

    <!-- Sidebar Menu & Overlay -->
    <div id="sidebarOverlay" class="fixed inset-0 bg-black bg-opacity-50 z-40 hidden transition-opacity"></div>
    <aside id="sidebar" class="fixed top-0 left-0 w-72 h-full bg-white dark:bg-gray-800 shadow-2xl z-50 transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="p-5 flex justify-between items-center border-b dark:border-gray-700">
            <h2 class="text-lg font-bold">Settings</h2>
            <button id="closeMenuBtn" class="p-2 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
        </div>
        
        <div class="p-5 flex-1 overflow-y-auto flex flex-col gap-6">
            <!-- User Profile / Login -->
            <div id="authSection" class="bg-gray-50 dark:bg-gray-700/50 p-4 rounded-xl border border-gray-200 dark:border-gray-600">
                <div id="loggedOutView" class="flex flex-col items-center gap-3">
                    <button id="googleLoginBtn" class="w-full flex items-center justify-center gap-2 bg-white dark:bg-gray-800 border border-gray-300 dark:border-gray-600 text-gray-700 dark:text-white py-2 px-4 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition font-medium">
                        Sign in with Google
                    </button>
                </div>
                <div id="loggedInView" class="hidden flex flex-col items-center gap-3">
                    <img id="userAvatar" src="" alt="Profile" class="w-16 h-16 rounded-full border-2 border-primary object-cover">
                    <div class="text-center">
                        <p id="userName" class="font-bold"></p>
                        <button id="logoutBtn" class="text-sm text-red-500 hover:text-red-600 font-medium mt-2">Sign Out</button>
                    </div>
                </div>
            </div>

            <!-- Theme Settings -->
            <div>
                <label class="text-sm font-semibold text-gray-500 mb-2 block">Theme</label>
                <div class="flex items-center justify-between p-3 bg-gray-50 dark:bg-gray-700/50 rounded-xl border border-gray-200 dark:border-gray-600 mb-3">
                    <span class="font-medium">Dark Mode</span>
                    <label class="flex items-center cursor-pointer">
                        <div class="relative">
                            <input type="checkbox" id="themeToggle" class="sr-only" checked>
                            <div class="block bg-gray-300 dark:bg-primary w-10 h-6 rounded-full"></div>
                            <div class="dot absolute left-1 top-1 bg-white w-4 h-4 rounded-full transition transform translate-x-4"></div>
                        </div>
                    </label>
                </div>

                <div class="flex items-center justify-between px-1">
                    <button class="theme-btn w-8 h-8 rounded-full bg-blue-500 border-2 border-transparent hover:scale-110 transition" data-theme="default"></button>
                    <button class="theme-btn w-8 h-8 rounded-full bg-emerald-500 border-2 border-transparent hover:scale-110 transition ring-2 ring-emerald-500 ring-offset-2 ring-offset-gray-800" data-theme="theme-green"></button>
                    <button class="theme-btn w-8 h-8 rounded-full bg-purple-500 border-2 border-transparent hover:scale-110 transition" data-theme="theme-purple"></button>
                    <button class="theme-btn w-8 h-8 rounded-full bg-rose-500 border-2 border-transparent hover:scale-110 transition" data-theme="theme-rose"></button>
                    <button class="theme-btn w-8 h-8 rounded-full bg-orange-500 border-2 border-transparent hover:scale-110 transition" data-theme="theme-orange"></button>
                </div>
            </div>

            <div class="flex-grow"></div>
            
            <div class="flex flex-col gap-2">
                <button id="shareBtnSidebar" class="w-full flex items-center justify-center gap-2 bg-blue-50 dark:bg-blue-900/20 text-blue-600 dark:text-blue-400 hover:bg-blue-100 p-3 rounded-xl transition">
                    <i data-lucide="share-2" class="w-5 h-5"></i> Share App Link
                </button>
                <button id="clearChatBtnSidebar" class="w-full flex items-center justify-center gap-2 bg-red-50 dark:bg-red-900/20 text-red-600 dark:text-red-400 hover:bg-red-100 p-3 rounded-xl transition">
                    <i data-lucide="trash-2" class="w-5 h-5"></i> Clear Chat
                </button>
            </div>
        </div>
    </aside>

    <!-- Main Chat Area -->
    <main class="flex-1 overflow-y-auto p-4 chat-container flex flex-col gap-4" id="chatContainer">
        <div id="welcomeScreen" class="text-center py-10 opacity-70 mt-10">
            <div class="w-20 h-20 bg-primary/20 rounded-full flex items-center justify-center mx-auto mb-4">
                <i data-lucide="sparkles" class="w-10 h-10 text-primary"></i>
            </div>
            <h2 class="text-2xl font-bold mb-2">Welcome to Gawde.ai</h2>
            <p class="text-gray-600 dark:text-gray-400 max-w-md mx-auto mb-6">Ask me anything, enable web search, or try scanning a document!</p>
            <div class="flex flex-wrap justify-center gap-3">
                <button id="quickGenImageBtn" class="flex items-center gap-2 bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 px-4 py-2 rounded-full text-sm hover:bg-gray-50 shadow-sm">
                    <i data-lucide="image" class="w-4 h-4 text-purple-500"></i> Generate Image
                </button>
                <button id="quickScanDocBtn" class="flex items-center gap-2 bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 px-4 py-2 rounded-full text-sm hover:bg-gray-50 shadow-sm">
                    <i data-lucide="scan-line" class="w-4 h-4 text-secondary"></i> Document Scanner
                </button>
            </div>
        </div>
    </main>

    <!-- Input Area -->
    <footer class="bg-white/80 dark:bg-gray-800/80 backdrop-blur-md border-t border-gray-200 dark:border-gray-700 p-4 pb-6 transition-colors duration-300">
        <form id="chatForm" class="max-w-4xl mx-auto relative flex flex-col gap-2">
            <div id="attachmentPreview" class="hidden flex items-start gap-3 w-full bg-gray-50 dark:bg-gray-700/50 p-2 rounded-xl border border-gray-200 dark:border-gray-600">
                <div class="relative">
                    <img id="previewImg" src="" alt="Attachment" class="h-16 w-16 object-cover rounded-lg">
                    <button type="button" id="removeAttachmentBtn" class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full p-1 shadow-md hover:bg-red-600">
                        <i data-lucide="x" class="w-3 h-3"></i>
                    </button>
                </div>
            </div>

            <div class="flex items-end gap-2 relative">
                <input type="file" id="fileInput" accept="image/*" class="hidden">
                <button type="button" id="attachBtn" class="p-3 md:p-4 text-gray-500 hover:text-primary transition flex-shrink-0 bg-gray-100 dark:bg-gray-700 rounded-full">
                    <i data-lucide="paperclip" class="w-5 h-5"></i>
                </button>
                
                <div class="flex-1 bg-gray-100 dark:bg-gray-700 rounded-2xl border border-gray-300 dark:border-gray-600 overflow-hidden focus-within:ring-2 focus-within:ring-primary transition-all">
                    <textarea id="userInput" rows="1" placeholder="Ask your question..." class="w-full bg-transparent text-gray-900 dark:text-white p-3 md:p-4 outline-none resize-none max-h-32 min-h-[52px]" style="line-height: 1.5;"></textarea>
                </div>
                
                <button type="submit" id="sendBtn" class="bg-primary hover:opacity-90 text-white rounded-full p-3 md:p-4 flex-shrink-0 transition-transform active:scale-95 disabled:opacity-50">
                    <i data-lucide="send" class="w-5 h-5"></i>
                </button>
            </div>
        </form>
    </footer>

    <div id="toastContainer" class="fixed bottom-24 left-1/2 transform -translate-x-1/2 flex flex-col gap-2 z-50"></div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, GoogleAuthProvider, signInWithPopup, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ==========================================
        // 1. ADD YOUR GEMINI API KEY HERE
        // ==========================================
        const apiKey = "YOUR_GEMINI_API_KEY_HERE"; 

        // ==========================================
        // 2. ADD YOUR FIREBASE CONFIG HERE
        // ==========================================
        const firebaseConfig = {
            apiKey: "YOUR_FIREBASE_API_KEY",
            authDomain: "YOUR_PROJECT.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT.firebasestorage.app",
            messagingSenderId: "123456789",
            appId: "1:123456789:web:abcdef123456"
        };

        // --- Core Variables ---
        lucide.createIcons();
        let chatHistory = [];
        let isGenerating = false;
        let currentAttachment = null;
        let currentUser = null;
        let auth, db;

        // Initialize Firebase safely
        try {
            const app = initializeApp(firebaseConfig);
            auth = getAuth(app);
            db = getFirestore(app);

            onAuthStateChanged(auth, async (user) => {
                currentUser = user;
                if (user) {
                    document.getElementById('loggedOutView').classList.add('hidden');
                    document.getElementById('loggedInView').classList.remove('hidden');
                    document.getElementById('userName').textContent = user.displayName || 'User';
                    if(user.photoURL) document.getElementById('userAvatar').src = user.photoURL;
                    await loadHistoryFromDB(user);
                } else {
                    document.getElementById('loggedInView').classList.add('hidden');
                    document.getElementById('loggedOutView').classList.remove('hidden');
                }
            });

            document.getElementById('googleLoginBtn').addEventListener('click', async () => {
                try {
                    await signInWithPopup(auth, new GoogleAuthProvider());
                    showToast("Logged in!", "success");
                } catch (e) { showToast("Login failed. Check console.", "error"); console.error(e); }
            });
            document.getElementById('logoutBtn').addEventListener('click', () => signOut(auth));
        } catch (e) { console.error("Firebase setup failed:", e); }

        // --- Database Logic ---
        async function loadHistoryFromDB(user) {
            try {
                const docSnap = await getDoc(doc(db, 'gawde', 'users', user.uid, 'history'));
                if (docSnap.exists() && docSnap.data().messages) {
                    const saved = docSnap.data().messages;
                    if (saved.length > 0) {
                        chatHistory = saved;
                        document.getElementById('welcomeScreen').classList.add('hidden');
                        saved.forEach(msg => appendMessage(msg.role, msg.parts[0].text, msg.role === 'model'));
                    }
                }
            } catch(e) {}
        }
        async function saveHistoryToDB() {
            if (!currentUser || !db) return;
            try {
                const safeHistory = chatHistory.map(m => ({ role: m.role, parts: [{ text: m.parts[0].text || "[Image]" }]}));
                await setDoc(doc(db, 'gawde', 'users', currentUser.uid, 'history'), { messages: safeHistory });
            } catch(e) {}
        }

        // --- UI Interactions ---
        function showToast(msg, type='info') {
            const toast = document.createElement('div');
            toast.className = `bg-gray-800 text-white px-4 py-2 rounded-full shadow-lg text-sm flex gap-2 toast-enter`;
            toast.innerHTML = `<span>${msg}</span>`;
            document.getElementById('toastContainer').appendChild(toast);
            setTimeout(() => { toast.classList.replace('toast-enter', 'toast-exit'); setTimeout(() => toast.remove(), 300); }, 3000);
        }

        document.getElementById('menuBtn').onclick = () => { document.getElementById('sidebar').classList.toggle('-translate-x-full'); document.getElementById('sidebarOverlay').classList.toggle('hidden'); };
        document.getElementById('closeMenuBtn').onclick = document.getElementById('sidebarOverlay').onclick = document.getElementById('menuBtn').onclick;

        // Theme Toggle
        document.getElementById('themeToggle').onchange = (e) => {
            document.documentElement.classList.toggle('dark', e.target.checked);
            const dot = e.target.nextElementSibling.nextElementSibling;
            e.target.checked ? dot.classList.add('translate-x-4') : dot.classList.remove('translate-x-4');
        };

        // Theme Colors
        document.querySelectorAll('.theme-btn').forEach(btn => {
            btn.onclick = () => {
                document.documentElement.className = document.documentElement.className.replace(/theme-\w+/g, '').trim();
                if(btn.dataset.theme !== 'default') document.documentElement.classList.add(btn.dataset.theme);
                document.querySelectorAll('.theme-btn').forEach(b => b.classList.remove('ring-2'));
                btn.classList.add('ring-2');
            };
        });

        // New Chat & Clear Chat
        async function startNewChat() {
            chatHistory = [];
            document.getElementById('chatContainer').innerHTML = '';
            document.getElementById('chatContainer').appendChild(document.getElementById('welcomeScreen'));
            document.getElementById('welcomeScreen').classList.remove('hidden');
            if(currentUser && db) await deleteDoc(doc(db, 'gawde', 'users', currentUser.uid, 'history'));
        }
        document.getElementById('newChatBtnHeader').onclick = startNewChat;
        document.getElementById('clearChatBtnSidebar').onclick = () => { startNewChat(); document.getElementById('menuBtn').click(); };

        // Share
        document.getElementById('shareBtnSidebar').onclick = () => {
            navigator.clipboard.writeText(window.location.href);
            showToast("App Link Copied!");
        };

        // Attachments
        document.getElementById('attachBtn').onclick = () => document.getElementById('fileInput').click();
        document.getElementById('fileInput').onchange = (e) => {
            const file = e.target.files[0];
            if(!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                currentAttachment = 
