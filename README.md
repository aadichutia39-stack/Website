```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Personal AI Workspace</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <!-- Marked.js for Markdown Rendering -->
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <!-- Highlight.js for Code Syntax Highlighting -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        surface: {
                            950: '#09090b',
                            900: '#121215',
                            800: '#1c1c21',
                            700: '#27272e',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Scrollbar for sleek dark aesthetic */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #27272e;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #3f3f46;
        }

        /* Markdown Content Styling */
        .prose pre {
            background-color: #0d0d10 !important;
            border: 1px solid #27272e;
            border-radius: 0.75rem;
            padding: 1rem;
            overflow-x: auto;
            margin-top: 0.75rem;
            margin-bottom: 0.75rem;
            position: relative;
        }
        .prose code {
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.875rem;
        }
        .prose :not(pre) > code {
            background-color: #27272e;
            color: #e4e4e7;
            padding: 0.15rem 0.4rem;
            border-radius: 0.375rem;
        }
        .prose p {
            margin-bottom: 0.75rem;
            line-height: 1.65;
        }
        .prose p:last-child {
            margin-bottom: 0;
        }
        .prose ul, .prose ol {
            margin-left: 1.5rem;
            margin-bottom: 0.75rem;
        }
        .prose ul {
            list-style-type: disc;
        }
        .prose ol {
            list-style-type: decimal;
        }
        .prose li {
            margin-bottom: 0.25rem;
        }
        .prose h1, .prose h2, .prose h3 {
            font-weight: 600;
            color: #f4f4f5;
            margin-top: 1.25rem;
            margin-bottom: 0.5rem;
        }
        .prose h1 { font-size: 1.25rem; }
        .prose h2 { font-size: 1.125rem; }
        .prose h3 { font-size: 1rem; }
        .prose a {
            color: #60a5fa;
            text-decoration: underline;
        }
        .prose blockquote {
            border-left: 3px solid #3b82f6;
            padding-left: 1rem;
            color: #a1a1aa;
            font-style: italic;
            margin: 0.75rem 0;
        }

        /* Typing indicator animation */
        .typing-dot {
            animation: typingBounce 1.4s infinite ease-in-out both;
        }
        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes typingBounce {
            0%, 80%, 100% { transform: scale(0); opacity: 0.4; }
            40% { transform: scale(1); opacity: 1; }
        }
    </style>
</head>
<body class="bg-surface-950 text-zinc-100 font-sans antialiased h-[100dvh] flex flex-col overflow-hidden selection:bg-indigo-500/30 selection:text-indigo-200">

    <!-- Top Navigation Header -->
    <header class="flex-none h-16 border-b border-zinc-800/80 bg-surface-900/80 backdrop-blur-md px-4 sm:px-6 flex items-center justify-between z-20">
        <!-- Brand & Active Model -->
        <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center shadow-lg shadow-indigo-500/20">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
            </div>
            <div>
                <div class="flex items-center gap-2">
                    <h1 class="font-semibold text-base sm:text-lg tracking-tight text-zinc-100">Personal AI</h1>
                    <span id="active-model-badge" class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-zinc-800 text-zinc-300 border border-zinc-700/60">
                        gemini-2.5-flash
                    </span>
                </div>
                <p class="text-xs text-zinc-400 hidden sm:block">Local-first private assistant</p>
            </div>
        </div>

        <!-- Right Controls: API Status, Clear Chat, Settings -->
        <div class="flex items-center gap-2 sm:gap-3">
            <!-- API Key Status Pill -->
            <button id="status-pill-btn" onclick="openSettings()" title="Click to configure API Key" class="flex items-center gap-2 px-3 py-1.5 rounded-full text-xs font-medium border transition-all duration-200 cursor-pointer">
                <span id="status-dot" class="w-2 h-2 rounded-full"></span>
                <span id="status-text">Checking Key...</span>
            </button>

            <!-- Clear Chat Button -->
            <button id="clear-chat-btn" onclick="requestClearChat()" title="Clear Conversation" class="p-2.5 rounded-xl text-zinc-400 hover:text-zinc-100 hover:bg-surface-800 border border-transparent hover:border-zinc-700/60 transition-all duration-200">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
            </button>

            <!-- Settings Button -->
            <button id="settings-btn" onclick="openSettings()" title="AI Settings & API Key" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-surface-800 hover:bg-surface-700 text-zinc-200 border border-zinc-700/70 transition-all duration-200 shadow-sm">
                <svg class="w-5 h-5 text-indigo-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
                <span class="text-sm font-medium hidden sm:inline">Settings</span>
            </button>
        </div>
    </header>

    <!-- Main Chat Scroll Container -->
    <main id="chat-container" class="flex-1 overflow-y-auto px-4 sm:px-6 py-6 scroll-smooth">
        <div id="messages-wrapper" class="max-w-3xl mx-auto space-y-6 pb-4">
            <!-- Empty / Welcome State (Dynamically toggled) -->
            <div id="empty-state" class="flex flex-col items-center justify-center text-center py-12 sm:py-20 px-4">
                <div class="w-16 h-16 rounded-2xl bg-gradient-to-tr from-indigo-500/20 to-purple-500/20 border border-indigo-500/30 flex items-center justify-center mb-6 shadow-xl">
                    <svg class="w-8 h-8 text-indigo-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.75" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
                    </svg>
                </div>
                <h2 class="text-2xl sm:text-3xl font-bold text-zinc-100 tracking-tight mb-2">Your Personal AI Workspace</h2>
                <p class="text-zinc-400 max-w-md text-sm sm:text-base mb-8 leading-relaxed">
                    Your API key and chat history stay strictly in your browser's local storage. Configure your key in Settings to start chatting.
                </p>

                <!-- Quick Setup Callout (Shown when no API key is configured) -->
                <div id="no-key-banner" class="w-full max-w-md bg-amber-500/10 border border-amber-500/30 rounded-2xl p-4 mb-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-left">
                    <div class="flex items-start gap-3">
                        <svg class="w-5 h-5 text-amber-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                        </svg>
                        <div>
                            <h3 class="text-sm font-semibold text-amber-300">API Key Required</h3>
                            <p class="text-xs text-amber-200/80 mt-0.5">Add your Google Gemini or OpenAI-compatible API key to begin.</p>
                        </div>
                    </div>
                    <button onclick="openSettings()" class="w-full sm:w-auto shrink-0 px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-zinc-950 font-semibold text-xs transition-colors cursor-pointer">
                        Set API Key
                    </button>
                </div>

                <!-- Starter Prompts -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 w-full max-w-xl text-left">
                    <button onclick="useStarterPrompt('Explain quantum computing like I am a software engineer.')" class="p-3.5 rounded-2xl bg-surface-900 hover:bg-surface-800 border border-zinc-800 hover:border-zinc-700 transition-all group">
                        <p class="text-sm font-medium text-zinc-200 group-hover:text-indigo-300 transition-colors">Explain a complex topic</p>
                        <p class="text-xs text-zinc-500 mt-1 truncate">Quantum computing for engineers...</p>
                    </button>
                    <button onclick="useStarterPrompt('Write a clean Python script to parse a CSV file and summarize numeric columns.')" class="p-3.5 rounded-2xl bg-surface-900 hover:bg-surface-800 border border-zinc-800 hover:border-zinc-700 transition-all group">
                        <p class="text-sm font-medium text-zinc-200 group-hover:text-indigo-300 transition-colors">Write clean code</p>
                        <p class="text-xs text-zinc-500 mt-1 truncate">Python CSV summary script...</p>
                    </button>
                    <button onclick="useStarterPrompt('Help me brainstorm 5 unique weekend side-project ideas using modern web APIs.')" class="p-3.5 rounded-2xl bg-surface-900 hover:bg-surface-800 border border-zinc-800 hover:border-zinc-700 transition-all group">
                        <p class="text-sm font-medium text-zinc-200 group-hover:text-indigo-300 transition-colors">Brainstorm ideas</p>
                        <p class="text-xs text-zinc-500 mt-1 truncate">Weekend side-project ideas...</p>
                    </button>
                    <button onclick="useStarterPrompt('Review and improve the clarity of this email: Hi team, just checking in on the Q4 deliverables.')" class="p-3.5 rounded-2xl bg-surface-900 hover:bg-surface-800 border border-zinc-800 hover:border-zinc-700 transition-all group">
                        <p class="text-sm font-medium text-zinc-200 group-hover:text-indigo-300 transition-colors">Draft & refine writing</p>
                        <p class="text-xs text-zinc-500 mt-1 truncate">Polish professional communication...</p>
                    </button>
                </div>
            </div>

            <!-- Dynamic Messages List -->
            <div id="messages-list" class="space-y-6"></div>
        </div>
    </main>

    <!-- Bottom Input Bar -->
    <footer class="flex-none bg-surface-950/90 backdrop-blur-md border-t border-zinc-800/80 px-4 sm:px-6 py-3 sm:py-4">
        <div class="max-w-3xl mx-auto">
            <form id="chat-form" onsubmit="handleSendMessage(event)" class="relative flex items-end gap-2 bg-surface-900 border border-zinc-700/80 focus-within:border-indigo-500/80 focus-within:ring-2 focus-within:ring-indigo-500/20 rounded-2xl p-2 shadow-lg transition-all">
                <textarea
                    id="message-input"
                    rows="1"
                    placeholder="Message your Personal AI... (Shift+Enter for new line)"
                    class="w-full bg-transparent text-zinc-100 placeholder-zinc-500 text-sm sm:text-base px-3 py-2 max-h-40 resize-none focus:outline-none leading-relaxed"
                    onkeydown="handleInputKeydown(event)"
                    oninput="autoResizeTextarea(this)"
                ></textarea>
                <button
                    type="submit"
                    id="send-btn"
                    title="Send Message"
                    class="shrink-0 p-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 disabled:bg-zinc-800 disabled:text-zinc-600 text-white transition-all duration-200 shadow-md cursor-pointer disabled:cursor-not-allowed"
                >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
                    </svg>
                </button>
            </form>
            <div class="flex items-center justify-between mt-2 px-1 text-[11px] text-zinc-500">
                <span>Stored locally in your browser</span>
                <span id="footer-model-label">Provider: Google Gemini</span>
            </div>
        </div>
    </footer>

    <!-- SETTINGS MODAL / DRAWER -->
    <div id="settings-modal" class="fixed inset-0 z-50 hidden" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <!-- Backdrop -->
        <div onclick="closeSettings()" class="fixed inset-0 bg-black/70 backdrop-blur-sm transition-opacity"></div>

        <!-- Modal Container -->
        <div class="fixed inset-0 overflow-y-auto">
            <div class="flex min-h-full items-end sm:items-center justify-center p-0 sm:p-4">
                <div class="relative w-full sm:max-w-lg bg-surface-900 border-t sm:border border-zinc-800 rounded-t-3xl sm:rounded-2xl shadow-2xl overflow-hidden transform transition-all">
                    
                    <!-- Modal Header -->
                    <div class="px-6 py-4 border-b border-zinc-800 flex items-center justify-between bg-surface-900">
                        <div class="flex items-center gap-2.5">
                            <div class="p-2 rounded-xl bg-indigo-500/10 text-indigo-400">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z" />
                                </svg>
                            </div>
                            <div>
                                <h3 class="text-base font-semibold text-zinc-100" id="modal-title">AI Configuration</h3>
                                <p class="text-xs text-zinc-400">Settings are saved locally in your browser</p>
                            </div>
                        </div>
                        <button onclick="closeSettings()" class="p-2 rounded-xl text-zinc-400 hover:text-zinc-100 hover:bg-surface-800 transition-colors">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>

                    <!-- Modal Body -->
                    <div class="p-6 space-y-5 max-h-[75vh] overflow-y-auto">
                        
                        <!-- Provider Selection -->
                        <div>
                            <label class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-2">API Provider</label>
                            <div class="grid grid-cols-2 gap-2.5">
                                <button type="button" id="provider-gemini-btn" onclick="selectProvider('gemini')" class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-xl border text-sm font-medium transition-all cursor-pointer">
                                    <span>Google Gemini</span>
                                </button>
                                <button type="button" id="provider-openai-btn" onclick="selectProvider('openai')" class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-xl border text-sm font-medium transition-all cursor-pointer">
                                    <span>OpenAI / Custom</span>
                                </button>
                            </div>
                        </div>

                        <!-- API Key Input -->
                        <div>
                            <div class="flex items-center justify-between mb-1.5">
                                <label for="api-key-input" class="block text-sm font-medium text-zinc-200">Personal API Key</label>
                                <a id="get-key-link" href="https://aistudio.google.com/app/apikey" target="_blank" rel="noopener noreferrer" class="text-xs text-indigo-400 hover:text-indigo-300 underline">
                                    Get Gemini Key &rarr;
                                </a>
                            </div>
                            <div class="relative">
                                <input
                                    type="password"
                                    id="api-key-input"
                                    placeholder="AIzaSy..."
                                    autocomplete="off"
                                    class="w-full bg-surface-950 border border-zinc-700 focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/20 rounded-xl pl-3.5 pr-20 py-2.5 text-sm text-zinc-100 placeholder-zinc-600 focus:outline-none font-mono"
                            
