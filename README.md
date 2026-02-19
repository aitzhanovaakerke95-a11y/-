АЙТЖАНОВА Ақерке, [20.02.2026 2:56]
<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Арқан тартыс: География</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            background: #0f172a;
            color: white;
            overflow: hidden;
            margin: 0;
            height: 100vh;
        }

        .neon-text {
            text-shadow: 0 0 5px #fff, 0 0 10px #fff, 0 0 20px #00e6e6, 0 0 30px #00e6e6, 0 0 40px #00e6e6;
            color: #fff;
        }

        .rope-container {
            position: relative;
            height: 200px;
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 20px 0;
            background: rgba(255, 255, 255, 0.05);
            border-top: 4px solid #334155;
            border-bottom: 4px solid #334155;
        }

        .rope {
            position: absolute;
            width: 100%;
            height: 10px;
            background: repeating-linear-gradient(45deg, #78350f, #78350f 10px, #b45309 10px, #b45309 20px);
            z-index: 1;
        }

        #game-object {
            position: absolute;
            width: 150px;
            height: 150px;
            z-index: 10;
            transition: left 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            display: flex;
            justify-content: center;
            align-items: center;
        }

        #game-object img {
            width: 100%;
            height: 100%;
            filter: drop-shadow(0 0 15px rgba(0, 230, 230, 0.8));
        }

        .question-card {
            background: rgba(30, 41, 59, 0.9);
            border: 2px solid #38bdf8;
            border-radius: 15px;
            padding: 20px;
            min-height: 250px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            transition: transform 0.3s;
        }

        .option-btn {
            background: #334155;
            margin: 5px 0;
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            text-align: left;
        }

        .option-btn:hover {
            background: #475569;
        }

        #confetti-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 100;
        }

        .winner-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 200;
            text-align: center;
        }

        .team-label {
            font-size: 1.5rem;
            font-weight: bold;
            margin-bottom: 10px;
            padding: 5px 15px;
            border-radius: 20px;
        }
    </style>
</head>
<body>

    <div class="flex flex-col h-screen p-4">
        <!-- Header -->
        <div class="text-center mb-4">
            <h1 class="text-xl font-bold neon-text uppercase tracking-widest">Автор: Акерке Айтжанова</h1>
            <p class="text-blue-400 mt-1">Географиялық Арқан Тартыс</p>
        </div>

        <!-- Rope Area (Object is above Question Boards) -->
        <div class="rope-container">
            <div class="rope"></div>
            <div id="game-object" style="left: 50%; transform: translateX(-50%);">

