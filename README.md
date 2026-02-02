<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>flipphoneguy - Backend Developer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow-x: hidden;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 'Courier New', monospace;
            background: linear-gradient(135deg, #0f1419 0%, #1a1f2e 50%, #0d0f1a 100%);
            color: #e8e8e8;
            min-height: 100vh;
            line-height: 1.6;
            position: relative;
            overflow-x: hidden;
        }

        /* Subtle animated background */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 50%, rgba(0, 255, 200, 0.05) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(255, 107, 107, 0.05) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
            animation: bgShift 20s ease-in-out infinite;
        }

        @keyframes bgShift {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.8; }
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 1;
        }

        /* ============ HEADER ============ */
        .header {
            display: flex;
            align-items: center;
            gap: 30px;
            margin-bottom: 50px;
            padding-bottom: 30px;
            border-bottom: 2px solid rgba(0, 255, 200, 0.3);
            flex-wrap: wrap;
        }

        .profile-pic {
            width: 140px;
            height: 140px;
            border-radius: 12px;
            border: 3px solid #00ffc8;
            overflow: hidden;
            flex-shrink: 0;
            box-shadow: 0 0 30px rgba(0, 255, 200, 0.3), inset 0 0 30px rgba(0, 255, 200, 0.1);
            transition: all 0.4s ease;
            position: relative;
        }

        .profile-pic:hover {
            transform: scale(1.08);
            box-shadow: 0 0 40px rgba(0, 255, 200, 0.5), inset 0 0 30px rgba(0, 255, 200, 0.2);
            border-color: #ff6b6b;
        }

        .profile-pic img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .header-content h1 {
            font-size: 2.8rem;
            color: #00ffc8;
            margin-bottom: 8px;
            font-weight: 700;
            text-shadow: 0 0 20px rgba(0, 255, 200, 0.3);
        }

        .header-content p {
            color: #ff6b6b;
            font-size: 1.15rem;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .header-tagline {
            color: #b0b0b0;
            font-size: 0.95rem;
            max-width: 400px;
        }

        @media (max-width: 600px) {
            .header {
                flex-direction: column;
                align-items: flex-start;
                text-align: left;
            }

            .header-content h1 {
                font-size: 2.2rem;
            }

            .profile-pic {
                width: 110px;
                height: 110px;
            }
        }

        /* ============ BIO ============ */
        .bio-section {
            background: rgba(0, 255, 200, 0.08);
            border: 2px solid rgba(0, 255, 200, 0.25);
            border-radius: 12px;
            padding: 28px;
            margin-bottom: 45px;
            line-height: 1.8;
            color: #d8d8d8;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .bio-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background: linear-gradient(180deg, #00ffc8, #ff6b6b);
            opacity: 0.6;
        }

        .bio-section:hover {
            border-color: rgba(0, 255, 200, 0.5);
            background: rgba(0, 255, 200, 0.12);
            transform: translateX(3px);
        }

        .bio-section p {
            margin-bottom: 14px;
        }

        .bio-section p:last-child {
            margin-bottom: 0;
        }

        .highlight {
            color: #00ffc8;
            font-weight: 600;
        }

        /* ============ GITHUB STATS ============ */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 18px;
            margin-bottom: 45px;
        }

        .stat-card {
            background: rgba(0, 255, 200, 0.06);
            border: 2px solid rgba(0, 255, 200, 0.2);
            border-radius: 10px;
            padding: 24px;
            text-align: center;
            transition: all 0.3s ease;
            cursor: default;
            position: relative;
            overflow: hidden;
        }

        .stat-card::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 255, 200, 0.15), transparent);
            transition: left 0.6s ease;
        }

        .stat-card:hover {
            background: rgba(0, 255, 200, 0.12);
            border-color: rgba(0, 255, 200, 0.4);
            transform: translateY(-4px);
            box-shadow: 0 8px 24px rgba(0, 255, 200, 0.15);
        }

        .stat-card:hover::after {
            left: 100%;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: #00ffc8;
            margin-bottom: 8px;
            text-shadow: 0 0 10px rgba(0, 255, 200, 0.3);
        }

        .stat-label {
            font-size: 0.9rem;
            color: #888888;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
        }

        /* ============ COLLAPSIBLE SECTIONS ============ */
        .section {
            margin-bottom: 28px;
            border: 2px solid rgba(0, 255, 200, 0.2);
            border-radius: 10px;
            overflow: hidden;
            transition: all 0.3s ease;
            background: rgba(0, 255, 200, 0.03);
        }

        .section:hover {
            border-color: rgba(0, 255, 200, 0.35);
            background: rgba(0, 255, 200, 0.06);
        }

        .section-header {
            background: linear-gradient(135deg, rgba(0, 255, 200, 0.08), rgba(255, 107, 107, 0.05));
            padding: 20px 24px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
            user-select: none;
            border-bottom: 2px solid rgba(0, 255, 200, 0.15);
        }

        .section-header:hover {
            background: linear-gradient(135deg, rgba(0, 255, 200, 0.12), rgba(255, 107, 107, 0.08));
            border-bottom-color: rgba(0, 255, 200, 0.3);
        }

        .section.active .section-header {
            border-bottom-color: rgba(0, 255, 200, 0.4);
        }

        .section-header h2 {
            font-size: 1.35rem;
            color: #ffffff;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .section-icon {
            font-size: 1.6rem;
        }

        .toggle-icon {
            color: #00ffc8;
            font-size: 1.4rem;
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            font-weight: bold;
        }

        .section.active .toggle-icon {
            transform: rotate(180deg);
        }

        .section-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s ease;
        }

        .section.active .section-content {
            max-height: 3000px;
        }

        .section-body {
            padding: 28px 24px;
            color: #e0e0e0;
        }

        /* ============ SKILLS ============ */
        .skill-category {
            margin-bottom: 28px;
        }

        .skill-category:last-child {
            margin-bottom: 0;
        }

        .skill-category h3 {
            color: #00ffc8;
            font-size: 1rem;
            margin-bottom: 14px;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 700;
        }

        .skills-list {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .skill-tag {
            background: rgba(0, 255, 200, 0.1);
            border: 2px solid rgba(0, 255, 200, 0.3);
            color: #00ffc8;
            padding: 10px 16px;
            border-radius: 8px;
            font-size: 0.9rem;
            transition: all 0.3s ease;
            font-weight: 600;
            cursor: default;
            position: relative;
            overflow: hidden;
        }

        .skill-tag::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: rgba(255, 107, 107, 0.3);
            transition: left 0.4s ease;
            z-index: -1;
        }

        .skill-tag:hover {
            background: rgba(0, 255, 200, 0.2);
            border-color: rgba(0, 255, 200, 0.6);
            color: #ffffff;
            transform: translateY(-3px);
            box-shadow: 0 4px 12px rgba(0, 255, 200, 0.2);
        }

        /* ============ PROJECTS ============ */
        .project-card {
            background: rgba(0, 255, 200, 0.04);
            border: 2px solid rgba(0, 255, 200, 0.15);
            border-radius: 10px;
            padding: 22px;
            margin-bottom: 18px;
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .project-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 0;
            background: linear-gradient(180deg, #00ffc8, #ff6b6b);
            transition: height 0.3s ease;
        }

        .project-card:hover {
            background: rgba(0, 255, 200, 0.1);
            border-color: rgba(0, 255, 200, 0.35);
            transform: translateX(6px);
            box-shadow: 0 6px 20px rgba(0, 255, 200, 0.15);
        }

        .project-card:hover::before {
            height: 100%;
        }

        .project-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 12px;
            flex-wrap: wrap;
        }

        .project-title {
            font-size: 1.15rem;
            font-weight: 700;
            color: #00ffc8;
            margin-bottom: 6px;
            transition: color 0.3s ease;
        }

        .project-card:hover .project-title {
            color: #ff6b6b;
        }

        .project-link {
            color: inherit;
            text-decoration: none;
        }

        .project-meta {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            font-size: 0.85rem;
            margin-bottom: 12px;
        }

        .project-language {
            background: rgba(0, 255, 200, 0.15);
            color: #00ffc8;
            padding: 5px 11px;
            border-radius: 6px;
            font-weight: 600;
            border: 1px solid rgba(0, 255, 200, 0.3);
        }

        .project-stars {
            color: #888888;
            font-weight: 600;
        }

        .project-description {
            color: #c0c0c0;
            font-size: 0.95rem;
            line-height: 1.6;
        }

        .view-all-link {
            text-align: center;
            margin-top: 22px;
            font-size: 0.95rem;
        }

        .view-all-link a {
            color: #00ffc8;
            text-decoration: none;
            font-weight: 700;
            transition: all 0.3s ease;
            display: inline-block;
        }

        .view-all-link a:hover {
            color: #ff6b6b;
            transform: translateX(4px);
        }

        /* ============ CONTACT SECTION ============ */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
        }

        .contact-item {
            background: rgba(0, 255, 200, 0.06);
            border: 2px solid rgba(0, 255, 200, 0.2);
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            transition: all 0.3s ease;
            text-decoration: none;
            color: inherit;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .contact-item::after {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 0;
            height: 100%;
            background: linear-gradient(90deg, rgba(0, 255, 200, 0.2), rgba(255, 107, 107, 0.2));
            transition: width 0.3s ease;
            z-index: -1;
        }

        .contact-item:hover {
            background: rgba(0, 255, 200, 0.12);
            border-color: rgba(0, 255, 200, 0.4);
            transform: translateY(-4px);
            box-shadow: 0 8px 24px rgba(0, 255, 200, 0.15);
        }

        .contact-item:hover::after {
            width: 100%;
        }

        .contact-icon {
            font-size: 2.2rem;
            margin-bottom: 12px;
            transition: transform 0.3s ease;
        }

        .contact-item:hover .contact-icon {
            transform: scale(1.15);
        }

        .contact-label {
            font-size: 0.85rem;
            color: #888888;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            margin-bottom: 8px;
            font-weight: 700;
        }

        .contact-value {
            font-size: 0.95rem;
            color: #00ffc8;
            font-weight: 600;
            word-break: break-all;
        }

        .contact-item:hover .contact-value {
            color: #ff6b6b;
        }

        /* ============ FOOTER ============ */
        .footer {
            text-align: center;
            padding-top: 35px;
            border-top: 2px solid rgba(0, 255, 200, 0.2);
            color: #666666;
            font-size: 0.9rem;
            margin-top: 60px;
            transition: all 0.3s ease;
        }

        .footer:hover {
            color: #888888;
            border-top-color: rgba(0, 255, 200, 0.35);
        }

        /* ============ RESPONSIVE ============ */
        @media (max-width: 768px) {
            .container {
                padding: 25px 15px;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .header-content h1 {
                font-size: 2rem;
            }

            .bio-section {
                padding: 20px;
            }
        }

        @media (max-width: 480px) {
            .stats-grid {
                grid-template-columns: 1fr;
            }

            .header {
                gap: 20px;
            }

            .profile-pic {
                width: 100px;
                height: 100px;
            }

            .header-content h1 {
                font-size: 1.8rem;
            }

            .section-header h2 {
                font-size: 1.1rem;
            }
        }

        /* Smooth interactions */
        html {
            scroll-behavior: smooth;
        }

        a {
            color: inherit;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- HEADER WITH PROFILE PIC -->
        <div class="header">
            <div class="profile-pic">
                <!-- testimgsrc=data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Crect fill='%230f1419' width='140' height='140'/%3E%3Ctext x='50%25' y='50%25' font-size='60' fill='%2300ffc8' text-anchor='middle' dominant-baseline='middle' font-weight='bold' font-family='monospace'%3E{3C/text%3E%3C/svg%3E" alt="flipphoneguy-->
                <img src="https://github.com/flipphoneguy.png">
            </div>
            <div class="header-content">
                <h1>flipphoneguy</h1>
                <p>Backend Developer | Python | Linux</p>
                <p class="header-tagline">Jewish Yeshiva Bachur who somehow learned to hack Android in a year. Making things work, breaking things for science.</p>
            </div>
        </div>

        <!-- BIO -->
        <div class="bio-section">
            <p>
                Backend developer obsessed with systems that actually work. <span class="highlight">Python</span> is my primary weapon, but I'm comfortable jumping between Linux, JavaScript, C, and whatever else the job needs. 
            </p>
            <p>
                I spend my time either building backend systems or exploiting Android devices to understand how they tick. Picked up most of this while still learning in yeshiva – juggling gemara with GitHub, if you will. It's been a weird year.
            </p>
            <p>
                FOSS is the only software worth running. Windows is a security theater with a telemetry problem. And I hunt for interesting problems – if it's worth solving, I'll take it on.
            </p>
        </div>

        <!-- GITHUB STATS -->
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-number">3</div>
                <div class="stat-label">Public Repos</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">7</div>
                <div class="stat-label">Total Stars</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">4+</div>
                <div class="stat-label">Languages</div>
            </div>
        </div>

        <!-- SKILLS SECTION -->
        <div class="section active">
            <div class="section-header" onclick="toggleSection(this)">
                <h2>
                    <span class="section-icon">⚙️</span>
                    Skills & Tech Stack
                </h2>
                <span class="toggle-icon">▼</span>
            </div>
            <div class="section-content">
                <div class="section-body">
                    <div class="skill-category">
                        <h3>Primary Languages</h3>
                        <div class="skills-list">
                            <div class="skill-tag">Python</div>
                            <div class="skill-tag">JavaScript</div>
                            <div class="skill-tag">Java</div>
                            <div class="skill-tag">C</div>
                            <div class="skill-tag">Bash/Shell</div>
                        </div>
                    </div>

                    <div class="skill-category">
                        <h3>Systems & Platforms</h3>
                        <div class="skills-list">
                            <div class="skill-tag">Linux</div>
                            <div class="skill-tag">Backend APIs</div>
                            <div class="skill-tag">DevOps</div>
                            <div class="skill-tag">Android</div>
                            <div class="skill-tag">Security</div>
                        </div>
                    </div>

                    <div class="skill-category">
                        <h3>What I Actually Do</h3>
                        <div class="skills-list">
                            <div class="skill-tag">Android Exploitation</div>
                            <div class="skill-tag">Backend Systems</div>
                            <div class="skill-tag">Scripting Everything</div>
                            <div class="skill-tag">Breaking Things</div>
                            <div class="skill-tag">Fixing What I Broke</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- PROJECTS SECTION -->
        <div class="section active">
            <div class="section-header" onclick="toggleSection(this)">
                <h2>
                    <span class="section-icon">📦</span>
                    Featured Projects
                </h2>
                <span class="toggle-icon">▼</span>
            </div>
            <div class="section-content">
                <div class="section-body">
                    <!-- Project 1 -->
                    <div class="project-card" onclick="openRepo('DeviceOwnerProject')">
                        <div class="project-header">
                            <div>
                                <div class="project-title">DeviceOwnerProject</div>
                                <div class="project-meta">
                                    <span class="project-language">Java</span>
                                    <span class="project-stars">⭐ 7 stars</span>
                                </div>
                            </div>
                        </div>
                        <div class="project-description">
                            App installer for Sonim phones that don't allow app installation by default. Android device owner abuse in the best way possible. Exploiting restrictions to prove they exist. Click to open →
                        </div>
                    </div>

                    <!-- Project 2 -->
                    <div class="project-card" onclick="openRepo('contacts')">
                        <div class="project-header">
                            <div>
                                <div class="project-title">Contacts</div>
                                <div class="project-meta">
                                    <span class="project-language">Python</span>
                                    <span class="project-stars">Recent</span>
                                </div>
                            </div>
                        </div>
                        <div class="project-description">
                            Manage and merge your contacts. Because manually cleaning up 500 contacts is for people with too much free time. Python doing real work. Click to see →
                        </div>
                    </div>

                    <!-- Project 3 -->
                    <div class="project-card" onclick="openRepo('email_sms')">
                        <div class="project-header">
                            <div>
                                <div class="project-title">Email via SMS</div>
                                <div class="project-meta">
                                    <span class="project-language">JavaScript</span>
                                    <span class="project-stars">GPL-3.0</span>
                                </div>
                            </div>
                        </div>
                        <div class="project-description">
                            Send and read emails reliably using SMS. Because sometimes the internet isn't there, but SMS somehow always is. Click to explore →
                        </div>
                    </div>

                    <div class="view-all-link">
                        <a href="https://github.com/flipphoneguy?tab=repositories" target="_blank">View all repositories →</a>
                    </div>
                </div>
            </div>
        </div>

        <!-- CONTACT SECTION -->
        <div class="section">
            <div class="section-header" onclick="toggleSection(this)">
                <h2>
                    <span class="section-icon">📬</span>
                    Contact & Links
                </h2>
                <span class="toggle-icon">▼</span>
            </div>
            <div class="section-content">
                <div class="section-body">
                    <div class="contact-grid">
                        <a href="mailto:frumware1@gmail.com" class="contact-item">
                            <div class="contact-icon">📧</div>
                            <div class="contact-label">Email</div>
                            <div class="contact-value">frumware1@gmail.com</div>
                        </a>

                        <a href="https://flipphoneguy.pythonanywhere.com" target="_blank" class="contact-item">
                            <div class="contact-icon">🌐</div>
                            <div class="contact-label">Portfolio</div>
                            <div class="contact-value">View Projects</div>
                        </a>

                        <a href="https://forums.jtechforums.org" target="_blank" class="contact-item">
                            <div class="contact-icon">💬</div>
                            <div class="contact-label">Community</div>
                            <div class="contact-value">JTechForums</div>
                        </a>

                        <a href="https://github.com/flipphoneguy" target="_blank" class="contact-item">
                            <div class="contact-icon">🐙</div>
                            <div class="contact-label">GitHub</div>
                            <div class="contact-value">@flipphoneguy</div>
                        </a>
                    </div>
                </div>
            </div>
        </div>

        <!-- FOOTER -->
        <div class="footer">
            <p>Built by someone who should probably be studying instead. Made for people who want to know what I actually do.</p>
        </div>
    </div>

    <script>
        function toggleSection(header) {
            const section = header.closest('.section');
            section.classList.toggle('active');
        }

        function openRepo(repoName) {
            window.open(`https://github.com/flipphoneguy/${repoName}`, '_blank');
        }

        // Keyboard shortcuts for fun
        document.addEventListener('keydown', function(e) {
            if (e.key === '?' && !e.ctrlKey && !e.metaKey) {
                e.preventDefault();
                alert("Shortcuts:\n- Click any project to open it on GitHub\n- Click any contact to reach out\n- Try collapsing/expanding sections\n\nThat's about it. I'm not fancy.");
            }
        });

        window.addEventListener('load', () => {
            // Projects and Skills already open by default
            // Contact section closed - users expand if they want to reach out
        });
    </script>
</body>
</html>
