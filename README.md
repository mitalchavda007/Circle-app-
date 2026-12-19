# Circle-app-```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Circle — Private Photo Sharing & Real-Time Messaging</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        obsidian: {
                            950: '#0b0b0f',
                            900: '#13131a',
                            800: '#1a1a24',
                            700: '#232332',
                            600: '#323246',
                        },
                        babypink: {
                            300: '#fbcfe8',
                            400: '#f7b2d9',
                            500: '#f4a3cf',
                            600: '#ec82bb',
                        },
                        skyaccent: {
                            400: '#60a5fa',
                            500: '#38bdf8',
                            600: '#0284c7',
                        }
                    },
                    boxShadow: {
                        'pink-glow': '0 0 20px -4px rgba(247, 178, 217, 0.25)',
                        'blue-glow': '0 0 20px -4px rgba(56, 189, 248, 0.2)',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #0b0b0f;
            color: #f4f4f6;
            -webkit-tap-highlight-color: transparent;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #232332;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #323246;
        }
        .fade-in {
            animation: fadeIn 0.22s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .heart-pop {
            animation: heartPop 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        @keyframes heartPop {
            0% { transform: scale(1); }
            50% { transform: scale(1.35); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col md:flex-row antialiased selection:bg-babypink-400/30 selection:text-babypink-300">

    <!-- Desktop Sidebar Navigation -->
    <aside class="hidden md:flex flex-col w-64 lg:w-72 bg-obsidian-900 border-r border-obsidian-700 h-screen sticky top-0 z-30 shrink-0">
        <!-- Brand Header -->
        <div class="p-6 flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-babypink-400 to-skyaccent-400 flex items-center justify-center text-obsidian-950 shadow-pink-glow">
                <i data-lucide="aperture" class="w-5 h-5 stroke-[2.5]"></i>
            </div>
            <div>
                <h1 class="font-display font-bold text-xl tracking-tight text-white leading-none">Circle</h1>
                <p class="text-xs text-babypink-400 mt-0.5 font-medium">Private &amp; Contact-Based</p>
            </div>
        </div>

        <!-- Primary Navigation -->
        <nav class="px-4 space-y-1.5 flex-1">
            <button onclick="window.switchTab('feed')" id="nav-feed" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm font-semibold transition-all">
                <i data-lucide="images" class="w-5 h-5"></i>
                <span>Shared Feed</span>
            </button>
            <button onclick="window.switchTab('messages')" id="nav-messages" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-2xl text-sm font-semibold transition-all">
                <div class="flex items-center gap-3">
                    <i data-lucide="message-circle-heart" class="w-5 h-5"></i>
                    <span>Messages</span>
                </div>
                <span id="msg-count-badge" class="hidden bg-skyaccent-500/20 text-skyaccent-400 text-[11px] font-bold px-2 py-0.5 rounded-full">0</span>
            </button>
            <button onclick="window.switchTab('contacts')" id="nav-contacts" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-2xl text-sm font-semibold transition-all">
                <div class="flex items-center gap-3">
                    <i data-lucide="users" class="w-5 h-5"></i>
                    <span>Contacts</span>
                </div>
                <span id="contact-count-badge" class="bg-obsidian-800 border border-obsidian-700 text-skyaccent-400 text-xs font-semibold px-2 py-0.5 rounded-full">0</span>
            </button>
        </nav>

        <!-- Primary CTAs -->
        <div class="p-4 space-y-2.5">
            <button onclick="window.openUploadModal()" class="w-full py-3 px-4 bg-babypink-400 hover:bg-babypink-500 text-obsidian-950 font-bold rounded-2xl shadow-pink-glow flex items-center justify-center gap-2 transition-all active:scale-[0.98]">
                <i data-lucide="plus-circle" class="w-5 h-5"></i>
                <span>Share Photo</span>
            </button>
            <button onclick="window.openAddContactModal()" class="w-full py-2.5 px-4 bg-obsidian-800 hover:bg-obsidian-700 border border-obsidian-700 text-skyaccent-400 font-semibold text-sm rounded-2xl flex items-center justify-center gap-2 transition-all">
                <i data-lucide="user-plus" class="w-4 h-4"></i>
                <span>Add Contact</span>
            </button>
        </div>

        <!-- Logged-in User Profile Footer -->
        <div class="p-4 border-t border-obsidian-700 bg-obsidian-950/60">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-full bg-babypink-400/20 border border-babypink-400/40 flex items-center justify-center text-babypink-300 font-bold text-sm shrink-0">
                    Y
                </div>
                <div class="flex-1 min-w-0">
                    <p class="text-xs font-semibold text-white truncate">Signed In (You)</p>
                    <p id="sidebar-user-id" class="text-[11px] text-skyaccent-400 truncate font-mono" title="Your User ID">Connecting...</p>
                </div>
            </div>
        </div>
    </aside>

    <!-- Mobile Top Header -->
    <header class="md:hidden sticky top-0 z-30 bg-obsidian-900/95 backdrop-blur-md border-b border-obsidian-700 px-4 py-3 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-xl bg-gradient-to-br from-babypink-400 to-skyaccent-400 flex items-center justify-center text-obsidian-950">
                <i data-lucide="aperture" class="w-4 h-4 stroke-[2.5]"></i>
            </div>
            <div>
                <h1 class="font-display font-bold text-base text-white leading-tight">Circle</h1>
                <p id="mobile-user-id" class="text-[10px] text-skyaccent-400 font-mono truncate max-w-[140px]">Connecting...</p>
            </div>
        </div>
        <div class="flex items-center gap-2">
            <button onclick="window.openAddContactModal()" class="p-2 bg-obsidian-800 border border-obsidian-700 text-skyaccent-400 rounded-xl" title="Add Contact">
                <i data-lucide="user-plus" class="w-4 h-4"></i>
            </button>
            <button onclick="window.openUploadModal()" class="bg-babypink-400 hover:bg-babypink-500 text-obsidian-950 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 shadow-pink-glow active:scale-95 transition-transform">
                <i data-lucide="camera" class="w-3.5 h-3.5"></i>
                <span>Share</span>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="flex-1 flex flex-col min-w-0 pb-24 md:pb-8">

        <!-- VIEW 1: SHARED PHOTO FEED -->
        <section id="view-feed" class="view-section w-full max-w-2xl mx-auto px-4 sm:px-6 pt-5 md:pt-8 fade-in">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
                <div>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white tracking-tight">Shared Moments</h2>
                    <p class="text-sm text-zinc-400 mt-1">Only people you save and tag in your Circle appear here.</p>
                </div>
                <button onclick="window.openUploadModal()" class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 bg-babypink-400 hover:bg-babypink-500 text-obsidian-950 text-sm font-bold rounded-xl transition-colors shadow-pink-glow">
                    <i data-lucide="image-plus" class="w-4 h-4"></i>
                    <span>Share Photo</span>
                </button>
            </div>

            <!-- Saved Contact Tag Filter Bar -->
            <div class="mb-6">
                <div class="flex items-center gap-2 overflow-x-auto pb-2" id="feed-filter-bar">
                    <!-- Populated dynamically from saved contacts -->
                </div>
            </div>

            <!-- Photo Feed Posts -->
            <div id="photo-feed-list" class="space-y-6">
                <!-- Populated dynamically from Firestore -->
            </div>
        </section>

        <!-- VIEW 2: REAL-TIME MESSAGES (GROUP & 1-ON-1) -->
        <section id="view-messages" class="view-section hidden w-full h-[calc(100vh-130px)] md:h-screen flex flex-col md:flex-row fade-in">
            <!-- Threads Sidebar -->
            <div id="chat-list-pane" class="w-full md:w-80 lg:w-96 bg-obsidian-900 md:border-r border-obsidian-700 flex flex-col h-full shrink-0">
                <div class="p-4 sm:p-5 border-b border-obsidian-700 flex items-center justify-between">
                    <div>
                        <h2 class="font-display text-xl font-bold text-white">Messages</h2>
                        <p class="text-xs text-zinc-400 mt-0.5">Real-time chat with your saved contacts only.</p>
                    </div>
                    <button onclick="window.openAddContactModal()" class="p-2 bg-obsidian-800 hover:bg-obsidian-700 border border-obsidian-700 text-skyaccent-400 rounded-xl transition-colors" title="Add Contact">
                        <i data-lucide="user-plus" class="w-4 h-4"></i>
                    </button>
                </div>
                <div id="chat-threads-list" class="flex-1 overflow-y-auto divide-y divide-obsidian-800">
                    <!-- Populated dynamically -->
                </div>
            </div>

            <!-- Active Chat Pane -->
            <div id="chat-active-pane" class="hidden md:flex flex-1 flex-col bg-obsidian-950 h-full min-w-0">
                <!-- Chat Header -->
                <div class="bg-obsidian-900 border-b border-obsidian-700 px-4 sm:px-6 py-3.5 flex items-center justify-between shrink-0">
                    <div class="flex items-center gap-3 min-w-0">
                        <button onclick="window.closeMobileChat()" class="md:hidden p-2 -ml-2 text-zinc-300 hover:bg-obsidian-800 rounded-xl">
                            <i data-lucide="arrow-left" class="w-5 h-5"></i>
                        </button>
                        <div id="active-chat-avatar" class="shrink-0"></div>
                        <div class="min-w-0">
                            <h3 id="active-chat-name" class="font-semibold text-white truncate">Group Circle Chat</h3>
                            <p id="active-chat-status" class="text-xs text-skyaccent-400 truncate">0 saved contacts</p>
                        </div>
                    </div>
                    <button onclick="window.triggerChatImageUpload()" title="Attach photo" class="p-2 text-skyaccent-400 hover:bg-obsidian-800 rounded-xl transition-colors">
                        <i data-lucide="image" class="w-5 h-5"></i>
                    </button>
                </div>

                <!-- Messages Stream -->
                <div id="chat-messages-stream" class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
                    <!-- Real messages from Firestore only (NO auto-replies) -->
                </div>

                <!-- Attached Photo Preview Bar -->
                <div id="chat-photo-preview-bar" class="hidden px-4 py-2.5 bg-obsidian-900 border-t border-obsidian-700 flex items-center gap-3">
                    <img id="chat-photo-preview-img" src="" class="w-12 h-12 rounded-xl object-cover border border-obsidian-700">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-white">Photo attached</p>
                        <p class="text-[11px] text-zinc-400">Ready to send</p>
                    </div>
                    <button onclick="window.clearChatPhotoAttachment()" class="p-1.5 text-zinc-400 hover:text-babypink-400 hover:bg-obsidian-800 rounded-lg">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- Composer -->
                <form onsubmit="window.handleSendMessage(event)" class="bg-obsidian-900 border-t border-obsidian-700 p-3 sm:p-4 flex items-center gap-2 shrink-0">
                    <label class="p-2.5 text-skyaccent-400 hover:bg-obsidian-800 rounded-xl cursor-pointer transition-colors shrink-0" title="Attach image">
                        <i data-lucide="paperclip" class="w-5 h-5"></i>
                        <input id="chat-file-input" type="file" accept="image/*" class="hidden" onchange="window.handleChatImageUpload(event)">
                    </label>
                    <input type="text" id="chat-input" placeholder="Write a message..." autocomplete="off"
                        class="flex-1 bg-obsidian-800 focus:bg-obsidian-950 border border-obsidian-700 focus:border-babypink-400 rounded-2xl px-4 py-2.5 text-sm text-white placeholder:text-zinc-500 outline-none transition-all">
                    <button type="submit" class="p-2.5 sm:px-4 sm:py-2.5 bg-babypink-400 hover:bg-babypink-500 text-obsidian-950 rounded-2xl font-bold text-sm flex items-center gap-1.5 shadow-pink-glow active:scale-95 transition-all shrink-0">
                        <i data-lucide="send" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Send</span>
                    </button>
                </form>
            </div>
        </section>

        <!-- VIEW 3: SAVED CONTACTS -->
        <section id="view-contacts" class="view-section hidden w-full max-w-4xl mx-auto px-4 sm:px-6 pt-5 md:pt-8 fade-in">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                <div>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white tracking-tight">Saved Contacts</h2>
                    <p class="text-sm text-zinc-400 mt-1">No strangers. Only the friends or partner you explicitly save here.</p>
                </div>
                <button onclick="window.openAddContactModal()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-babypink-400 hover:bg-babypink-500 text-obsidian-950 text-sm font-bold rounded-2xl shadow-pink-glow transition-all active:scale-95">
                    <i data-lucide="user-plus" class="w-4 h-4"></i>
                    <span>Add Contact</span>
                </button>
            </div>

            <div id="contacts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- Populated dynamically -->
            </div>
        </section>
    </main>

    <!-- Mobile Bottom Navigation Bar -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-obsidian-900/95 backdrop-blur-md border-t border-obsidian-700 px-2 py-2 flex items-center justify-around">
        <button onclick="window.switchTab('feed')" id="m-nav-feed" class="m-nav-btn flex flex-col items-center gap-1 px-4 py-1.5 rounded-2xl text-xs font-semibold transition-colors">
            <i data-lucide="images" class="w-5 h-5"></i>
            <span>Feed</span>
        </button>
        <button onclick="window.switchTab('messages')" id="m-nav-messages" class="m-nav-btn flex flex-col items-center gap-1 px-4 py-1.5 rounded-2xl text-xs font-semibold transition-colors">
            <i data-lucide="message-circle-heart" class="w-5 h-5"></i>
            <span>Messages</span>
        </button>
        <button onclick="window.switchTab('contacts')" id="m-nav-contacts" class="m-nav-btn flex flex-col items-center gap-1 px-4 py-1.5 rounded-2xl text-xs font-semibold transition-colors">
            <i data-lucide="users" class="w-5 h-5"></i>
            <span>Contacts</span>
        </button>
    </nav>

    <!-- MODAL: SHARE PHOTO -->
    <div id="upload-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/75 backdrop-blur-sm">
        <div class="bg-obsidian-900 border border-obsidian-700 w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden max-h-[90vh] flex flex-col fade-in">
            <div class="px-6 py-4 border-b border-obsidian-700 flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Share a Moment</h3>
                <button onclick="window.closeUploadModal()" class="p-2 text-zinc-400 hover:text-white hover:bg-obsidian-800 rounded-xl transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="window.handleCreatePost(event)" class="p-6 overflow-y-auto space-y-5">
                <!-- Photo Picker -->
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-babypink-400 mb-2">Photo</label>
                    <div id="upload-preview-area" class="hidden relative rounded-2xl overflow-hidden bg-obsidian-950 aspect-video mb-3 border border-obsidian-700">
                        <img id="upload-preview-img" src="" class="w-full h-full object-cover">
                        <button type="button" onclick="window.clearUploadPreview()" class="absolute top-2 right-2 bg-black/75 text-white p-1.5 rounded-full hover:bg-black transition-colors">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>
                    <label class="flex items-center justify-center gap-2 px-4 py-3 border-2 border-dashed border-obsidian-700 hover:border-babypink-400 bg-obsidian-950 hover:bg-obsidian-800/60 rounded-2xl cursor-pointer transition-all text-sm font-medium text-white">
                        <i data-lucide="upload-cloud" class="w-4 h-4 text-babypink-400"></i>
                        <span>Upload photo from device</span>
                        <input type="file" id="upload-file-input" accept="image/*" class="hidden" onchange="window.handlePostFileSelect(event)">
                    </label>
                    <div class="mt-2.5">
                        <input type="url" id="upload-url-input" oninput="window.handlePostUrlInput(event)" placeholder="Or paste