АЙТЖАНОВА Ақерке, [20.02.2026 2:56]
<span style="font-size: 80px;">🌍</span>
                <!-- Сондай-ақ мына жерге сурет сілтемесін қоюға болады: <img src="map.png" alt="Map"> -->
            </div>
            <!-- Center mark -->
            <div class="absolute h-full w-1 bg-white opacity-20" style="left: 50%;"></div>
        </div>

        <!-- Gameplay Area -->
        <div class="grid grid-cols-2 gap-8 flex-grow items-start mt-4">
            <!-- Team 1 (Left) -->
            <div id="team1-area" class="flex flex-col items-center">
                <div class="team-label bg-red-600">1-ТОП (СОЛ ЖАҚ)</div>
                <div id="q1" class="question-card w-full">
                    <p id="text1" class="text-lg font-semibold mb-4 text-center"></p>
                    <div id="options1" class="flex flex-col"></div>
                </div>
            </div>

            <!-- Team 2 (Right) -->
            <div id="team2-area" class="flex flex-col items-center">
                <div class="team-label bg-blue-600">2-ТОП (ОҢ ЖАҚ)</div>
                <div id="q2" class="question-card w-full">
                    <p id="text2" class="text-lg font-semibold mb-4 text-center"></p>
                    <div id="options2" class="flex flex-col"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- UI Overlays -->
    <canvas id="confetti-canvas"></canvas>
    <div id="winner-screen" class="winner-overlay">
        <h2 class="text-6xl font-bold text-yellow-400 mb-4">Жарайсыздар!</h2>
        <h3 id="winner-text" class="text-4xl text-white mb-8">Сіз жеңдіңіз!</h3>
        <button onclick="location.reload()" class="px-8 py-3 bg-green-500 hover:bg-green-600 rounded-full font-bold text-xl transition">Қайта бастау</button>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        // Сұрақтар базасы (Әр топ үшін бөлек 10 сұрақ)
        const team1Questions = [
            { q: "Ең үлкен мұхит?", a: ["Тынық", "Атлант", "Үнді", "Солтүстік Мұзды"], c: 0 },
            { q: "Ең үлкен материк?", a: ["Еуразия", "Африка", "Антарктида", "Аустралия"], c: 0 },
            { q: "Қазақстанның ең биік нүктесі?", a: ["Хантәңірі", "Белуха", "Мұзтау", "Талғар"], c: 0 },
            { q: "Дүние жүзіндегі ең ұзын өзен?", a: ["Ніл", "Амазонка", "Ертіс", "Миссисипи"], c: 0 },
            { q: "Ең кіші материк?", a: ["Аустралия", "Еуропа", "Оңтүстік Америка", "Антарктида"], c: 0 },
            { q: "Африканың ең биік нүктесі?", a: ["Килиманджаро", "Эверест", "Монблан", "Анды"], c: 0 },
            { q: "Ең терең көл?", a: ["Байкал", "Каспий", "Балқаш", "Виктория"], c: 0 },
            { q: "Жер бетінің неше пайызын су басып жатыр?", a: ["71%", "50%", "30%", "90%"], c: 0 },
            { q: "Оңтүстік полюсті кім ашты?", a: ["Р. Амундсен", "Р. Скотт", "Х. Колумб", "Дж. Кук"], c: 0 },
            { q: "Ең суық материк?", a: ["Антарктида", "Еуразия", "Солтүстік Америка", "Арктика"], c: 0 }
        ];

        const team2Questions = [
            { q: "Дүние жүзіндегі ең биік шың?", a: ["Эверест", "К2", "Хантәңірі", "Эльбрус"], c: 0 },
            { q: "Ең үлкен арал?", a: ["Гренландия", "Мадагаскар", "Жапония", "Сахалин"], c: 0 },
            { q: "Қазақстанның ауданы бойынша әлемдегі орны?", a: ["9", "7", "5", "11"], c: 0 },
            { q: "Ең үлкен шөл?", a: ["Сахара", "Гоби", "Қарақұм", "Атакама"], c: 0 },
            { q: "Тынық мұхитының ең терең жері?", a: ["Мариана шұңғымасы", "Зонд", "Пэрто-Рико", "Ява"], c: 0 },
            { q: "Ең ыстық материк?", a: ["Африка", "Аустралия", "Оңтүстік Америка", "Азия"], c: 0 },
            { q: "Ең тұзды теңіз?", a: ["Қызыл теңіз", "Өлі теңіз", "Қара теңіз", "Каспий"], c: 1 },
            { q: "Оңтүстік Америкадағы ең биік тау жүйесі?", a: ["Анды", "Кордильера", "Альпі", "Кавказ"], c: 0 },

АЙТЖАНОВА Ақерке, [20.02.2026 2:56]
{ q: "Амазонка өзені қай материкте?", a: ["Оңтүстік Америка", "Африка", "Солтүстік Америка", "Азия"], c: 0 },
            { q: "Қазақстанның астанасы қай өзеннің бойында?", a: ["Есіл", "Жайық", "Сырдария", "Ертіс"], c: 0 }
        ];

        let t1Index = 0;
        let t2Index = 0;
        let position = 50; // пайызбен
        const step = 10; // бір дұрыс жауап үшін жылжу пайызы

        // Дыбыстық эффектілер функциялары
        function playSound(type) {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            
            if (type === 'correct') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(440, ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.1);
                gain.gain.setValueAtTime(0.1, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.2);
            } else if (type === 'wrong') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(200, ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(50, ctx.currentTime + 0.3);
                gain.gain.setValueAtTime(0.1, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
            } else if (type === 'win') {
                // Жеңіс кезінде шапалақ дыбысына ұқсас шу шығару
                const bufferSize = ctx.sampleRate * 2;
                const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = Math.random() * 2 - 1;
                }
                const noise = ctx.createBufferSource();
                noise.buffer = buffer;
                const bandpass = ctx.createBiquadFilter();
                bandpass.type = 'bandpass';
                bandpass.frequency.value = 1000;
                noise.connect(bandpass).connect(ctx.destination);
                noise.start();
                return;
            }
            
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start();
            osc.stop(ctx.currentTime + 0.3);
        }

        function updateQuestion(teamNum) {
            const isTeam1 = teamNum === 1;
            const index = isTeam1 ? t1Index : t2Index;
            const list = isTeam1 ? team1Questions : team2Questions;
            
            if (index >= list.length) {
                document.getElementById(q${teamNum}).innerHTML = <p class='text-center text-gray-400'>Сұрақтар аяқталды</p>;
                return;
            }

            const data = list[index];
            const textElem = document.getElementById(text${teamNum});
            const optionsElem = document.getElementById(options${teamNum});
            
            textElem.innerText = data.q;
            optionsElem.innerHTML = "";
            
            data.a.forEach((opt, i) => {
                const btn = document.createElement("div");
                btn.className = "option-btn";
                btn.innerText = opt;
                btn.onclick = () => checkAnswer(teamNum, i);
                optionsElem.appendChild(btn);
            });
        }

        function checkAnswer(teamNum, selectedIdx) {
            const isTeam1 = teamNum === 1;
            const list = isTeam1 ? team1Questions : team2Questions;
            const currentIdx = isTeam1 ? t1Index : t2Index;
            const correctIdx = list[currentIdx].c;

            if (selectedIdx === correctIdx) {
                // Дұрыс жауап
                playSound('correct');

АЙТЖАНОВА Ақерке, [20.02.2026 2:56]
if (isTeam1) {
                    position -= step; // Солға
                    t1Index++;
                } else {
                    position += step; // Оңға
                    t2Index++;
                }
                updateObjectPosition();
                updateQuestion(teamNum);
                checkWinner();
            } else {
                // Қате жауап - сурет қозғалмайды, тек келесі сұраққа өтеді
                playSound('wrong');
                if (isTeam1) t1Index++; else t2Index++;
                updateQuestion(teamNum);
            }
        }

        function updateObjectPosition() {
            const obj = document.getElementById("game-object");
            // Шектеулер қою
            if (position < 5) position = 5;
            if (position > 95) position = 95;
            obj.style.left = ${position}%;
        }

        function checkWinner() {
            let winner = null;
            if (position <= 15) winner = "1-ТОП (СОЛ ЖАҚ)";
            if (position >= 85) winner = "2-ТОП (ОҢ ЖАҚ)";

            // Немесе барлық сұрақтар біткендегі позицияға қарау
            if (t1Index >= 10 && t2Index >= 10 && !winner) {
                winner = position < 50 ? "1-ТОП" : "2-ТОП";
            }

            if (winner) {
                showWinner(winner);
            }
        }

        function showWinner(name) {
            document.getElementById("winner-text").innerText = ${name} ЖЕҢІСКЕ ЖЕТТІ!;
            document.getElementById("winner-screen").style.display = "flex";
            playSound('win');
            
            // Фейерверк
            const duration = 5 * 1000;
            const animationEnd = Date.now() + duration;
            const defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 300 };

            function randomInRange(min, max) {
                return Math.random() * (max - min) + min;
            }

            const interval = setInterval(function() {
                const timeLeft = animationEnd - Date.now();
                if (timeLeft <= 0) return clearInterval(interval);

                const particleCount = 50 * (timeLeft / duration);
                confetti({ ...defaults, particleCount, origin: { x: randomInRange(0.1, 0.3), y: Math.random() - 0.2 } });
                confetti({ ...defaults, particleCount, origin: { x: randomInRange(0.7, 0.9), y: Math.random() - 0.2 } });
            }, 250);
        }

        // Ойынды бастау
        window.onload = () => {
            updateQuestion(1);
            updateQuestion(2);
        };
    </script>
</body>
</html># -
