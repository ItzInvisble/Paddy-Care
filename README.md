# Paddy-Care
Help to cure Paddy plants diseases by scanning the leaves of the Paddy plant
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PaddyCare - AI Plant Health Diagnosis</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #2e7d32;
            --primary-dark: #1b5e20;
            --secondary-color: #4caf50;
            --bg-color: #e8f5e9;
            --card-bg: #ffffff;
            --text-color: #333333;
            --light-text: #666666;
            --border-color: #e0e0e0;
            --danger-color: #d32f2f;
            --chat-bubble-color: #dcf8c6;
        }

        /* --- Global Reset & Typography --- */
        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            box-sizing: border-box;
            position: relative;
        }

        /* --- Welcome Pop-up Notification --- */
        #welcome-popup {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: var(--primary-dark);
            color: white;
            padding: 10px 15px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
            display: flex;
            align-items: center;
            opacity: 0; 
            transform: translateX(100%); 
            transition: opacity 0.4s ease-in-out, transform 0.4s ease-in-out;
            z-index: 1010;
            font-size: 1rem;
            font-weight: 600;
        }

        #welcome-popup.show {
            opacity: 1;
            transform: translateX(0); 
        }

        #welcome-popup .icon {
            font-size: 1.5rem;
            margin-right: 10px;
            line-height: 1;
        }

        #welcome-popup p {
            margin: 0;
            line-height: 1;
        }
        
        /* --- Splash Screen --- */
        #splash-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--bg-color) 0%, var(--card-bg) 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;
            z-index: 1000;
            transition: opacity 0.5s ease-out;
        }

        .splash-content {
            max-width: 550px;
            padding: 40px;
            background-color: white;
            border-radius: 20px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
        }

        #splash-screen h1 {
            font-size: 3.8rem;
            color: var(--primary-dark);
            font-weight: 800;
            margin-bottom: 5px;
            animation: bounceIn 1s ease-out;
            letter-spacing: -1px;
        }

        #splash-screen .tagline {
            font-size: 1.3rem;
            color: var(--secondary-color);
            font-weight: 600;
            margin-bottom: 20px;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.05);
        }

        #splash-screen p {
            font-size: 1.1rem;
            color: var(--light-text);
            margin-bottom: 40px;
        }
        
        @keyframes bounceIn {
            0% { transform: scale(0.5); opacity: 0; }
            80% { transform: scale(1.05); opacity: 1; }
            100% { transform: scale(1); }
        }

        /* --- Main Application Container --- */
        #main-app-container {
            width: 90%;
            max-width: 700px;
            background-color: var(--card-bg);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 30px;
            text-align: center;
            display: none;
        }
        
        header h1 {
            color: var(--primary-color);
            font-weight: 700;
            margin-bottom: 5px;
            font-size: 2.5rem;
        }

        header p {
            color: var(--light-text);
            margin-bottom: 5px;
            font-size: 1.1rem;
        }

        #user-info {
            font-size: 0.9rem; 
            color: var(--primary-color); 
            font-weight: 600; 
            margin-bottom: 30px; 
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        /* --- Upload Area --- */
        .upload-area {
            border: 3px dashed var(--border-color);
            border-radius: 10px;
            padding: 40px 20px;
            cursor: pointer;
            transition: border-color 0.3s, background-color 0.3s, transform 0.2s;
            display: block;
        }

        .upload-area:hover {
            border-color: var(--primary-color);
            background-color: #f1f8e9;
            transform: scale(1.01);
        }

        .upload-area input[type="file"] {
            display: none;
        }

        .upload-icon {
            font-size: 60px;
            color: var(--light-text);
            margin-bottom: 10px;
        }

        .upload-text {
            color: var(--light-text);
            font-weight: 600;
            font-size: 1.1em;
        }

        /* --- Preview --- */
        .preview-container {
            margin-top: 25px;
            display: none;
            text-align: center;
        }
        
        #preview {
            max-width: 100%;
            max-height: 350px;
            height: auto;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            object-fit: cover;
        }

        /* --- Button --- */
        .btn {
            background-color: var(--primary-color);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 50px;
            font-size: 17px;
            font-weight: 600;
            cursor: pointer;
            margin-top: 25px;
            transition: background-color 0.3s, transform 0.2s, opacity 0.3s, box-shadow 0.2s;
            box-shadow: 0 4px 10px rgba(46, 125, 50, 0.3);
        }

        .btn:hover:not(:disabled) {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(46, 125, 50, 0.4);
        }

        .btn:disabled {
            background-color: var(--light-text);
            cursor: not-allowed;
            opacity: 0.6;
            box-shadow: none;
        }
        
        /* Specific Start Button Styling */
        #start-diagnosis-btn {
            background-color: var(--secondary-color);
            padding: 15px 40px;
            font-size: 1.2rem;
            box-shadow: 0 4px 10px rgba(76, 175, 80, 0.5);
        }
        
        #start-diagnosis-btn:hover:not(:disabled) {
            background-color: var(--primary-color);
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(76, 175, 80, 0.6);
        }

        /* --- Results Container --- */
        .results-container {
            margin-top: 30px;
            background-color: #f9f9f9;
            padding: 25px;
            border-radius: 10px;
            text-align: left;
            border-left: 5px solid var(--primary-color);
            display: none;
            transition: all 0.5s ease-in-out;
        }

        .results-container h3 {
            color: var(--primary-color);
            margin-top: 0;
            font-weight: 700;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
            margin-bottom: 10px;
        }
        
        .results-container .danger-diagnosis {
            color: var(--danger-color);
        }
        
        .results-container .healthy-diagnosis {
            color: var(--primary-dark);
        }

        .results-container h4 {
            color: var(--text-color);
            margin-top: 20px;
            margin-bottom: 10px;
            font-weight: 600;
        }

        .results-container ul {
            padding-left: 20px;
            list-style-type: none;
        }
        
        .results-container ul li {
            margin-bottom: 10px;
            position: relative;
            padding-left: 20px;
        }
        
        .results-container ul li::before {
            content: '🌿';
            position: absolute;
            left: 0;
            color: var(--secondary-color);
        }

        .results-container strong {
            font-weight: 600;
        }

        /* --- Loader --- */
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid var(--primary-color);
            border-radius: 50%;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
            margin: 20px auto 10px auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* --- History Container Styles --- */
        #history-section {
            width: 100%;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid var(--border-color);
            text-align: left;
        }

        #history-section h2 {
            color: var(--primary-dark);
            font-size: 1.8rem;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .history-item {
            background-color: #f1f8e9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            border-left: 4px solid var(--secondary-color);
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
            transition: transform 0.2s;
        }
        
        .history-item.unhealthy {
             border-left-color: var(--danger-color);
             background-color: #fdeaea;
        }
        
        .history-item:hover {
            transform: translateY(-2px);
        }

        .history-item p {
            margin: 5px 0;
            font-size: 0.95rem;
            line-height: 1.4;
        }

        .history-item .date {
            font-size: 0.8rem;
            color: var(--light-text);
            display: block;
            margin-bottom: 5px;
        }

        .history-item strong {
            color: var(--primary-dark);
        }
        
        /* --- Chat Styles --- */
        #chat-section {
            width: 100%;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid var(--border-color);
            text-align: left;
        }

        #chat-section h2 {
            color: var(--primary-dark);
            font-size: 1.8rem;
            margin-bottom: 20px;
            font-weight: 700;
        }

        #chat-messages {
            height: 300px;
            overflow-y: auto;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 15px;
            background-color: #f9fff9;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .chat-message {
            max-width: 80%;
            padding: 10px;
            border-radius: 15px;
            font-size: 0.95rem;
            line-height: 1.4;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
            word-wrap: break-word;
        }

        .chat-message.self {
            background-color: var(--chat-bubble-color);
            align-self: flex-end;
            border-bottom-right-radius: 2px;
        }

        .chat-message.other {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            align-self: flex-start;
            border-bottom-left-radius: 2px;
        }
        
        .chat-message .username {
            font-weight: 600;
            font-size: 0.8rem;
            margin-bottom: 2px;
            display: block;
            color: var(--primary-dark);
        }

        .chat-message.self .username {
            color: var(--primary-color);
        }
        
        .chat-message .timestamp {
            font-size: 0.7rem;
            color: var(--light-text);
            margin-top: 5px;
            text-align: right;
            display: block;
        }

        .chat-input-container {
            display: flex;
            gap: 10px;
        }

        #message-input {
            flex-grow: 1;
            padding: 10px;
            border-radius: 20px;
            border: 1px solid var(--border-color);
            font-family: 'Poppins', sans-serif;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        #message-input:focus {
            outline: none;
            border-color: var(--secondary-color);
            box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.2);
        }

        #send-button {
            background-color: var(--secondary-color);
            border-radius: 20px;
            padding: 10px 20px;
            font-size: 1rem;
            margin-top: 0; /* Override .btn margin-top */
            box-shadow: 0 4px 10px rgba(76, 175, 80, 0.3);
        }
        
        #send-button:hover:not(:disabled) {
            background-color: var(--primary-color);
            transform: translateY(-1px);
        }
    </style>
