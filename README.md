<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Renelyn Buera - Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #0f0f0f 0%, #1a1a1a 100%);
    color: #e0e0e0;
    scroll-behavior: smooth;
    line-height: 1.6;
}

/* NAVIGATION */
nav {
    position: fixed;
    top: 0;
    width: 100%;
    background: rgba(15, 15, 15, 0.95);
    backdrop-filter: blur(10px);
    display: flex;
    justify-content: center;
    gap: 12px;
    padding: 15px 20px;
    z-index: 1000;
    box-shadow: 0 2px 15px rgba(0, 0, 0, 0.5);
    flex-wrap: wrap;
}

nav button {
    background: linear-gradient(135deg, #2a2a2a 0%, #3a3a3a 100%);
    color: #fff;
    border: 1px solid #444;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.95rem;
    font-weight: 500;
    transition: all 0.3s ease;
}

nav button:hover {
    background: linear-gradient(135deg, #444 0%, #555 100%);
    box-shadow: 0 4px 12px rgba(255, 255, 255, 0.1);
    transform: translateY(-2px);
}

nav button:active {
    transform: translateY(0);
}

/* SECTIONS */
section {
    padding: 120px 40px;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    max-width: 1000px;
    margin: 0 auto;
}

section:nth-child(odd) {
    background: linear-gradient(135deg, #0f0f0f 0%, #1a1a1a 100%);
}

section:nth-child(even) {
    background: linear-gradient(135deg, #1a1a1a 0%, #242424 100%);
}

section h2 {
    font-size: 2.8rem;
    margin-bottom: 2rem;
    text-align: center;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 1px;
    position: relative;
    display: inline-block;
}

section h2::after {
    content: '';
    position: absolute;
    bottom: -15px;
    left: 50%;
    transform: translateX(-50%);
    width: 80px;
    height: 3px;
    background: linear-gradient(90deg, transparent, #fff, transparent);
    border-radius: 2px;
}

/* HERO SECTION */
.hero {
    text-align: center;
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
    border-radius: 15px;
    padding: 100px 40px !important;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
    width: 100%;
}

.hero h1 {
    font-size: 4rem;
    margin-bottom: 1rem;
    color: #ffffff;
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
}

.hero p {
    font-size: 1.5rem;
    color: #aaaaaa;
    margin-bottom: 2rem;
}

/* CARD STYLING */
.card {
    background: linear-gradient(135deg, rgba(50, 50, 50, 0.5) 0%, rgba(60, 60, 60, 0.5) 100%);
    padding: 2rem;
    border-radius: 12px;
    margin-top: 2rem;
    line-height: 1.8;
    border: 1px solid #444;
    font-size: 1.05rem;
    text-align: justify;
    backdrop-filter: blur(10px);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    transition: all 0.3s ease;
}

.card:hover {
    border-color: #666;
    box-shadow: 0 6px 25px rgba(255, 255, 255, 0.1);
    transform: translateY(-3px);
}

/* BUTTONS */
.btn {
    padding: 12px 30px;
    background: linear-gradient(135deg, #ffffff 0%, #e0e0e0 100%);
    color: #000;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 1.5rem;
    font-size: 1rem;
    font-weight: 600;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(255, 255, 255, 0.2);
    display: inline-block;
}

.btn:hover {
    background: linear-gradient(135deg, #f0f0f0 0%, #d0d0d0 100%);
    box-shadow: 0 6px 20px rgba(255, 255, 255, 0.3);
    transform: translateY(-2px);
}

.btn:active {
    transform: translateY(0);
}

/* ICON GRID */
.icon-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 15px;
    margin-top: 2rem;
}

.icon {
    background: linear-gradient(135deg, #2d2d2d 0%, #3a3a3a 100%);
    padding: 20px;
    border-radius: 12px;
    text-align: center;
    font-size: 0.95rem;
    font-weight: 500;
    border: 1px solid #444;
    transition: all 0.3s ease;
    cursor: default;
}

.icon:hover {
    background: linear-gradient(135deg, #3a3a3a 0%, #474747 100%);
    border-color: #666;
    transform: translateY(-5px);
    box-shadow: 0 8px 20px rgba(255, 255, 255, 0.1);
}

/* CHATBOT */
.chatbot {
    position: fixed;
    bottom: 30px;
    right: 30px;
    width: 350px;
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
    border: 1px solid #444;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
    z-index: 999;
    display: flex;
    flex-direction: column;
    transition: all 0.3s ease;
}

.chatbot-header {
    background: linear-gradient(135deg, #333 0%, #4a4a4a 100%);
    padding: 15px;
    text-align: center;
    cursor: pointer;
    user-select: none;
    border-bottom: 1px solid #555;
}

.chatbot-header h3 {
    margin: 0;
    color: #fff;
    font-size: 1rem;
}

.minimize-btn {
    position: absolute;
    right: 15px;
    top: 15px;
    background: none;
    border: none;
    color: #fff;
    font-size: 1.2rem;
    cursor: pointer;
    padding: 5px;
}

.chatbox {
    height: 280px;
    overflow-y: auto;
    padding: 15px;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.chatbox-message {
    padding: 10px 12px;
    border-radius: 10px;
    font-size: 0.9rem;
    animation: slideIn 0.3s ease;
    word-wrap: break-word;
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.user-msg {
    background: #444;
    color: #fff;
    text-align: right;
    margin-left: 30px;
    border-radius: 12px 12px 0 12px;
}

.bot-msg {
    background: #555;
    color: #fff;
    text-align: left;
    margin-right: 30px;
    border-radius: 12px 12px 12px 0;
}

.chatbot-input-area {
    padding: 12px;
    border-top: 1px solid #444;
    display: flex;
    gap: 8px;
}

.chatbot input {
    flex: 1;
    padding: 10px;
    border: 1px solid #444;
    background: #2d2d2d;
    color: #fff;
    border-radius: 8px;
    font-size: 0.9rem;
    transition: all 0.3s ease;
}

.chatbot input::placeholder {
    color: #777;
}

.chatbot input:focus {
    outline: none;
    border-color: #666;
    background: #353535;
}

.send-btn {
    background: #ffffff;
    color: #000;
    border: none;
    padding: 10px 15px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.3s ease;
}

.send-btn:hover {
    background: #e0e0e0;
    transform: scale(1.05);
}

.send-btn:active {
    transform: scale(0.98);
}

.chatbot.minimized .chatbox,
.chatbot.minimized .chatbot-input-area {
    display: none;
}

/* SCROLLBAR */
.chatbox::-webkit-scrollbar {
    width: 6px;
}

.chatbox::-webkit-scrollbar-track {
    background: #2d2d2d;
    border-radius: 10px;
}

.chatbox::-webkit-scrollbar-thumb {
    background: #555;
    border-radius: 10px;
}

.chatbox::-webkit-scrollbar-thumb:hover {
    background: #777;
}

/* RESPONSIVE */
@media (max-width: 768px) {
    nav {
        gap: 8px;
        padding: 12px 10px;
    }

    nav button {
        padding: 8px 12px;
        font-size: 0.85rem;
    }

    section {
        padding: 80px 25px;
        margin: 0;
    }

    .hero {
        padding: 60px 25px !important;
    }

    .hero h1 {
        font-size: 2.5rem;
    }

    .hero p {
        font-size: 1.2rem;
    }

    section h2 {
        font-size: 2rem;
        margin-bottom: 1.5rem;
    }

    .card {
        padding: 1.5rem;
        margin-top: 1.5rem;
        font-size: 1rem;
    }

    .icon-grid {
        grid-template-columns: repeat(auto-fit, minmax(110px, 1fr));
        gap: 12px;
    }

    .icon {
        padding: 15px;
        font-size: 0.85rem;
    }

    .chatbot {
        width: 90%;
        max-width: 300px;
        bottom: 20px;
        right: 5%;
        left: auto;
    }
}

@media (max-width: 480px) {
    .hero h1 {
        font-size: 2rem;
    }

    .hero p {
        font-size: 1rem;
    }

    section h2 {
        font-size: 1.5rem;
    }

    section {
        padding: 60px 15px;
    }

    .card {
        padding: 1rem;
        font-size: 0.95rem;
    }

    .btn {
        padding: 10px 20px;
        font-size: 0.9rem;
    }

    .icon-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }

    nav {
        padding: 10px 5px;
        gap: 5px;
    }

    nav button {
        padding: 6px 10px;
        font-size: 0.75rem;
    }
}
</style>
</head>
<body>

<!-- NAVIGATION -->
<nav>
<button onclick="go('about')">About Me</button>
<button onclick="go('skills')">Skills</button>
<button onclick="go('services')">Services</button>
<button onclick="go('tools')">Tools</button>
<button onclick="go('contact')">Contacts</button>
</nav>

<!-- HERO SECTION -->
<section class="hero">
<h1>Renelyn Buera</h1>
<p>Graphic Designer | Virtual Assistant | Data Specialist</p>
<button class="btn" onclick="downloadCV()">📥 Download CV</button>
</section>

<!-- ABOUT SECTION -->
<section id="about">
<h2>About Me</h2>
<div class="card">
I'm Ren, a Graphic Designer and Virtual Assistant with a passion for helping businesses grow and streamline their operations. With expertise in creating clean, eye-catching designs and managing complex administrative tasks, I ensure that every project not only looks professional but also runs smoothly. From data entry and organization to email management and visual branding, I bring a meticulous approach to every task I undertake.
</div>
</section>

<!-- SKILLS SECTION -->
<section id="skills">
<h2>Skills</h2>
<div class="card">
<strong>Data Management:</strong> High-volume data entry and processing, data accuracy and validation, financial record management, spreadsheet optimization<br><br>
<strong>Design & Visual Content:</strong> Social media graphics and layouts, basic branding and visual design, image editing and layout composition, presentation design<br><br>
<strong>Administrative:</strong> Calendar management, email sorting and labeling, document formatting (Word, Google Docs, Excel), internet research, task organization
</div>
</section>

<!-- SERVICES SECTION -->
<section id="services">
<h2>Services I Provided</h2>
<div class="card">
✓ Calendar management (Google Calendar, Microsoft Outlook)<br>
✓ Data Entry & File Organization<br>
✓ Document Formatting (Word, Google Docs, Excel)<br>
✓ Email management, sorting & labeling<br>
✓ Presentation design and layout<br>
✓ Social media graphics creation<br>
✓ Internet research and data compilation<br>
✓ Task scheduling and project coordination<br>
✓ Customer support document preparation
</div>
</section>

<!-- TOOLS SECTION -->
<section id="tools">
<h2>Tools I Used</h2>
<div class="card">
<div class="icon-grid">
<div class="icon">📁 Google Drive</div>
<div class="icon">🏢 Google Workspace</div>
<div class="icon">✉️ Gmail</div>
<div class="icon">🎨 Canva</div>
<div class="icon">👥 Microsoft Teams</div>
<div class="icon">📧 Outlook</div>
<div class="icon">✅ ClickUp</div>
<div class="icon">📅 Google Calendar</div>
<div class="icon">🤖 ChatGPT</div>
</div>
</div>
</section>

<!-- CONTACT SECTION -->
<section id="contact">
<h2>Contacts</h2>
<div class="card">
<strong>📧 Email:</strong> buerarenelyn@gmail.com<br><br>
<strong>📱 Phone:</strong> +63 956 574 5110<br><br>
<strong>💼 LinkedIn:</strong> <a href="https://www.linkedin.com/in/renelyn-buera-157638397/" target="_blank" style="color: #aaa; text-decoration: none;">linkedin.com/in/renelyn-buera-157638397/</a>
</div>
</section>

<!-- CHATBOT -->
<div class="chatbot" id="chatbot">
<div class="chatbot-header">
<button class="minimize-btn" onclick="toggleChatbot()">−</button>
<h3>Ask Me Anything 🤖</h3>
</div>
<div class="chatbox" id="chat"></div>
<div class="chatbot-input-area">
<input id="input" placeholder="Ask about my skills..." onkeypress="handleChat(event)">
<button class="send-btn" onclick="sendChat()">Send</button>
</div>
</div>

<script>
const portfolioData = {
    name: "Renelyn Buera",
    role: "Graphic Designer & Virtual Assistant",
    skills: ["Data Entry", "Design", "Organization", "Email Management", "Calendar Management", "Document Formatting"],
    services: ["Calendar Management", "Data Entry", "Email Management", "Presentation Design", "Social Media Graphics", "Research"],
    tools: ["Google Drive", "Google Workspace", "Gmail", "Canva", "Teams", "Outlook", "ClickUp", "Google Calendar", "ChatGPT"],
    email: "buerarenelyn@gmail.com",
    phone: "+63 956 574 5110",
    linkedin: "linkedin.com/in/renelyn-buera-157638397/"
};

const responses = {
    greeting: [
        "Hi! I'm Renelyn's assistant. Ask me about skills, services, tools, or how to contact me! 👋",
        "Hello! Welcome to Renelyn's portfolio. What would you like to know?",
        "Hey! Feel free to ask me anything about Renelyn's background and experience! 🎨"
    ],
    name: [
        `I'm ${portfolioData.name}, a ${portfolioData.role}.`,
        `My name is ${portfolioData.name}. I'm a professional graphic designer and virtual assistant.`
    ],
    skills: [
        `My main skills include: ${portfolioData.skills.join(", ")} and more!`,
        `I'm proficient in: ${portfolioData.skills.slice(0, 4).join(", ")}.`
    ],
    services: [
        `I provide services in: ${portfolioData.services.join(", ")}.`,
        `My services include: ${portfolioData.services.slice(0, 3).join(", ")} and others.`
    ],
    tools: [
        `I work with: ${portfolioData.tools.join(", ")}.`,
        `My tools include: ${portfolioData.tools.slice(0, 5).join(", ")} and more!`
    ],
    contact: [
        `Email: ${portfolioData.email} | Phone: ${portfolioData.phone}`,
        `You can reach me at ${portfolioData.email} or call ${portfolioData.phone}.`
    ],
    email: [
        `My email is ${portfolioData.email}. Feel free to reach out!`,
        `Email me at: ${portfolioData.email}`
    ],
    phone: [
        `My phone number is ${portfolioData.phone}.`,
        `You can call me at: ${portfolioData.phone}`
    ],
    linkedin: [
        `Connect with me on LinkedIn: ${portfolioData.linkedin}`,
        `Find me on LinkedIn at: ${portfolioData.linkedin}`
    ],
    default: [
        "That's an interesting question! Feel free to ask me about my skills, services, tools, or contact information.",
        "I'm not sure about that, but ask me about my background, services, or how to contact me!",
        "Could you ask more specifically about my skills, experience, or contact details?"
    ]
};

function getRandomResponse(arr) {
    return arr[Math.floor(Math.random() * arr.length)];
}

function processInput(input) {
    const lower = input.toLowerCase().trim();

    if (lower.match(/^(hi|hello|hey|greetings|what's up)/i)) {
        return getRandomResponse(responses.greeting);
    }
    if (lower.includes("name")) {
        return getRandomResponse(responses.name);
    }
    if (lower.match(/role|position|job|what do you do/i)) {
        return getRandomResponse(responses.name);
    }
    if (lower.includes("skill")) {
        return getRandomResponse(responses.skills);
    }
    if (lower.includes("service")) {
        return getRandomResponse(responses.services);
    }
    if (lower.includes("tool")) {
        return getRandomResponse(responses.tools);
    }
    if (lower.match(/contact|reach|get in touch/i)) {
        return getRandomResponse(responses.contact);
    }
    if (lower.includes("email")) {
        return getRandomResponse(responses.email);
    }
    if (lower.includes("phone")) {
        return getRandomResponse(responses.phone);
    }
    if (lower.includes("linkedin")) {
        return getRandomResponse(responses.linkedin);
    }

    return getRandomResponse(responses.default);
}

function handleChat(e) {
    if (e.key === 'Enter') {
        sendChat();
    }
}

function sendChat() {
    const input = document.getElementById('input').value.trim();
    if (!input) return;

    const chatbox = document.getElementById('chat');
    
    // User message
    const userMsg = document.createElement('div');
    userMsg.className = 'chatbox-message user-msg';
    userMsg.textContent = input;
    chatbox.appendChild(userMsg);

    // Bot response
    setTimeout(() => {
        const response = processInput(input);
        const botMsg = document.createElement('div');
        botMsg.className = 'chatbox-message bot-msg';
        botMsg.textContent = response;
        chatbox.appendChild(botMsg);
        
        // Auto scroll to bottom
        chatbox.scrollTop = chatbox.scrollHeight;
    }, 300);

    document.getElementById('input').value = '';
    chatbox.scrollTop = chatbox.scrollHeight;
}

function go(id) {
    document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
}

function toggleChatbot() {
    document.getElementById('chatbot').classList.toggle('minimized');
}

function downloadCV() {
    const cvContent = `
RENELYN BUERA
Graphic Designer | Virtual Assistant | Data Specialist

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONTACT INFORMATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Email: ${portfolioData.email}
Phone: ${portfolioData.phone}
LinkedIn: ${portfolioData.linkedin}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROFESSIONAL SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Graphic Designer and Virtual Assistant with expertise in data management,
design, and administrative support. Dedicated to helping businesses streamline
operations and create professional visual content.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CORE COMPETENCIES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ Data Entry & Processing
✓ Document Management & Formatting
✓ Email & Calendar Management
✓ Graphic Design & Visual Content Creation
✓ Social Media Graphics
✓ Administrative Support
✓ Project Coordination
✓ Internet Research

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SERVICES PROVIDED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Calendar Management (Google Calendar, Outlook)
• Data Entry & File Organization
• Document Formatting (Word, Google Docs, Excel)
• Email Sorting & Management
• Presentation Design
• Social Media Graphics
• Internet Research & Data Compilation
• Task Scheduling & Coordination

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOOLS & PROFICIENCIES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Google Drive • Google Workspace • Gmail • Canva
Microsoft Teams • Outlook • ClickUp • Google Calendar
ChatGPT • Microsoft Office Suite • Adobe Basics

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Generated: ${new Date().toLocaleDateString()}
Download from: Renelyn Buera's Portfolio
    `;

    const blob = new Blob([cvContent], { type: 'text/plain' });
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = 'Renelyn_Buera_CV.txt';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    window.URL.revokeObjectURL(url);
}

// Initialize chatbot with welcome message
window.addEventListener('load', () => {
    setTimeout(() => {
        const chatbox = document.getElementById('chat');
        const welcome = document.createElement('div');
        welcome.className = 'chatbox-message bot-msg';
        welcome.textContent = getRandomResponse(responses.greeting);
        chatbox.appendChild(welcome);
    }, 500);
});
</script>

</body>
</html>
# buerarenelyn
