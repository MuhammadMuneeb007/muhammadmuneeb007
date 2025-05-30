<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Muhammad Muneeb - Terminal</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: #0c0c0c;
            color: #00ff00;
            font-family: 'JetBrains Mono', monospace;
            font-size: 14px;
            line-height: 1.4;
            overflow-x: hidden;
        }
        
        .terminal {
            min-height: 100vh;
            padding: 20px;
            background: linear-gradient(45deg, #0c0c0c 0%, #1a1a1a 100%);
        }
        
        .terminal-header {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            padding: 10px;
            background: #1e1e1e;
            border-radius: 8px 8px 0 0;
            border: 1px solid #333;
        }
        
        .window-controls {
            display: flex;
            gap: 8px;
            margin-right: 15px;
        }
        
        .control {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }
        
        .close { background: #ff5f57; }
        .minimize { background: #ffbd2e; }
        .maximize { background: #28ca42; }
        
        .terminal-title {
            color: #ffffff;
            font-weight: 700;
        }
        
        .prompt {
            color: #00ff00;
            margin-right: 8px;
        }
        
        .command {
            color: #ffffff;
        }
        
        .output {
            margin: 10px 0;
            padding-left: 20px;
        }
        
        .cursor {
            background: #00ff00;
            animation: blink 1s infinite;
        }
        
        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }
        
        @keyframes typewriter {
            from { width: 0; }
            to { width: 100%; }
        }
        
        .typing {
            overflow: hidden;
            white-space: nowrap;
            border-right: 2px solid #00ff00;
            animation: typewriter 2s steps(40) 1s forwards, blink 1s infinite;
        }
        
        .directory {
            color: #64b5f6;
        }
        
        .file {
            color: #ffffff;
        }
        
        .executable {
            color: #4caf50;
        }
        
        .tech-badge {
            display: inline-block;
            background: #1e1e1e;
            color: #00ff00;
            padding: 2px 8px;
            margin: 2px;
            border: 1px solid #00ff00;
            border-radius: 4px;
            font-size: 12px;
        }
        
        .ascii-art {
            color: #ffab00;
            font-size: 12px;
            line-height: 1.2;
            margin: 15px 0;
        }
        
        .stats {
            color: #03dac6;
            margin: 10px 0;
        }
        
        .warning {
            color: #ff9800;
        }
        
        .success {
            color: #4caf50;
        }
        
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .command-section {
            margin: 20px 0;
            opacity: 0;
            animation: fadeIn 0.8s ease-in forwards;
        }
        
        .command-section:nth-child(1) { animation-delay: 0.5s; }
        .command-section:nth-child(2) { animation-delay: 1s; }
        .command-section:nth-child(3) { animation-delay: 1.5s; }
        .command-section:nth-child(4) { animation-delay: 2s; }
        .command-section:nth-child(5) { animation-delay: 2.5s; }
        .command-section:nth-child(6) { animation-delay: 3s; }
        .command-section:nth-child(7) { animation-delay: 3.5s; }
        .command-section:nth-child(8) { animation-delay: 4s; }
        
        .loading {
            color: #ffab00;
        }
        
        .progress-bar {
            width: 0;
            height: 4px;
            background: #00ff00;
            animation: progress 2s ease-in-out forwards;
            margin: 5px 0;
        }
        
        @keyframes progress {
            to { width: 100%; }
        }
        
        .highlight {
            color: #ff4081;
            font-weight: bold;
        }
        
        .interactive-prompt {
            margin-top: 30px;
            padding: 15px;
            border: 1px solid #333;
            border-radius: 5px;
            background: #1a1a1a;
        }
        
        input[type="text"] {
            background: transparent;
            border: none;
            color: #00ff00;
            font-family: 'JetBrains Mono', monospace;
            font-size: 14px;
            outline: none;
            width: 100%;
        }
        
        .matrix-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            opacity: 0.1;
            z-index: -1;
        }
    </style>
</head>
<body>
    <canvas class="matrix-bg" id="matrix"></canvas>
    
    <div class="terminal">
        <div class="terminal-header">
            <div class="window-controls">
                <div class="control close"></div>
                <div class="control minimize"></div>
                <div class="control maximize"></div>
            </div>
            <div class="terminal-title">Muhammad Muneeb - Genomics Researcher Terminal</div>
        </div>
        
        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">whoami</span></div>
            <div class="output">
                <div class="ascii-art">
 ███▄ ▄███▓ █    ██  ███▄    █ ▓█████ ▓█████  ▄▄▄▄   
▓██▒▀█▀ ██▒ ██  ▓██▒ ██ ▀█   █ ▓█   ▀ ▓█   ▀ ▓█████▄ 
▓██    ▓██░▓██  ▒██░▓██  ▀█ ██▒▒███   ▒███   ▒██▒ ▄██
▒██    ▒██ ▓▓█  ░██░▓██▒  ▐▌██▒▒▓█  ▄ ▒▓█  ▄ ▒██░█▀  
▒██▒   ░██▒▒▒█████▓ ▒██░   ▓██░░▒████▒░▒████▒░▓█  ▀█▓
░ ▒░   ░  ░░▒▓▒ ▒ ▒ ░ ▒░   ▒ ▒ ░░ ▒░ ░░░ ▒░ ░░▒▓███▀▒
░  ░      ░░░▒░ ░ ░ ░ ░░   ░ ▒░ ░ ░  ░ ░ ░  ░▒░▒   ░ 
░      ░    ░░░ ░ ░    ░   ░ ░    ░      ░    ░    ░ 
       ░      ░              ░    ░  ░   ░  ░      ░   
                </div>
                <div class="highlight">Muhammad Muneeb</div>
                <div>Genomics Researcher | Bioinformatics Developer | ML Engineer</div>
                <div class="stats">Status: <span class="success">Online</span></div>
                <div class="stats">Location: Pakistan</div>
                <div class="stats">Specialization: Polygenic Risk Scores & Genomic Data Analysis</div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">ls -la repositories/</span></div>
            <div class="output">
                <div class="loading">Loading repositories...</div>
                <div class="progress-bar"></div>
                <div style="margin-top: 10px;">
                    <div><span class="directory">drwxr-xr-x</span> 2 muneeb genomics 4096 May 30 10:30 <span class="directory">.</span></div>
                    <div><span class="directory">drwxr-xr-x</span> 3 muneeb genomics 4096 May 30 10:25 <span class="directory">..</span></div>
                    <div><span class="executable">-rwxr-xr-x</span> 1 muneeb genomics 2048 May 30 10:30 <span class="executable">PRSTools</span></div>
                    <div><span class="file">-rw-r--r--</span> 1 muneeb genomics 1024 May 30 10:25 <span class="file">genomic-analysis-pipelines</span></div>
                    <div><span class="file">-rw-r--r--</span> 1 muneeb genomics  512 May 30 10:20 <span class="file">ml-genetics-models</span></div>
                    <div><span class="file">-rw-r--r--</span> 1 muneeb genomics  256 May 30 10:15 <span class="file">bioinformatics-tools</span></div>
                </div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">cat profile.md</span></div>
            <div class="output">
                <div>🔭 <span class="highlight">Currently working on:</span></div>
                <div>  → Developing <span class="success">PRSTools</span> for polygenic risk score calculations</div>
                <div>  → Improving data analysis pipelines using <span class="tech-badge">Python</span> <span class="tech-badge">R</span> <span class="tech-badge">ML</span></div>
                <br>
                <div>🌱 <span class="highlight">Currently learning:</span></div>
                <div>  → Advanced <span class="success">Genomics</span> and <span class="success">Bioinformatics</span> techniques</div>
                <div>  → Exploring <span class="success">Deep Learning</span> in genetic data interpretation</div>
                <br>
                <div>💬 <span class="highlight">Ask me about:</span></div>
                <div>  → <span class="tech-badge">Polygenic Risk Scores (PRS)</span></div>
                <div>  → <span class="tech-badge">Genomics & Genetic Data Analysis</span></div>
                <div>  → <span class="tech-badge">Python & R Programming</span></div>
                <div>  → <span class="tech-badge">ML in Healthcare & Genetics</span></div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">grep -r "technologies" tech_stack.log</span></div>
            <div class="output">
                <div class="stats">🛠️ Technologies & Tools:</div>
                <div style="margin: 10px 0;">
                    <span class="tech-badge">Python</span>
                    <span class="tech-badge">R</span>
                    <span class="tech-badge">AWS</span>
                    <span class="tech-badge">Docker</span>
                    <span class="tech-badge">Git</span>
                    <span class="tech-badge">GitHub</span>
                    <span class="tech-badge">Jupyter</span>
                    <span class="tech-badge">TensorFlow</span>
                </div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">systemctl status projects --recent</span></div>
            <div class="output">
                <div class="stats">🚀 Recent Projects Status:</div>
                <div style="margin: 10px 0;">
                    <div><span class="success">●</span> <span class="highlight">PRSTools</span> - <span class="success">Active</span></div>
                    <div>  └── Comprehensive tool for polygenic risk score calculation</div>
                    <div>  └── Genomic data analysis pipeline</div>
                    <div>  └── Repository: github.com/MuhammadMuneeb007/PRSTools</div>
                </div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">git log --oneline --graph</span></div>
            <div class="output">
                <div class="stats">📊 GitHub Activity:</div>
                <div style="margin: 10px 0; font-family: monospace;">
                    <div>* <span class="success">a7f3d2e</span> Added advanced PRS calculation methods</div>
                    <div>* <span class="success">b2e8f1a</span> Implemented genomic data visualization</div>
                    <div>* <span class="success">c9d4a5b</span> Enhanced ML pipeline for genetic analysis</div>
                    <div>* <span class="success">e1f7c8d</span> Added Docker containerization</div>
                    <div>* <span class="success">f4a9b2c</span> Optimized R integration modules</div>
                </div>
                <div class="warning">⚡ Fun fact: return NaN</div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">curl -s https://api.github.com/users/MuhammadMuneeb007/stats</span></div>
            <div class="output">
                <div class="stats">🏆 GitHub Statistics:</div>
                <div style="margin: 10px 0;">
                    <div>📈 Profile Views: <span class="success">Growing</span></div>
                    <div>🔥 Current Streak: <span class="highlight">Active Developer</span></div>
                    <div>🏅 Achievements: <span class="success">Multiple Repositories</span></div>
                    <div>⭐ Featured Project: <span class="highlight">PRSTools</span></div>
                </div>
            </div>
        </div>

        <div class="command-section">
            <div><span class="prompt">muneeb@genomics:~$</span> <span class="command">contact --info</span></div>
            <div class="output">
                <div class="stats">📫 Contact Information:</div>
                <div style="margin: 10px 0;">
                    <div>📧 Email: <span class="success">muneebsiddique007@gmail.com</span></div>
                    <div>🔗 GitHub: <span class="directory">github.com/MuhammadMuneeb007</span></div>
                    <div>🌐 Availability: <span class="success">Open for collaboration</span></div>
                </div>
            </div>
        </div>

        <div class="interactive-prompt">
            <div><span class="prompt">muneeb@genomics:~$</span> <input type="text" id="userInput" placeholder="Type 'help' for available commands..." /></div>
            <div id="commandOutput"></div>
        </div>
    </div>

    <script>
        // Matrix rain effect
        const canvas = document.getElementById('matrix');
        const ctx = canvas.getContext('2d');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*()'.split('');
        const fontSize = 10;
        const columns = canvas.width / fontSize;
        const drops = [];

        for (let i = 0; i < columns; i++) {
            drops[i] = 1;
        }

        function drawMatrix() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            ctx.fillStyle = '#00ff00';
            ctx.font = fontSize + 'px JetBrains Mono';
            
            for (let i = 0; i < drops.length; i++) {
                const text = letters[Math.floor(Math.random() * letters.length)];
                ctx.fillText(text, i * fontSize, drops[i] * fontSize);
                
                if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                    drops[i] = 0;
                }
                drops[i]++;
            }
        }

        setInterval(drawMatrix, 50);

        // Interactive terminal
        const input = document.getElementById('userInput');
        const output = document.getElementById('commandOutput');

        const commands = {
            'help': `Available commands:
  whoami     - Display user information
  ls         - List repositories
  skills     - Show technical skills
  projects   - Display recent projects
  contact    - Show contact information
  clear      - Clear terminal
  neofetch   - Display system information`,
            
            'skills': `Technical Skills:
  Languages:     Python, R, JavaScript
  Frameworks:    TensorFlow, scikit-learn
  Tools:         Git, Docker, AWS, Jupyter
  Databases:     PostgreSQL, MongoDB
  Specialties:   Genomics, Bioinformatics, ML`,
            
            'projects': `Recent Projects:
  [1] PRSTools - Polygenic Risk Score Calculator
  [2] Genomic Analysis Pipeline
  [3] ML Genetics Models
  [4] Bioinformatics Toolkit`,
            
            'contact': `Contact Information:
  Email: muneebsiddique007@gmail.com
  GitHub: github.com/MuhammadMuneeb007
  Status: Available for collaboration`,
            
            'clear': 'CLEAR',
            
            'neofetch': `
                    .-/+oossssoo+/-.               muneeb@genomics
                .:+ssssssssssssssss+:.           ----------------
              -+ssssssssssssssssssss+-         OS: Genomics Research OS
            .+sssssssssssssssssssssss+.       Host: Bioinformatics Lab
           /sssssssssssssssssssssssssss/      Kernel: Python 3.9.7
          :ssssssssssssssssssssssssssss:     Uptime: 365 days, 12 hours
         .ssssssssssssssssssssssssssss.      Packages: pip, conda, R
         +sssssssssssssssssssssssssss+       Shell: bash 5.1.8
        :sssssssssssssssssssssssssss:        Resolution: 1920x1080
       .sssssssssssssssssssssssssss.         DE: VS Code
       +ssssssssssssssssssssssssss+          WM: tmux
      /ssssssssssssssssssssssssss/           Theme: GitHub Dark
     .ossssssssssssssssssssssssso.           Icons: Material Design
     +sssssssssssssssssssssssso+             Terminal: iTerm2
    :ssssssssssssssssssssssso:               CPU: Intel i7 (8) @ 3.2GHz
   .+ssssssssssssssssssss+.                 Memory: 16GB DDR4`
        };

        input.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                const command = input.value.trim().toLowerCase();
                const response = commands[command] || `Command not found: ${command}. Type 'help' for available commands.`;
                
                if (response === 'CLEAR') {
                    output.innerHTML = '';
                } else {
                    output.innerHTML += `<div style="margin: 10px 0;"><span class="prompt">muneeb@genomics:~$</span> ${input.value}</div>`;
                    output.innerHTML += `<div class="output" style="margin-bottom: 15px;">${response}</div>`;
                }
                
                input.value = '';
                output.scrollTop = output.scrollHeight;
            }
        });

        // Auto-focus input
        input.focus();
        
        // Typewriter effect for initial load
        window.addEventListener('load', function() {
            const sections = document.querySelectorAll('.command-section');
            sections.forEach((section, index) => {
                setTimeout(() => {
                    section.style.opacity = '1';
                }, index * 500);
            });
        });

        // Handle window resize for matrix
        window.addEventListener('resize', function() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        });
    </script>
</body>
</html>