</head>
<body>
    <!-- 1. SPLASH SCREEN OVERLAY -->
    <div id="splash-screen">
        <div class="splash-content">
            <h1>PaddyCare AI</h1>
            <p class="tagline">The Future of Crop Health Monitoring</p>
            <!-- Custom Leaf SVG Icon -->
            <svg xmlns="http://www.w3.org/2000/svg" width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="var(--primary-dark)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="margin-bottom: 20px;">
                <path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 19 1.4 21 3c-1.5 1.9-4.8 5.4-6.8 11.2A7 7 0 0 1 11 20z"></path>
                <path d="M14 6L9 11"></path>
                <path d="M16 4l-4 4"></path>
                <path d="M8 12l4-4"></path>
            </svg>

            <p>PaddyCare uses multimodal AI to analyze visual symptoms on rice leaves and provide instant, actionable diagnoses and treatment recommendations. Ensure you have a clear, well-lit image of the affected leaf before starting.</p>
            
            <button class="btn" id="start-diagnosis-btn">Start Diagnosis</button>
        </div>
    </div>
    
    <!-- 2. MAIN APPLICATION CONTAINER (Initially hidden) -->
    <div class="main-container" id="main-app-container">
        <header>
            <h1>PaddyCare</h1>
            <p>Your AI-powered tool for a healthy paddy harvest. Upload an image of a leaf to begin.</p>
            <!-- User ID display for multi-user context -->
            <p id="user-info">Connecting...</p>
        </header>

        <label for="file-input" class="upload-area" id="upload-label">
            <div class="upload-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" fill="currentColor" class="bi bi-camera" viewBox="0 0 16 16">
                    <path d="M15 12a1 1 0 0 1-1 1H2a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1h1.172a3 3 0 0 0 2.12-.879L6.634 3.22a.5.5 0 0 1 .353-.146H9a.5.5 0 0 1 .353.146l1.342 1.341A3 3 0 0 0 12.828 5H14a1 1 0 0 1 1 1v6zM2 4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2h-1.172a2 2 0 0 1-1.414-.586l-1.342-1.341A2 2 0 0 0 9.828 2H6.172a2 2 0 0 0-1.414.586L3.414 4H2z"/>
                    <path fill-rule="evenodd" d="M8 9.5a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5zM8 11a3.5 3.5 0 1 0 0-7 3.5 3.5 0 0 0 0 7z"/>
                </svg>
            </div>
            <p class="upload-text">Click to upload or drag an image here</p>
            <input type="file" id="file-input" accept="image/*">
        </label>
        
        <div class="preview-container" id="preview-container">
            <img id="preview" src="#" alt="Paddy Leaf Image Preview">
        </div>

        <button class="btn" id="analyze-button" role="status" style="display: none;" disabled>Analyze Plant</button>

        <div class="results-container" id="results-container">
            <p id="initial-message">Ready to diagnose? Upload a clear photo of a paddy leaf to get started.</p>
        </div>
        
        <!-- HISTORY SECTION -->
        <div id="history-section">
            <h2>Diagnosis History</h2>
            <div id="history-list">
                <p style="color: var(--light-text);">Loading history...</p>
            </div>
        </div>
        
        <!-- CHAT SECTION -->
        <div id="chat-section">
            <h2>Community Discussion</h2>
            <div id="chat-messages">
                <p style="color: var(--light-text); text-align: center;">Join the conversation...</p>
            </div>
            <div class="chat-input-container">
                <input type="text" id="message-input" placeholder="Type a message or share a tip...">
                <button class="btn" id="send-button">Send</button>
            </div>
        </div>

    </div>

    <!-- 3. Welcome Pop-up Notification (appears on load) -->
    <div id="welcome-popup">
        <span class="icon">🌾</span>
        <p>Welcome to the PaddyCare App!</p>
    </div>
    
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        // NOTE: We added serverTimestamp here for chat messages
        import { getFirestore, collection, addDoc, onSnapshot, query, setLogLevel, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- Global Firebase and App Configuration ---
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const apiKey = ""; 

        let app, db, auth;
        let userId = null; 

        setLogLevel('Debug');
        
        // --- DOM Elements ---
        const splashScreen = document.getElementById('splash-screen');
        const mainAppContainer = document.getElementById('main-app-container');
        const startButton = document.getElementById('start-diagnosis-btn');
        const fileInput = document.getElementById('file-input');
        const preview = document.getElementById('preview');
        const previewContainer = document.getElementById('preview-container');
        const resultsContainer = document.getElementById('results-container');
        const analyzeButton = document.getElementById('analyze-button');
        const welcomePopup = document.getElementById('welcome-popup');
        const userInfoDisplay = document.getElementById('user-info');
        const historyList = document.getElementById('history-list');
        // New Chat Elements
        const chatMessages = document.getElementById('chat-messages');
        const messageInput = document.getElementById('message-input');
        const sendButton = document.getElementById('send-button');

        // --- Utility Functions ---
        const handleApiError = (message) => {
            resultsContainer.innerHTML = `
                <h3 class="danger-diagnosis">⚠️ Analysis Failed</h3>
                <p><strong>Error:</strong> ${message}</p>
                <p>The AI model could not return a valid diagnosis. Please try again with a clear, well-focused image.</p>
            `;
            resultsContainer.style.borderLeftColor = 'var(--danger-color)';
        };

        const formatTimestamp = (timestamp) => {
            if (!timestamp) return 'Unknown Date';
            try {
                // Handle Firestore Timestamp object or ISO string
                const date = timestamp.toDate ? timestamp.toDate() : new Date(timestamp);
                return date.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
            } catch {
                return 'Time Error';
            }
        }
        
        const formatUserId = (id) => {
            return id.substring(0, 4) + '...' + id.substring(id.length - 4);
        }

        // --- Firebase Initialization and Auth ---

        async function initializeFirebase() {
            try {
                if (Object.keys(firebaseConfig).length > 0) {
                    app = initializeApp(firebaseConfig);
                    auth = getAuth(app);
                    db = getFirestore(app);

                    onAuthStateChanged(auth, async (user) => {
                        if (!user) {
                            const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
                            if (initialAuthToken) {
                                await signInWithCustomToken(auth, initialAuthToken);
                            } else {
                                await signInAnonymously(auth);
                            }
                            user = auth.currentUser;
                        }
                        userId = user.uid || crypto.randomUUID();
                        userInfoDisplay.textContent = `User ID: ${userId}`;
                        setupHistoryListener();
                        setupChatListener(); // Start the chat listener
                    });
                } else {
                    userInfoDisplay.textContent = "Firebase is not configured.";
                }
            } catch (error) {
                console.error("Firebase setup error:", error);
                userInfoDisplay.textContent = "Error setting up Firebase.";
            }
        }
        
        // --- Firestore Save Function (Diagnosis) ---

        async function saveDiagnosisToFirestore(diagnosisData) {
            if (!db || !userId) return;
            try {
                // Using the public path for common diagnosis storage/reference
                const collectionPath = `/artifacts/${appId}/public/data/paddycare_diagnoses`;
                await addDoc(collection(db, collectionPath), {
                    userId: userId,
                    timestamp: new Date().toISOString(),
                    ...diagnosisData
                });
                console.log("Diagnosis saved successfully to Firestore.");
            } catch (error) {
                console.error("Error saving diagnosis to Firestore:", error);
            }
        }
        
        // --- Firestore History Listener ---
        function setupHistoryListener() {
            if (!db) return;
            const collectionPath = `/artifacts/${appId}/public/data/paddycare_diagnoses`;
            const q = query(collection(db, collectionPath));

            onSnapshot(q, (snapshot) => {
                let items = [];
                snapshot.forEach((doc) => {
                    const data = doc.data();
                    // Basic client-side filtering to show only the current user's data
                    if (data.userId === userId) {
                        items.push({ id: doc.id, ...data });
                    }
                });
                
                // Sort by timestamp (most recent first)
                items.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

                renderHistory(items);
            }, (error) => {
                console.error("Error fetching history:", error);
                historyList.innerHTML = `<p style="color: var(--danger-color);">Could not load history.</p>`;
            });
        }

        // --- Render History Function ---
        function renderHistory(diagnoses) {
            historyList.innerHTML = ''; // Clear previous entries
            if (diagnoses.length === 0) {
                historyList.innerHTML = `<p style="color: var(--light-text); text-align: center; margin-top: 10px;">No previous diagnoses found.</p>`;
                return;
            }

            diagnoses.forEach(item => {
                const isHealthy = item.diagnosis.toLowerCase().includes("healthy");
                const historyItem = document.createElement('div');
                historyItem.className = 'history-item' + (isHealthy ? '' : ' unhealthy');
                
                historyItem.innerHTML = `
                    <span class="date">${formatTimestamp(item.timestamp)}</span>
                    <p><strong>Diagnosis:</strong> ${item.diagnosis} (${item.confidence})</p>
                    <p><strong>Notes:</strong> ${item.notes.substring(0, 80)}...</p>
                    <p style="font-size: 0.9rem; color: var(--primary-dark); margin-top: 5px;">Click to re-analyze or see full details on the main screen.</p>
                `;
                
                historyList.appendChild(historyItem);
            });
        }

        // --- Firestore Chat Functions ---

        const CHAT_COLLECTION = `/artifacts/${appId}/public/data/paddycare_chat`;

        async function sendMessage() {
            const messageText = messageInput.value.trim();
            if (!messageText || !db || !userId) return;

            try {
                await addDoc(collection(db, CHAT_COLLECTION), {
                    userId: userId,
                    text: messageText,
                    timestamp: serverTimestamp() // Use server timestamp for accurate ordering
                });
                messageInput.value = ''; // Clear input after sending
            } catch (error) {
                console.error("Error sending message:", error);
            }
        }
        
        function setupChatListener() {
            if (!db) return;
            // Query ordered by timestamp
            const q = query(collection(db, CHAT_COLLECTION));

            onSnapshot(q, (snapshot) => {
                const messages = [];
                snapshot.forEach((doc) => {
                    messages.push({ id: doc.id, ...doc.data() });
                });
                renderChat(messages);
            }, (error) => {
                console.error("Error fetching chat messages:", error);
                chatMessages.innerHTML = `<p style="color: var(--danger-color); text-align: center;">Could not load chat messages.</p>`;
            });
        }

        function renderChat(messages) {
            chatMessages.innerHTML = ''; // Clear previous messages
            
            if (messages.length === 0) {
                 chatMessages.innerHTML = `<p style="color: var(--light-text); text-align: center;">No messages yet. Start the discussion!</p>`;
                 return;
            }

            // Ensure messages are sorted by timestamp if they weren't in the query (though they should be)
            messages.sort((a, b) => (a.timestamp?.seconds || 0) - (b.timestamp?.seconds || 0));

            messages.forEach(msg => {
                const isSelf = msg.userId === userId;
                const messageDiv = document.createElement('div');
                messageDiv.className = 'chat-message ' + (isSelf ? 'self' : 'other');

                const senderName = isSelf ? 'You' : formatUserId(msg.userId);
                
                messageDiv.innerHTML = `
                    <span class="username">${senderName}</span>
                    <p>${msg.text}</p>
                    <span class="timestamp">${formatTimestamp(msg.timestamp)}</span>
                `;
                
                chatMessages.appendChild(messageDiv);
            });
            
            // Scroll to the bottom of the chat box
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }


        // --- Gemini API Call for Multimodal Analysis ---

        async function analyzeImageWithGemini(base64Image) {
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
            
            // Extract mimeType and raw base64 data
            const [mimeType, data] = base64Image.split(';base64,');
            const mimeTypeClean = mimeType.replace('data:', '');

            // System prompt for the rice plant pathologist persona and structured JSON output
            const systemPrompt = `You are a world-class agricultural pathologist specializing in rice (paddy) crops, named PaddyCare AI. Your task is to analyze the provided image of a rice leaf for diseases or deficiencies. Provide a clear, concise diagnosis and actionable recommendations. The response MUST be a single, valid JSON object following the provided schema, with no additional text or markdown formatting outside the JSON.`;
            
            const userQuery = "Analyze this image of a rice leaf. Based on the visual evidence, provide a diagnosis, confidence level, notes about the symptoms, and specific treatment, prevention, and general advice.";
            
            const payload = {
                contents: [
                    {
                        role: "user",
                        parts: [
                            { text: userQuery },
                            {
                                inlineData: {
                                    mimeType: mimeTypeClean,
                                    data: data
                                }
                            }
                        ]
                    }
                ],
                config: {
                    // Force the model to return JSON structure
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "OBJECT",
                        properties: {
                            diagnosis: { type: "STRING", description: "The primary disease or health status (e.g., 'Rice Blast', 'Healthy Plant')." },
                            confidence: { type: "STRING", description: "The confidence level as a percentage string (e.g., '95%')." },
                            notes: { type: "STRING", description: "A brief description of the observed symptoms or health condition." },
                            treatment: { type: "STRING", description: "Specific, actionable treatment recommendations." },
                            prevention: { type: "STRING", description: "Long-term prevention strategies." },
                            advice: { type: "STRING", description: "General advice for crop management." }
                        },
                        required: ["diagnosis", "confidence", "notes", "treatment", "prevention", "advice"]
                    }
                },
                systemInstruction: {
                    parts: [{ text: systemPrompt }]
                }
            };

            for (let attempt = 0; attempt < 5; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        throw new Error(`HTTP error! status: ${response.status}`);
                    }

                    const result = await response.json();
                    const jsonText = result.candidates?.[0]?.content?.parts?.[0]?.text;
                    
                    if (!jsonText) {
                         throw new Error("Empty response or missing content from API.");
                    }

                    // Attempt to parse the JSON string
                    const diagnosisResult = JSON.parse(jsonText);
                    return diagnosisResult;

                } catch (error) {
                    console.warn(`Attempt ${attempt + 1} failed. Retrying in ${Math.pow(2, attempt)}s.`, error);
                    if (attempt === 4) throw new Error("API call failed after multiple retries.");
                    await new Promise(res => setTimeout(res, Math.pow(2, attempt) * 1000));
                }
            }
        }
        
        // --- Display Results Function ---
        function displayDiagnosisResult(diagnosisResult) {
            resultsContainer.style.display = 'block';
            
            const isHealthy = diagnosisResult.diagnosis.toLowerCase().includes("healthy");
            const diagnosisClass = isHealthy ? "healthy-diagnosis" : "danger-diagnosis";
            const diagnosisIcon = isHealthy ? '✅' : '⚠️';
            
            resultsContainer.style.borderLeftColor = isHealthy ? 'var(--primary-color)' : 'var(--danger-color)';
            
            // Display the results
            resultsContainer.innerHTML = `
                <h3><span class="${diagnosisClass}">${diagnosisIcon} Diagnosis: ${diagnosisResult.diagnosis}</span></h3>
                <p><strong>Confidence:</strong> ${diagnosisResult.confidence}</p>
                <p><em>${diagnosisResult.notes}</em></p>
                
                <h4>📝 Recommended Actions:</h4>
                <ul>
                    <li><strong>Treatment:</strong> ${diagnosisResult.treatment}</li>
                    <li><strong>Prevention:</strong> ${diagnosisResult.prevention}</li>
                    <li><strong>General Advice:</strong> ${diagnosisResult.advice}</li>
                </ul>
                <p style="font-size: 0.85rem; color: var(--light-text); margin-top: 15px;">
                    Diagnosis recorded for user ${userId}.
                </p>
            `;
        }


        // --- Event Listeners ---

        function showWelcomePopup() {
            welcomePopup.classList.add('show');
            setTimeout(() => {
                welcomePopup.style.opacity = '0';
                setTimeout(() => {
                    welcomePopup.style.display = 'none';
                }, 500); 
            }, 4000);
        }

        window.onload = () => {
            initializeFirebase();
            showWelcomePopup();
        };


        startButton.addEventListener('click', () => {
            splashScreen.style.opacity = '0';
            setTimeout(() => {
                splashScreen.style.display = 'none';
                mainAppContainer.style.display = 'flex';
                mainAppContainer.style.flexDirection = 'column';
                mainAppContainer.style.alignItems = 'center';
            }, 500);
        });

        fileInput.addEventListener('change', function(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    preview.src = e.target.result;
                    previewContainer.style.display = 'block';
                    analyzeButton.style.display = 'block';
                    analyzeButton.disabled = false;
                    
                    resultsContainer.style.display = 'none';
                    resultsContainer.innerHTML = '<p id="initial-message">Ready to diagnose? Upload a clear photo of a paddy leaf to get started.</p>';
                    resultsContainer.style.borderLeftColor = 'var(--primary-color)';
                };
                // Read file as Data URL (base64) for the Gemini API call
                reader.readAsDataURL(file);
            }
        });

        analyzeButton.addEventListener('click', async function() {
            if (!fileInput.files[0] || !preview.src) {
                resultsContainer.style.display = 'block';
                resultsContainer.style.borderLeftColor = 'var(--danger-color)';
                resultsContainer.innerHTML = `<p style="text-align:center; color: var(--danger-color); font-weight: 600;">❌ Please upload an image first to begin the diagnosis.</p>`;
                return;
            }

            // --- Loading State ---
            analyzeButton.disabled = true;
            analyzeButton.textContent = 'Analyzing...';
            resultsContainer.style.display = 'block';
            resultsContainer.innerHTML = '<div class="loader" role="status" aria-label="Analyzing"></div><p style="text-align:center;">Analyzing Image with PaddyCare AI... This may take a moment.</p>';
            resultsContainer.style.borderLeftColor = 'var(--primary-color)'; 

            try {
                const diagnosisResult = await analyzeImageWithGemini(preview.src);
                
                if (!diagnosisResult || !diagnosisResult.diagnosis) {
                     throw new Error("AI returned an unusable diagnosis structure.");
                }

                // Save result to Firestore
                await saveDiagnosisToFirestore(diagnosisResult);
                
                // Display the results
                displayDiagnosisResult(diagnosisResult);

            } catch (e) {
                console.error("AI Analysis failed:", e);
                handleApiError(e.message || "An unknown error occurred during AI analysis.");
            } finally {
                // Re-enable and reset the button
                analyzeButton.disabled = false;
                analyzeButton.textContent = 'Analyze Plant';
            }
        });
        
        // Chat Send Listener (Handles both button click and Enter key press)
        sendButton.addEventListener('click', sendMessage);
        messageInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });

    </script>
</body>
</html>
