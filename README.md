<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OZZIEnglish App</title>
    <style>
        :root {
            --primary: #0A2540;
            --accent-red: #E31B23;
            --accent-gold: #FFC72C;
            --bg-light: #F8FAFC;
        }

        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            text-align: center; 
            background: var(--bg-light); 
            margin: 0; 
            padding: 15px; 
            color: var(--primary);
        }

        .container { 
            max-width: 650px; 
            margin: auto; 
            background: white; 
            padding: 25px; 
            border-radius: 16px; 
            box-shadow: 0 10px 25px rgba(10,37,64,0.08); 
        }

        /* LOGÓTIPO VETORIAL OZZIENGLISH */
        .logo-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 20px;
        }

        .logo-text {
            font-size: 36px;
            font-weight: 800;
            color: #111625;
            letter-spacing: -1.5px;
            margin-top: 5px;
            font-family: 'Arial Black', Gadget, sans-serif;
        }

        .logo-text span { color: var(--accent-red); }

        .score-board {
            display: flex;
            justify-content: space-around;
            background: #EDF2F7;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 25px;
            font-weight: bold;
            border-left: 5px solid var(--primary);
        }

        .score-val { color: var(--accent-red); font-size: 18px; }

        button { 
            background: var(--primary); 
            color: white; 
            border: none; 
            padding: 12px 24px; 
            margin: 8px; 
            border-radius: 8px; 
            cursor: pointer; 
            font-size: 15px; 
            font-weight: 600;
            transition: all 0.2s ease; 
            box-shadow: 0 4px 6px rgba(10,37,64,0.1);
        }

        button:hover { background: #00152B; }

        .btn-audio {
            background: transparent;
            color: var(--primary);
            padding: 6px 12px;
            margin: 2px;
            font-size: 14px;
            box-shadow: none;
            border: 1px solid #E2E8F0;
        }

        .btn-audio:hover { background: #EDF2F7; }

        .screen { display: none; }
        .active { display: block; animation: fadeIn 0.3s ease; }

        .table-responsive {
            max-height: 400px; 
            overflow-y: auto; 
            margin-top: 20px;
            border: 1px solid #E2E8F0;
            border-radius: 8px;
        }

        table { width: 100%; border-collapse: collapse; text-align: left; font-size: 15px; }
        th { background: var(--primary); color: white; padding: 12px; position: sticky; top: 0; z-index: 10; }
        td { padding: 10px 12px; border-bottom: 1px solid #EDF2F7; }
        tr:nth-child(even) { background: #F8FAFC; }
        .translation-row { font-size: 12px; color: #64748B; display: block; margin-top: 2px; }

        input[type="text"] { 
            width: 85%; 
            padding: 12px; 
            margin: 10px 0; 
            border: 2px solid #E2E8F0; 
            border-radius: 8px; 
            font-size: 16px; 
        }

        .feedback { font-weight: bold; margin-top: 15px; font-size: 18px; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="logo-container">
        <svg width="210" height="95" viewBox="0 0 240 110" xmlns="http://w3.org">
            <path d="M 30 75 L 75 30 Q 85 55 95 75 Z" fill="#E2E8F0" stroke="#4A5568" stroke-width="2.5"/>
            <path d="M 65 75 L 120 15 Q 130 50 145 75 Z" fill="#CBD5E1" stroke="#2D3748" stroke-width="2.5"/>
            <path d="M 110 75 L 165 35 Q 175 60 190 75 Z" fill="#E2E8F0" stroke="#4A5568" stroke-width="2.5"/>
            <path d="M 25 78 Q 50 65 75 78 T 125 78 T 175 78 T 225 78" fill="none" stroke="#4299E1" stroke-width="7" stroke-linecap="round"/>
            <path d="M 35 85 Q 60 73 85 85 T 135 85 T 185 85 T 235 85" fill="none" stroke="#2B6CB0" stroke-width="6" stroke-linecap="round"/>
            <path d="M 130 72 Q 175 -5 210 68" fill="none" stroke="#E31B23" stroke-width="5" stroke-linecap="round"/>
            <g transform="translate(105,42) scale(0.65)">
                <path d="M0,30 Q10,25 20,20 Q25,10 32,8 Q35,2 40,0 Q43,5 42,10 Q48,12 55,18 Q48,22 42,24 Q40,30 43,35 Q48,40 56,40 Q46,46 38,46 Q30,50 35,62 Q25,62 18,52 Q12,52 5,46 L0,42 Z" fill="#FFC72C"/>
            </g>
        </svg>
        <div class="logo-text">OZZI<span>E</span>nglish</div>
    </div>

    <div class="score-board">
        <div>Sequência Atual: 🔥 <span id="currentStreak" class="score-val">0</span></div>
        <div>Recorde Pessoal: 🏆 <span id="highScore" class="score-val">0</span></div>
    </div>

    <!-- MENU PRINCIPAL -->
    <div id="menu" class="screen active">
        <h2 style="font-size: 19px; margin-bottom: 15px;">Painel de Treino Interativo</h2>
        <button onclick="changeScreen('mod1'); renderList();">1. Lista & Pronúncia Individual</button>
        <button onclick="changeScreen('mod2'); startWritingGame();">2. Jogo de Escrita</button>
        <button onclick="changeScreen('mod3'); startSpeakingGame();">3. Jogo de Fala (Microfone)</button>
        <button onclick="changeScreen('mod4'); startTranslationGame();">4. Jogo de Tradução</button>
    </div>

    <!-- MÓDULO 1: LISTA -->
    <div id="mod1" class="screen">
        <h3>Lista de Verbos Irregulares</h3>
        <button onclick="changeScreen('menu')" style="background:#4A5568;">Voltar ao Menu</button>
        <div class="table-responsive">
            <table>
                <thead>
                    <tr>
                        <th>Infinitivo</th>
                        <th>Past Simple</th>
                        <th>Particípio</th>
                    </tr>
                </thead>
                <tbody id="verbTableBody"></tbody>
            </table>
        </div>
    </div>

    <!-- MÓDULO 2: ESCRITA -->
    <div id="mod2" class="screen">
        <h3>Jogo de Escrita</h3>
        <p>Complete as duas formas irregulares para o verbo:</p>
        <h2 id="v2" style="color: var(--accent-red); font-size: 28px; margin: 10px 0;">---</h2>
        <input type="text" id="ans2_past" placeholder="Past Simple" autocomplete="off">
        <input type="text" id="ans2_part" placeholder="Past Participle" autocomplete="off">
        <br>
        <button onclick="checkWritingGame()">Submeter Resposta</button>
        <button onclick="changeScreen('menu')" style="background:#4A5568;">Sair</button>
        <div id="fb2" class="feedback"></div>
    </div>

    <!-- MÓDULO 3: FALA -->
    <div id="mod3" class="screen">
        <h3>Jogo de Pronúncia</h3>
        <p>Diga em voz alta a forma correta do <strong>Infinitivo</strong>:</p>
        <h2 id="v3" style="color: #0056b3; font-size: 32px; margin: 10px 0;">---</h2>
        <button onclick="listenSpeech()" style="background: #2B6CB0; font-size: 18px; padding: 15px 30px;">🎤 CLIQUE E FALE AGORA</button>
        <button onclick="speak(document.getElementById('v3').innerText)" class="btn-audio">🔊 Ouvir Exemplo</button>
        
        <div style="margin-top: 25px; border-top: 1px dashed #CBD5E1; padding-top: 15px;">
            <input type="text" id="fallback_speech_text" placeholder="Ou digite a resposta alternativa aqui...">
            <button onclick="checkFallbackSpeech()" class="btn-audio" style="padding:10px 15px;">Validar Texto</button>
        </div>
        <br>
        <button onclick="changeScreen('menu')" style="background:#4A5568;">Sair do Modo</button>
        <div id="fb3" class="feedback"></div>
    </div>

    <!-- MÓDULO 4: TRADUÇÃO -->
    <div id="mod4" class="screen">
        <h3>Jogo de Tradução</h3>
        <p id="q4">Traduza a palavra abaixo:</p>
        <h2 id="v4" style="color: var(--primary); font-size: 28px; margin: 10px 0;">---</h2>
        <input type="text" id="ans4" placeholder="Escreva a tradução correta..." autocomplete="off">
        <br>
        <button onclick="checkTranslationGame()">Verificar</button>
        <button onclick="changeScreen('menu')" style="background:#4A5568;">Sair</button>
        <div id="fb4" class="feedback"></div>
    </div>
</div>

<script>
    // A base de dados mantém os 86 verbos mapeados corretamente
    const verbList = [
        { infinitive: "be", past: "was/were", participle: "been", translation: "ser, estar" },
        { infinitive: "beat", past: "beat", participle: "beaten", translation: "bater" },
        { infinitive: "become", past: "became", participle: "become", translation: "tornar-se" },
        { infinitive: "begin", past: "began", participle: "begun", translation: "começar" },
        { infinitive: "bite", past: "bit", participle: "bitten", translation: "morder" },
        { infinitive: "blow", past: "blew", participle: "blown", translation: "soprar" },
        { infinitive: "break", past: "broke", participle: "broken", translation: "quebrar" },
        { infinitive: "bring", past: "brought", participle: "brought", translation: "trazer" },
        { infinitive: "build", past: "built", participle: "built", translation: "construir" },
        { infinitive: "buy", past: "bought", participle: "bought", translation: "comprar" },
        { infinitive: "catch", past: "caught", participle: "caught", translation: "apanhar" },
        { infinitive: "choose", past: "chose", participle: "chosen", translation: "escolher" },
        { infinitive: "come", past: "came", participle: "come", translation: "vir" },
