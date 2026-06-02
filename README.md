<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>지금 우리 동화중은 - 좀비 서바이벌</title>
    <!-- Tailwind CSS 제공 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* 모바일 터치 시 드래그 및 길게 누르기 방지 */
        body {
            -webkit-user-select: none;
            user-select: none;
            touch-action: none;
            background-color: #0b0f17;
            font-family: 'Malgun Gothic', '맑은 고딕', sans-serif;
        }
        canvas {
            image-rendering: pixelated;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.8);
        }
    </style>
</head>
<body class="flex flex-col items-center justify-center min-h-screen p-2 overflow-hidden text-white select-none">

    <!-- 게임 컨테이너 -->
    <div id="game-container" class="relative flex flex-col items-center w-full max-w-4xl">
        
        <!-- 헤더 / UI -->
        <div class="w-full flex justify-between items-center mb-2 px-2">
            <h1 class="text-xl md:text-3xl font-extrabold text-red-600 tracking-wider drop-shadow-[0_2px_4px_rgba(0,0,0,0.9)] animate-pulse">
                🚨 지금 우리 동화중은
            </h1>
            <div class="flex gap-2">
                <div id="score-display" class="bg-neutral-900 border border-neutral-700 px-3 py-1 rounded text-sm md:text-base font-bold text-yellow-400">
                    SCORE: 0
                </div>
                <div id="stage-display" class="bg-red-950 border border-red-700 px-3 py-1 rounded text-sm md:text-base font-bold text-red-200">
                    STAGE 1
                </div>
            </div>
        </div>

        <!-- 게임 화면 (Canvas) -->
        <div class="relative w-full flex justify-center items-center">
            <canvas id="gameCanvas" class="border-4 border-red-950 rounded-lg max-w-full bg-neutral-950"></canvas>
            
            <!-- 오버레이 화면 (시작, 게임오버, 클리어) -->
            <div id="overlay" class="absolute inset-0 bg-black/95 flex flex-col items-center justify-center p-6 text-center rounded-lg">
                <h2 id="overlay-title" class="text-3xl md:text-5xl font-black text-red-600 mb-4 tracking-widest drop-shadow-[0_4px_6px_rgba(0,0,0,0.8)]">
                    지금 우리 동화중은
                </h2>
                <p id="overlay-desc" class="text-sm md:text-base text-gray-300 max-w-md mb-6 leading-relaxed">
                    동화중학교 체육관 구석, 최후의 장비 보관함 앞까지 몰렸습니다! <br>
                    뒤편에 있는 <span class="text-yellow-400 font-bold">‘체육시간’ 비상 상자</span>가 좀비들에게 부서지지 않게 사수하세요. <br>
                    <span class="text-red-500 font-bold">상자 내구도(📦)</span>나 본인의 체력이 바닥나면 끝장입니다!
                </p>
                
                <!-- 조작법 및 규칙 안내 -->
                <div class="grid grid-cols-2 gap-2 max-w-md mb-6 text-xs text-neutral-400">
                    <div class="p-2 bg-neutral-900 rounded border border-neutral-800 text-left">
                        <span class="block text-sm text-yellow-400 font-bold">⌨️ PC 조작법</span>
                        • 공중 부양: <span class="text-white">위 화살표 (↑) / W (길게 누르기)</span><br>
                        • 무한 사격: <span class="text-white">왼쪽 화살표 (←) / A (홀딩 시 연사)</span>
                    </div>
                    <div class="p-2 bg-neutral-900 rounded border border-neutral-800 text-left">
                        <span class="block text-sm text-red-500 font-bold">👹 보스 정보</span>
                        • 각 단계 마다 고유 패턴의 <span class="text-red-400 font-bold">대형 보스</span> 출현!<br>
                        • 보스를 격파해야 스테이지를 무사히 탈출할 수 있습니다!
                    </div>
                </div>

                <button id="start-btn" class="bg-red-700 hover:bg-red-600 text-white font-extrabold text-lg md:text-xl px-10 py-3 rounded-full shadow-2xl transform active:scale-95 transition-all">
                    체육 상자 지키기 시작
                </button>
            </div>
        </div>

        <!-- 하단 정보 패널 -->
        <div class="w-full flex justify-between items-center mt-2 px-2 text-xs md:text-sm text-gray-400 bg-neutral-900/60 p-2 rounded-lg">
            <div class="flex gap-4">
                <span>🎒 내 체력: <span id="hp-hearts" class="text-red-500 font-bold">❤️❤️❤️</span></span>
                <span>📦 상자 내구도: <span id="box-durability" class="text-green-400 font-bold">100%</span></span>
                <span>🔥 무기: <span id="weapon-status" class="text-blue-400 font-bold">기본 권총</span></span>
            </div>
            <div class="hidden md:block">
                비행/부양(한계 있음): <span class="text-white font-bold">[↑ / W 홀딩]</span> | 무한사격: <span class="text-white font-bold">[← / A 홀딩]</span>
            </div>
        </div>

        <!-- 모바일 가상 패드 (모바일 화면에서만 표시) -->
        <div id="mobile-controls" class="flex justify-between items-center w-full max-w-md mt-4 px-4 hidden">
            <!-- 점프/비행 버튼 (누르고 있으면 부양) -->
            <button id="jump-btn" class="w-20 h-20 bg-blue-900/80 active:bg-blue-600 text-white font-extrabold rounded-full border-4 border-blue-950 flex flex-col items-center justify-center text-sm shadow-lg active:scale-90 select-none touch-none">
                <span class="text-xl">▲</span>
                <span>부양/비행</span>
            </button>
            
            <!-- 공격 버튼 (누르고 있으면 무한연사) -->
            <button id="attack-btn" class="w-24 h-24 bg-red-800/80 active:bg-red-600 text-white font-extrabold rounded-full border-4 border-red-950 flex flex-col items-center justify-center text-base shadow-lg active:scale-90 select-none touch-none">
                <span class="text-2xl">←</span>
                <span>무한사격</span>
            </button>
        </div>
    </div>

    <script>
        // --- 게임 설정 및 변수 ---
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const startBtn = document.getElementById('start-btn');
        const overlay = document.getElementById('overlay');
        const overlayTitle = document.getElementById('overlay-title');
        const overlayDesc = document.getElementById('overlay-desc');
        const hpHearts = document.getElementById('hp-hearts');
        const boxDurabilityDisplay = document.getElementById('box-durability');
        const weaponStatus = document.getElementById('weapon-status');
        const stageDisplay = document.getElementById('stage-display');
        const scoreDisplay = document.getElementById('score-display');
        const mobileControls = document.getElementById('mobile-controls');

        // 반응형 해상도 설정
        const CANVAS_WIDTH = 800;
        const CANVAS_HEIGHT = 400;
        canvas.width = CANVAS_WIDTH;
        canvas.height = CANVAS_HEIGHT;

        let gameState = 'START'; // START, PLAYING, GAMEOVER, CLEAR, VICTORY
        let stage = 1;
        let score = 0;
        const groundY = 320; // 지면의 높이

        // 배경 스크롤 속도 제어
        let bgScrollX = 0;

        // 지켜야 하는 "체육시간" 상자 정보
        let peBox = {
            x: 720, // 우측 벽 끝에 밀착 배치
            y: groundY - 80,
            width: 70,
            height: 80,
            hp: 100,
            maxHp: 100
        };

        // 엔티티 정의
        let player = {
            x: 640, // 상자 앞에 서 있도록 시작 x 위치 조절
            y: groundY - 48, // 지면 발끝 기준
            width: 32,
            height: 48,
            vy: 0,
            normalGravity: 0.6,
            flyGravity: -0.15, // 상승 키를 누르고 있을 때 역으로 가해지는 중력 저항
            jumpForce: -6,
            maxFlySpeed: -5,
            isGrounded: true,
            hp: 3,
            maxHp: 3,
            weapon: 'pistol', // pistol, shotgun, machinegun
            ammo: Infinity,
            shootCooldown: 0,
            invincibleTimer: 0,
            recoilX: 0
        };

        let bullets = [];
        let zombies = [];
        let items = [];
        let particles = [];
        let splats = [];

        // 좀비 스폰 및 단계별 보스 제어 변수
        let zombieSpawnTimer = 0;
        let zombiesKilledThisStage = 0;
        const targetKillsForBoss = 15; // 보스 출현 전 처치해야 하는 일반 좀비 수
        let bossSpawned = false;
        let currentBoss = null; // 활성화된 스테이지 보스 객체

        // 무기 스펙 정의 (모든 무기 탄약 무제한)
        const WEAPONS = {
            pistol: { name: '무한 권총 🔫', cooldown: 20, damage: 1, color: '#f59e0b' },
            shotgun: { name: '무한 산탄총 🔫🔥', cooldown: 35, damage: 2, color: '#10b981' },
            machinegun: { name: '무한 기관총 ⚔️🔥', cooldown: 7, damage: 0.8, color: '#ef4444' }
        };

        // 입력 상태
        const keys = {};

        // --- 이벤트 리스너 등록 ---
        window.addEventListener('keydown', e => {
            const key = e.key.toLowerCase();
            keys[key] = true;

            // 브라우저 뷰포트 스크롤 방지
            if (e.key === 'ArrowUp' || e.key === 'ArrowLeft' || key === 'w' || key === 'a') {
                e.preventDefault();
            }
        });
        window.addEventListener('keyup', e => {
            keys[e.key.toLowerCase()] = false;
        });

        startBtn.addEventListener('click', () => {
            if (gameState === 'START' || gameState === 'GAMEOVER' || gameState === 'VICTORY') {
                score = 0;
                resetGame(1);
                startGame();
            } else if (gameState === 'CLEAR') {
                resetGame(stage + 1);
                startGame();
            }
        });

        // 모바일 기기 감지
        function isMobile() {
            return /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) || window.innerWidth < 768;
        }

        if (isMobile()) {
            mobileControls.classList.remove('hidden');
            setupMobileControls();
        }

        // --- 모바일 가상 패드 구현 ---
        let mobileJumpActive = false;
        let mobileShootActive = false;

        function setupMobileControls() {
            const jumpBtn = document.getElementById('jump-btn');
            const attackBtn = document.getElementById('attack-btn');

            jumpBtn.addEventListener('touchstart', e => {
                e.preventDefault();
                mobileJumpActive = true;
            });
            jumpBtn.addEventListener('touchend', e => {
                e.preventDefault();
                mobileJumpActive = false;
            });

            attackBtn.addEventListener('touchstart', e => {
                e.preventDefault();
                mobileShootActive = true;
            });
            attackBtn.addEventListener('touchend', e => {
                e.preventDefault();
                mobileShootActive = false;
            });
        }

        // --- 게임 초기화 및 제어 ---

        function resetGame(targetStage) {
            stage = targetStage;
            zombiesKilledThisStage = 0;
            bossSpawned = false;
            currentBoss = null;
            stageDisplay.innerText = `STAGE ${stage}`;
            scoreDisplay.innerText = `SCORE: ${score}`;

            player.hp = player.maxHp;
            player.weapon = 'pistol';
            player.y = groundY - 48;
            player.x = 640;
            player.vy = 0;
            player.isGrounded = true;
            player.invincibleTimer = 0;
            player.recoilX = 0;

            // "체육시간" 상자 내구도 초기화
            peBox.hp = peBox.maxHp;

            bullets = [];
            zombies = [];
            items = [];
            particles = [];
            splats = [];
            zombieSpawnTimer = 0;

            updateUI();
        }

        function startGame() {
            gameState = 'PLAYING';
            overlay.classList.add('hidden');
        }

        function updateUI() {
            // 하트 드로잉
            let hearts = '';
            for (let i = 0; i < player.maxHp; i++) {
                if (i < player.hp) hearts += '❤️';
                else hearts += '🖤';
            }
            hpHearts.innerHTML = hearts;

            // 상자 내구도 텍스트 업데이트
            const roundedHp = Math.max(0, Math.ceil(peBox.hp));
            boxDurabilityDisplay.innerText = `${roundedHp}%`;
            if (roundedHp > 50) {
                boxDurabilityDisplay.className = "text-green-400 font-bold";
            } else if (roundedHp > 20) {
                boxDurabilityDisplay.className = "text-yellow-400 font-bold";
            } else {
                boxDurabilityDisplay.className = "text-red-500 font-bold animate-pulse";
            }

            // 무기 상태 표시
            const currentWepSpec = WEAPONS[player.weapon];
            weaponStatus.innerText = currentWepSpec.name;
            weaponStatus.style.color = currentWepSpec.color;
        }

        // --- 무기 발사 기능 ---
        function shoot() {
            if (gameState !== 'PLAYING' || player.shootCooldown > 0) return;

            const spec = WEAPONS[player.weapon];
            player.shootCooldown = spec.cooldown;

            // 격발 시 미세한 반동
            player.recoilX = 8;

            const bulletY = player.y + 16;
            // 공중 좀비의 고도는 (groundY - 120 = 200). 플레이어의 비행 고도가 220 이하일 때 공중 사격 판정 적용
            const bulletIsHigh = player.y < (groundY - 80);

            if (player.weapon === 'pistol') {
                bullets.push({
                    x: player.x - 10,
                    y: bulletY,
                    vx: -12,
                    damage: spec.damage,
                    size: 4,
                    color: '#fbbf24',
                    isHigh: bulletIsHigh
                });
            } else if (player.weapon === 'shotgun') {
                bullets.push({ x: player.x - 10, y: bulletY - 5, vx: -11, vy: -1.2, damage: spec.damage, size: 4.5, color: '#10b981', isHigh: bulletIsHigh });
                bullets.push({ x: player.x - 10, y: bulletY, vx: -12, vy: 0, damage: spec.damage, size: 4.5, color: '#10b981', isHigh: bulletIsHigh });
                bullets.push({ x: player.x - 10, y: bulletY + 5, vx: -11, vy: 1.2, damage: spec.damage, size: 4.5, color: '#10b981', isHigh: bulletIsHigh });
            } else if (player.weapon === 'machinegun') {
                const spreadY = (Math.random() - 0.5) * 1.5;
                bullets.push({
                    x: player.x - 10,
                    y: bulletY,
                    vx: -14,
                    vy: spreadY,
                    damage: spec.damage,
                    size: 3.5,
                    color: '#f87171',
                    isHigh: bulletIsHigh
                });
            }

            // 총구 불빛 파티클
            createFlashParticle(player.x - 12, bulletY);
        }

        // --- 실시간 물리 & 상태 업데이트 ---

        function update() {
            if (gameState !== 'PLAYING') return;

            // 배경 스크롤 (학교 복도 스크롤링 연출)
            bgScrollX += 1.5;

            // 1. 공중 비행 / 부양 메커니즘
            const isFlyKeyPressed = keys['arrowup'] || keys['w'] || mobileJumpActive;

            if (isFlyKeyPressed) {
                if (Math.random() > 0.4) {
                    createBoosterParticle(player.x + 16, player.y + player.height - 5);
                }

                player.isGrounded = false;
                player.vy += player.flyGravity;
                
                if (player.vy < player.maxFlySpeed) {
                    player.vy = player.maxFlySpeed;
                }
            } else {
                player.vy += player.normalGravity;
            }

            player.y += player.vy;

            // 비행 한계 고도 설정: 공중 좀비의 고도 (groundY - 120 = 200)까지만 날 수 있도록 설정
            const flightCeiling = groundY - 120; 
            if (player.y < flightCeiling) {
                player.y = flightCeiling;
                player.vy = 0;
            }

            // 바닥면 착지 충돌 체크
            if (player.y >= groundY - player.height) {
                player.y = groundY - player.height;
                player.vy = 0;
                player.isGrounded = true;
            }

            // 2. 사격 제어 (왼쪽 화살표 또는 A 키 홀딩 시 무한 사격 연사 지원)
            if (keys['arrowleft'] || keys['a'] || mobileShootActive) {
                shoot();
            }

            if (player.recoilX > 0) {
                player.recoilX -= 0.8;
            } else {
                player.recoilX = 0;
            }

            if (player.shootCooldown > 0) player.shootCooldown--;
            if (player.invincibleTimer > 0) player.invincibleTimer--;

            // 총알 물리 업데이트
            bullets.forEach((b, bIdx) => {
                b.x += b.vx;
                if (b.vy) b.y += b.vy;

                // 화면 밖으로 나간 총알 제거
                if (b.x < 0 || b.y < 0 || b.y > CANVAS_HEIGHT) {
                    bullets.splice(bIdx, 1);
                }
            });

            // 일반 좀비 소환 알고리즘 (보스가 등장하기 전까지만 일반 좀비가 소환됩니다)
            if (!bossSpawned) {
                zombieSpawnTimer++;
                const spawnInterval = Math.max(35, 100 - (stage * 15));
                if (zombieSpawnTimer >= spawnInterval) {
                    zombieSpawnTimer = 0;
                    spawnZombie();
                }

                // 지정된 수를 사살하면 보스전이 발령됩니다.
                if (zombiesKilledThisStage >= targetKillsForBoss) {
                    spawnStageBoss();
                }
            }

            // 3단계 보스 고유 소환 패턴 처리
            if (currentBoss && currentBoss.type === 'stage3_boss') {
                currentBoss.summonTimer++;
                if (currentBoss.summonTimer > 240) { // 주기적으로 꼬마 좀비들 소환해 전방 교란
                    currentBoss.summonTimer = 0;
                    spawnBossMinions(currentBoss.x);
                }
            }

            // 좀비 업데이트
            zombies.forEach((z, zIdx) => {
                // 상자 경계면에 닿았는지 체크 (상자 x가 720이므로 좀비 x+폭이 720에 닿으면 공격 모드 진입)
                const reachedBox = (z.x + z.width) >= peBox.x;

                if (!reachedBox) {
                    // 상자에 도달하기 전에는 전진
                    z.x += z.speed;
                    
                    // 공중 좀비의 위아래 비행 날갯짓 효과
                    if (z.type === 'air' || z.type === 'stage2_boss') {
                        z.y = z.baseY + Math.sin(Date.now() / 150) * 15;
                    }
                } else {
                    // [상자 도달 완료] 상자를 향해 멈추고 직접 타격 데미지를 지속적으로 입힙니다.
                    z.x = peBox.x - z.width; // 위치 고정

                    // 좀비별 공격 속도 및 파괴력 차등 설정
                    let damageToBox = 0.05; // 기본
                    if (z.type === 'giant') damageToBox = 0.18; // 거대 좀비는 상자를 잘 부숨
                    if (z.type === 'air') damageToBox = 0.08;

                    // 보스들의 데미지 차등
                    if (z.type === 'stage1_boss') damageToBox = 0.35; // 강력한 체육부장
                    if (z.type === 'stage2_boss') {
                        damageToBox = 0.25;
                        z.y = peBox.y + 10;
                    }
                    if (z.type === 'stage3_boss') damageToBox = 0.45; // 교장 선생님 좀비의 압도적 파괴

                    peBox.hp -= damageToBox;
                    updateUI();

                    // 상자 피격 불꽃/나무조각 튀는 파티클 수시로 방출
                    if (Math.random() < 0.2) {
                        createWoodScratchParticle(peBox.x, z.y + z.height / 2);
                    }

                    // 상자 파괴 시 게임오버
                    if (peBox.hp <= 0) {
                        gameOver(true); // 상자 파괴로 인한 게임오버 마킹
                    }
                }

                // 플레이어와의 직접 충돌 검사 (피격 판정)
                const distToPlayer = Math.abs(z.x - player.x);
                if (distToPlayer < (z.width/2 + player.width/2) && player.invincibleTimer <= 0) {
                    if (player.y + player.height > z.y && player.y < z.y + z.height) {
                        player.hp--;
                        player.invincibleTimer = 50;
                        createBloodParticles(player.x + 10, player.y + 20, 15);
                        z.x -= 40; // 충돌 시 좀비 넉백
                        updateUI();

                        if (player.hp <= 0) {
                            gameOver(false); // 플레이어 체력 바닥으로 인한 사망
                        }
                    }
                }

                // 총알과의 충돌 검사
                bullets.forEach((b, bIdx) => {
                    const hitX = b.x >= z.x && b.x <= z.x + z.width;
                    let hitY = false;

                    // 보스 또는 공중 좀비의 수직 적중 판정 적용
                    if (z.type === 'air' || z.type === 'stage2_boss') {
                        hitY = b.isHigh && (b.y >= z.y && b.y <= z.y + z.height);
                    } else {
                        hitY = !b.isHigh && (b.y >= z.y && b.y <= z.y + z.height);
                    }

                    if (hitX && hitY) {
                        z.hp -= b.damage;

                        // 넉백 저항
                        let kbDist = 12;
                        if (player.weapon === 'shotgun') kbDist = 40;
                        if (z.type === 'giant') kbDist = player.weapon === 'shotgun' ? 15 : 4;
                        if (z.isBoss) kbDist = player.weapon === 'shotgun' ? 5 : 1; // 보스는 무거워서 거의 밀려나지 않음

                        z.x -= kbDist;
                        
                        createBloodParticles(b.x, b.y, z.isBoss ? 15 : 6);
                        bullets.splice(bIdx, 1);

                        if (z.hp <= 0) {
                            killZombie(z, zIdx);
                        }
                    }
                });
            });

            // 아이템 수집 체크
            items.forEach((item, itemIdx) => {
                item.x += 1.5;
                const distToPlayer = Math.abs(item.x - player.x);
                if (distToPlayer < 30) {
                    if (item.type === 'shotgun' || item.type === 'machinegun') {
                        player.weapon = item.type;
                        player.ammo = Infinity; 
                    } else if (item.type === 'heal') {
                        player.hp = Math.min(player.maxHp, player.hp + 1);
                    }
                    createItemCollectEffect(item.x, item.y, item.color);
                    items.splice(itemIdx, 1);
                    updateUI();
                }

                if (item.x > CANVAS_WIDTH + 50) {
                    items.splice(itemIdx, 1);
                }
            });

            // 파티클 수명 업데이트
            particles.forEach((p, idx) => {
                p.x += p.vx;
                p.y += p.vy;
                p.life--;
                if (p.life <= 0) particles.splice(idx, 1);
            });
        }

        // --- 좀비 소환 로직 ---
        function spawnZombie() {
            const types = [
                { type: 'normal', emoji: '🧟', speed: 1.4, hp: 2.2, height: 42, width: 28 }, // 기본좀비
                { type: 'air', emoji: '🦅', speed: 2.0, hp: 1.0, height: 32, width: 32 },   // 공중좀비
                { type: 'giant', emoji: '👹', speed: 0.7, hp: 7.5, height: 72, width: 52 }  // 거대좀비
            ];

            let pickPool = [types[0]];
            if (stage >= 2 || Math.random() > 0.4) {
                pickPool.push(types[1]);
            }
            if (stage >= 2 && Math.random() > 0.6) {
                pickPool.push(types[2]);
            }

            const proto = pickPool[Math.floor(Math.random() * pickPool.length)];
            
            let zy = groundY - proto.height;
            let baseY = 0;

            if (proto.type === 'air') {
                baseY = groundY - 120;
                zy = baseY;
            }

            zombies.push({
                x: -60,
                y: zy,
                baseY: baseY,
                isBoss: false,
                ...proto,
                maxHp: proto.hp
            });
        }

        // --- 보스 소환 시스템 ---
        function spawnStageBoss() {
            bossSpawned = true;
            
            // 경고 파티클 및 보스 레이드 알림 문자 연출
            for (let i = 0; i < 20; i++) {
                particles.push({
                    x: 100 + Math.random() * 300,
                    y: 100 + Math.random() * 100,
                    vx: (Math.random() - 0.5) * 8,
                    vy: (Math.random() - 0.5) * 8,
                    radius: Math.random() * 4 + 3,
                    color: '#dc2626',
                    life: 50
                });
            }

            // 보스 생성 펙터
            if (stage === 1) {
                // 1단계 보스: 거대 체육부장 좀비
                currentBoss = {
                    type: 'stage1_boss',
                    emoji: '👹',
                    speed: 0.5,
                    hp: 70, // 강력한 피통
                    maxHp: 70,
                    height: 96,
                    width: 72,
                    x: -100,
                    y: groundY - 96,
                    isBoss: true,
                    name: 'STAGE 1 BOSS: 체육부장 좀비'
                };
            } else if (stage === 2) {
                // 2단계 보스: 급식 이모 좀비 (고공 타격)
                currentBoss = {
                    type: 'stage2_boss',
                    emoji: '🦅',
                    speed: 1.2,
                    hp: 110,
                    maxHp: 110,
                    height: 70,
                    width: 70,
                    x: -100,
                    y: groundY - 120,
                    baseY: groundY - 120,
                    isBoss: true,
                    name: 'STAGE 2 BOSS: 급식 이모 좀비'
                };
            } else {
                // 3단계 최종 보스: 동화중 교장선생님 좀비
                currentBoss = {
                    type: 'stage3_boss',
                    emoji: '💀',
                    speed: 0.6,
                    hp: 180,
                    maxHp: 180,
                    height: 100,
                    width: 75,
                    x: -100,
                    y: groundY - 100,
                    isBoss: true,
                    summonTimer: 0,
                    name: 'FINAL BOSS: 교장선생님 좀비'
                };
            }

            zombies.push(currentBoss);
        }

        // 보스 부하 소환
        function spawnBossMinions(bossX) {
            zombies.push({
                type: 'normal',
                emoji: '🏃‍♂️',
                speed: 2.2,
                hp: 1.5,
                maxHp: 1.5,
                height: 36,
                width: 24,
                x: bossX + 40,
                y: groundY - 36,
                isBoss: false
            });
        }

        // --- 좀비 소멸 및 점수 누적 ---
        function killZombie(z, idx) {
            zombies.splice(idx, 1);
            
            if (z.isBoss) {
                // 보스를 해치우면 무조건 해당 스테이지 클리어!
                score += stage * 2000;
                stageClear();
                return;
            }

            if (z.type === 'giant') {
                score += 350;
            } else if (z.type === 'air') {
                score += 200;
            } else {
                score += 100;
            }
            
            // 일반 좀비 사냥 집계
            if (!bossSpawned) {
                zombiesKilledThisStage++;
            }
            scoreDisplay.innerText = `SCORE: ${score}`;

            // 처치된 자리에 핏자국 연출
            splats.push({
                x: z.x + z.width / 2,
                y: groundY - 2,
                size: z.type === 'giant' ? Math.random() * 25 + 20 : Math.random() * 15 + 10,
                color: 'rgba(127, 29, 29, 0.55)'
            });

            createBloodParticles(z.x + z.width/2, z.y + z.height/2, z.type === 'giant' ? 25 : 12);

            const dropChance = z.type === 'giant' ? 0.6 : 0.22;
            if (Math.random() < dropChance) {
                spawnItemAt(z.x, z.y);
            }
        }

        // --- 아이템 생성 ---
        function spawnItemAt(x, y) {
            const types = [
                { type: 'shotgun', symbol: '🔫', text: 'SHOTGUN', color: '#10b981' },
                { type: 'machinegun', symbol: '🔥', text: 'M-GUN', color: '#ef4444' },
                { type: 'heal', symbol: '🩹', text: 'HEAL', color: '#3b82f6' }
            ];
            const chosen = types[Math.floor(Math.random() * types.length)];
            items.push({
                x: x,
                y: groundY - 30,
                ...chosen
            });
        }

        // --- 파티클 이펙트 라이브러리 ---

        function createBloodParticles(x, y, count) {
            for (let i = 0; i < count; i++) {
                particles.push({
                    x: x,
                    y: y,
                    vx: (Math.random() - 0.7) * 5 - 1.5,
                    vy: (Math.random() - 0.5) * 6 - 2.5,
                    radius: Math.random() * 4.5 + 1.5,
                    color: 'rgba(185, 28, 28, 0.95)',
                    life: 25
                });
            }
        }

        function createDustParticles(x, y, count) {
            for (let i = 0; i < count; i++) {
                particles.push({
                    x: x,
                    y: y,
                    vx: (Math.random() - 0.5) * 3,
                    vy: (Math.random() - 0.5) * 2,
                    radius: Math.random() * 3 + 1,
                    color: 'rgba(100, 116, 139, 0.4)',
                    life: 15
                });
            }
        }

        function createBoosterParticle(x, y) {
            particles.push({
                x: x + (Math.random() - 0.5) * 14,
                y: y,
                vx: (Math.random() - 0.5) * 1.5,
                vy: Math.random() * 2 + 1.5,
                radius: Math.random() * 3 + 1,
                color: Math.random() > 0.5 ? 'rgba(239, 68, 68, 0.7)' : 'rgba(253, 224, 71, 0.5)',
                life: 12
            });
        }

        function createFlashParticle(x, y) {
            particles.push({
                x: x,
                y: y,
                vx: -0.5,
                vy: 0,
                radius: 12,
                color: 'rgba(253, 224, 71, 0.85)',
                life: 3
            });
        }

        // 상자 피격 시 튀는 톱밥/먼지 이펙트
        function createWoodScratchParticle(x, y) {
            for (let i = 0; i < 3; i++) {
                particles.push({
                    x: x,
                    y: y + (Math.random() - 0.5) * 20,
                    vx: -(Math.random() * 3 + 1), // 왼쪽으로 튕겨져 나감
                    vy: (Math.random() - 0.5) * 4,
                    radius: Math.random() * 2.5 + 1,
                    color: '#a16207', // 갈색 황토빛 우드톤
                    life: 18
                });
            }
        }

        function createItemCollectEffect(x, y, color) {
            for (let i = 0; i < 10; i++) {
                particles.push({
                    x: x,
                    y: y,
                    vx: (Math.random() - 0.5) * 5,
                    vy: (Math.random() - 0.5) * 5,
                    radius: Math.random() * 3.5 + 1.5,
                    color: color,
                    life: 20
                });
            }
        }

        // --- 엔드게임 핸들러 ---

        function gameOver(isBoxDestroyed) {
            gameState = 'GAMEOVER';
            overlay.classList.remove('hidden');
            overlayTitle.innerText = "🚨 방어선 함락!";
            overlayTitle.className = "text-red-600 text-3xl md:text-5xl font-black mb-4";
            
            if (isBoxDestroyed) {
                overlayDesc.innerHTML = `뒤편의 <span class="text-red-500 font-bold">‘체육시간’ 상자</span>가 좀비들에게 완전히 완파되었습니다. <br>최종 기록 점수: <span class="text-yellow-400 font-bold">${score}점</span>`;
            } else {
                overlayDesc.innerHTML = `좀비들의 무차별 돌격으로 플레이어가 감염되었습니다. <br>최종 기록 점수: <span class="text-yellow-400 font-bold">${score}점</span>`;
            }
            startBtn.innerText = "다시 복도로 돌입하기";
        }

        function stageClear() {
            if (stage < 3) {
                gameState = 'CLEAR';
                overlay.classList.remove('hidden');
                overlayTitle.innerText = `🏫 STAGE ${stage} 보스 격퇴!`;
                overlayTitle.className = "text-green-500 text-3xl md:text-5xl font-black mb-4";
                overlayDesc.innerHTML = `무사히 우두머리 좀비를 격퇴하고 체육 상자를 지켜냈습니다! <br>다음 구역에는 <span class="text-red-500 font-bold">더 빠르고 악독한 보스</span>가 대기하고 있습니다.`;
                startBtn.innerText = `Stage ${stage + 1} 구역 진입`;
            } else {
                gameState = 'VICTORY';
                overlay.classList.remove('hidden');
                overlayTitle.innerText = "🎉 동화중학교 완전 해방! 🎉";
                overlayTitle.className = "text-yellow-400 text-3xl md:text-5xl font-black mb-4 animate-bounce";
                overlayDesc.innerHTML = `교장선생님 좀비까지 완벽 격파했습니다! <br>체육 상자를 안전하게 구출 헬기로 이송 완료했습니다. <br>최종 달성 스코어: <span class="text-green-400 font-bold font-black text-xl">${score}점</span>`;
                startBtn.innerText = "처음부터 다시 도전하기";
            }
        }

        // --- 캔버스 렌더링 시스템 ---

        function draw() {
            // 전체 칠판 톤 배경
            ctx.fillStyle = '#0a0d16';
            ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT);

            // 1. 스크롤 학교 복도 배경 연출
            ctx.save();
            ctx.translate(-(bgScrollX % 400), 0);
            for (let i = 0; i < 4; i++) {
                const offX = i * 400;
                
                // 깨진 창문 및 외부 달빛 구도
                ctx.fillStyle = '#1e293b';
                ctx.fillRect(offX + 50, 60, 120, 80);
                ctx.fillStyle = '#0f172a';
                ctx.fillRect(offX + 108, 60, 4, 80);
                ctx.fillRect(offX + 50, 98, 120, 4);

                // 학교 캐비닛
                ctx.fillStyle = '#111827';
                ctx.fillRect(offX + 220, 120, 80, 100);
                ctx.strokeStyle = '#374151';
                ctx.strokeRect(offX + 220, 120, 80, 100);
                ctx.strokeRect(offX + 220, 120, 40, 100);

                // 표어 문구
                ctx.fillStyle = '#1e293b';
                ctx.fillRect(offX + 310, 40, 60, 20);
                ctx.font = '7px sans-serif';
                ctx.fillStyle = '#94a3b8';
                ctx.textAlign = 'center';
                ctx.fillText('신체단련', offX + 340, 52);
            }
            ctx.restore();

            // 2. 복도 타일 바닥
            ctx.fillStyle = '#1e293b';
            ctx.fillRect(0, groundY, CANVAS_WIDTH, CANVAS_HEIGHT - groundY);
            
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(0, groundY, CANVAS_WIDTH, 4);
            ctx.fillRect(0, groundY + 30, CANVAS_WIDTH, 2);

            // 타일 바닥 혈흔 자국
            splats.forEach(s => {
                ctx.fillStyle = s.color;
                ctx.beginPath();
                ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
                ctx.fill();
            });

            // 3. 지켜야하는 "체육시간" 대형 상자 그리기 (우측 끝에 위치)
            ctx.save();
            // 나무 몸체
            ctx.fillStyle = '#78350f'; // 짙은 나무색
            ctx.fillRect(peBox.x, peBox.y, peBox.width, peBox.height);
            
            // 상자 모서리 철제 마감 보강선
            ctx.strokeStyle = '#451a03';
            ctx.lineWidth = 4;
            ctx.strokeRect(peBox.x, peBox.y, peBox.width, peBox.height);
            ctx.beginPath();
            ctx.moveTo(peBox.x + peBox.width/2, peBox.y);
            ctx.lineTo(peBox.x + peBox.width/2, peBox.y + peBox.height);
            ctx.stroke();

            // 상자 위 "체육시간" 크게 써있는 레트로 텍스트 표시
            ctx.fillStyle = '#fef08a'; // 노란색 글씨
            ctx.font = 'bold 11px "Malgun Gothic"';
            ctx.textAlign = 'center';
            ctx.fillText('체', peBox.x + peBox.width / 4, peBox.y + 24);
            ctx.fillText('육', peBox.x + peBox.width / 4, peBox.y + 42);
            ctx.fillText('시', peBox.x + peBox.width / 4, peBox.y + 60);

            ctx.fillStyle = '#f87171'; // "간"만 빨간색 강조
            ctx.fillText('간', peBox.x + peBox.width / 4, peBox.y + 78);

            // 상자 우측 절반 데코레이션 (구멍 뚫린 환기구 구도)
            ctx.fillStyle = '#1e0c03';
            ctx.fillRect(peBox.x + peBox.width/2 + 8, peBox.y + 20, 18, 8);
            ctx.fillRect(peBox.x + peBox.width/2 + 8, peBox.y + 36, 18, 8);
            ctx.fillRect(peBox.x + peBox.width/2 + 8, peBox.y + 52, 18, 8);

            // 상자 내구도 개별 체력 바 드로잉
            const boxHpPercent = peBox.hp / peBox.maxHp;
            ctx.fillStyle = 'rgba(0,0,0,0.7)';
            ctx.fillRect(peBox.x, peBox.y - 14, peBox.width, 6);
            ctx.fillStyle = boxHpPercent > 0.4 ? '#22c55e' : '#ef4444';
            ctx.fillRect(peBox.x, peBox.y - 14, peBox.width * boxHpPercent, 6);

            ctx.restore();

            // 4. 드롭 아이템 그리기
            items.forEach(item => {
                ctx.fillStyle = 'rgba(255, 255, 255, 0.12)';
                ctx.beginPath();
                ctx.arc(item.x, item.y, 16, 0, Math.PI * 2);
                ctx.fill();

                ctx.font = '20px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(item.symbol, item.x, item.y);

                ctx.font = 'bold 8px Arial';
                ctx.fillStyle = item.color;
                ctx.fillText(item.text, item.x, item.y - 18);
            });

            // 5. 좀비 및 보스 렌더링
            zombies.forEach(z => {
                ctx.save();
                
                // 좀비 섀도우
                ctx.fillStyle = 'rgba(0, 0, 0, 0.4)';
                ctx.beginPath();
                if (z.type === 'air' || z.type === 'stage2_boss') {
                    ctx.fillStyle = 'rgba(0, 0, 0, 0.18)';
                    ctx.arc(z.x + z.width / 2, groundY, z.width / 3, 0, Math.PI * 2);
                } else {
                    ctx.arc(z.x + z.width / 2, groundY, z.width / 2, 0, Math.PI * 2);
                }
                ctx.fill();

                // 좀비 이모지 이미지 그리기
                ctx.font = `${z.height - 4}px sans-serif`;
                ctx.textAlign = 'left';
                ctx.textBaseline = 'bottom';
                ctx.fillText(z.emoji, z.x, z.y + z.height);

                // 일반 좀비용 작은 체력바 (보스가 아닐 때만 노출)
                if (!z.isBoss && z.hp < z.maxHp) {
                    const barWidth = z.width;
                    const hpPercent = z.hp / z.maxHp;
                    ctx.fillStyle = 'rgba(0,0,0,0.6)';
                    ctx.fillRect(z.x, z.y - 10, barWidth, 5);
                    ctx.fillStyle = z.type === 'giant' ? '#e11d48' : '#ef4444';
                    ctx.fillRect(z.x, z.y - 10, barWidth * hpPercent, 5);
                }

                ctx.restore();
            });

            // 6. 보스전용 최상단 초대형 체력게이지 (보스 출현 시에만 화면에 렌더링)
            if (bossSpawned && currentBoss) {
                const barWidth = 400;
                const barX = (CANVAS_WIDTH - barWidth) / 2;
                const barY = 30;
                const bossHpPercent = Math.max(0, currentBoss.hp / currentBoss.maxHp);

                // 어두운 배경바
                ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
                ctx.fillRect(barX, barY, barWidth, 18);
                
                // 불타는 빨간색 체력 충전바
                ctx.fillStyle = '#dc2626';
                ctx.fillRect(barX + 2, barY + 2, (barWidth - 4) * bossHpPercent, 14);

                // 보스 텍스트 레이블
                ctx.fillStyle = '#ffffff';
                ctx.font = '11px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(`${currentBoss.name} (${Math.ceil(currentBoss.hp)} / ${currentBoss.maxHp})`, CANVAS_WIDTH / 2, barY + 9);
            }

            // 7. 플레이어 그리기
            ctx.save();
            const px = player.x - player.recoilX;
            const py = player.y;

            // 플레이어 그림자
            ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
            ctx.beginPath();
            const shadowScale = Math.max(0.3, 1 - (groundY - (py + player.height)) / 250);
            ctx.arc(px + 16, groundY, 15 * shadowScale, 0, Math.PI * 2);
            ctx.fill();

            // 피격 상태 반짝임 효과
            if (player.invincibleTimer > 0 && Math.floor(Date.now() / 80) % 2 === 0) {
                // 숨김
            } else {
                ctx.font = '32px sans-serif';
                ctx.textAlign = 'left';
                ctx.textBaseline = 'bottom';
                ctx.fillText('👦', px, py + player.height);

                // 장착 무기 사격 방향 매칭
                ctx.font = '22px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                
                ctx.save();
                ctx.translate(px, py + 26);
                ctx.scale(-1, 1);
                ctx.fillText('🔫', -4, 0);
                ctx.restore();
            }
            ctx.restore();

            // 8. 투사체 총알 그리기
            bullets.forEach(b => {
                ctx.fillStyle = b.color;
                ctx.beginPath();
                ctx.arc(b.x, b.y, b.size, 0, Math.PI * 2);
                ctx.fill();
                
                // 총구 화염 궤적 이펙트
                ctx.strokeStyle = b.isHigh ? 'rgba(14, 165, 233, 0.35)' : 'rgba(255, 255, 255, 0.28)';
                ctx.lineWidth = b.size - 1;
                ctx.beginPath();
                ctx.moveTo(b.x, b.y);
                ctx.lineTo(b.x + (b.vx * 1.6), b.y);
                ctx.stroke();
            });

            // 9. 입자 파티클 드로잉
            particles.forEach(p => {
                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                ctx.fill();
            });
        }

        // --- 메인 애니메이션 루프 ---

        function loop() {
            update();
            draw();
            requestAnimationFrame(loop);
        }

        // 구동 시작
        resetGame(1);
        loop();

    </script>
</body>
</html>
