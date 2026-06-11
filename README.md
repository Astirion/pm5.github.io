<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Прототип: Пополнение счета</title>
    <style>
        :root {
            --primary: #2563EB; /* Синий финтех */
            --primary-hover: #1D4ED8;
            --success: #10B981; /* Зеленый для успеха и 0 комиссии */
            --bg: #F3F4F6;
            --surface: #FFFFFF;
            --text-primary: #111827;
            --text-secondary: #6B7280;
            --border: #E5E7EB;
            --danger: #EF4444;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
        
        body {
            background-color: #E5E7EB;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        /* Рамка смартфона */
        .phone-frame {
            width: 393px;
            height: 852px;
            background-color: var(--bg);
            border-radius: 40px;
            border: 8px solid #1F2937;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            overflow: hidden;
            position: relative;
            display: flex;
            flex-direction: column;
        }

        /* Статус бар (имитация) */
        .status-bar {
            height: 44px;
            background-color: var(--surface);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 24px;
            font-size: 14px;
            font-weight: 600;
            color: var(--text-primary);
            border-bottom: 1px solid var(--border);
        }

        /* Контейнер экранов */
        .screen {
            flex: 1;
            padding: 24px;
            display: none; /* Скрываем все экраны по умолчанию */
            flex-direction: column;
            animation: fadeIn 0.3s ease-in-out;
        }

        .screen.active {
            display: flex;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Типографика и элементы */
        h1 { font-size: 24px; font-weight: 700; color: var(--text-primary); margin-bottom: 8px; }
        h2 { font-size: 20px; font-weight: 600; color: var(--text-primary); margin-bottom: 16px; }
        p { font-size: 15px; color: var(--text-secondary); line-height: 1.5; }

        .back-btn {
            background: none; border: none; font-size: 16px; color: var(--primary); 
            cursor: pointer; display: flex; align-items: center; gap: 4px; margin-bottom: 16px; padding: 0;
        }

        /* Карточки выбора (Экран 1) */
        .option-card {
            background: var(--surface);
            border: 2px solid var(--border);
            border-radius: 16px;
            padding: 16px;
            margin-bottom: 12px;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .option-card.selected {
            border-color: var(--primary);
            background-color: #EFF6FF;
        }

        .option-icon {
            width: 40px; height: 40px; background: var(--bg); border-radius: 10px;
            display: flex; align-items: center; justify-content: center; font-size: 20px;
        }

        .option-info { flex: 1; }
        .option-title { font-weight: 600; color: var(--text-primary); font-size: 16px; }
        .option-subtitle { font-size: 13px; color: var(--text-secondary); margin-top: 2px; }

        .badges { display: flex; gap: 6px; margin-top: 6px; }
        .badge {
            font-size: 11px; font-weight: 600; padding: 4px 8px; border-radius: 6px;
        }
        .badge-success { background: #D1FAE5; color: #065F46; }
        .badge-neutral { background: #F3F4F6; color: #374151; }

        /* Поля ввода (Экран 2) */
        .amount-input-wrapper {
            background: var(--surface);
            border-radius: 16px;
            padding: 24px;
            text-align: center;
            margin-bottom: 16px;
            border: 1px solid var(--border);
        }

        .amount-input {
            width: 100%; border: none; font-size: 48px; font-weight: 700; text-align: center;
            color: var(--text-primary); outline: none; background: transparent;
        }
        .amount-input::placeholder { color: #D1D5DB; }

        .quick-amounts { display: flex; gap: 8px; margin-bottom: 24px; justify-content: center; }
        .chip {
            background: var(--surface); border: 1px solid var(--border); border-radius: 20px;
            padding: 8px 16px; font-size: 14px; font-weight: 500; color: var(--primary); cursor: pointer;
        }
        .chip:hover { background: #EFF6FF; border-color: var(--primary); }

        .summary-block {
            background: var(--surface); border-radius: 16px; padding: 20px; margin-bottom: 24px;
        }
        .summary-row {
            display: flex; justify-content: space-between; margin-bottom: 12px; font-size: 15px;
        }
        .summary-row:last-child { margin-bottom: 0; padding-top: 12px; border-top: 1px dashed var(--border); }
        .summary-label { color: var(--text-secondary); }
        .summary-value { font-weight: 600; color: var(--text-primary); }
        .summary-value.highlight { font-size: 20px; color: var(--success); font-weight: 700; }

        .security-note {
            display: flex; align-items: center; justify-content: center; gap: 6px;
            font-size: 13px; color: var(--text-secondary); margin-bottom: 24px;
        }

        /* Кнопки */
        .btn {
            width: 100%; padding: 16px; border-radius: 14px; border: none;
            font-size: 16px; font-weight: 600; cursor: pointer; transition: background 0.2s;
            margin-top: auto; /* Прижимает кнопку к низу */
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-hover); }
        .btn-primary:disabled { background: #9CA3AF; cursor: not-allowed; }
        .btn-secondary { background: transparent; color: var(--primary); margin-top: 12px; }

        /* Экран 3: Успех / Загрузка */
        .status-container {
            flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center;
        }
        .success-icon {
            width: 80px; height: 80px; background: #D1FAE5; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 40px; color: var(--success); margin-bottom: 24px;
        }
        .loading-spinner {
            width: 40px; height: 40px; border: 4px solid #E5E7EB; border-top: 4px solid var(--primary);
            border-radius: 50%; animation: spin 1s linear infinite; margin-bottom: 24px;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .hidden { display: none !important; }
    </style>
</head>
<body>

    <div class="phone-frame">
        <!-- Статус бар -->
        <div class="status-bar">
            <span>9:41</span>
            <span>📶 🔋</span>
        </div>

        <!-- ЭКРАН 1: Выбор способа пополнения -->
        <div id="screen-1" class="screen active">
            <h1>Пополнение счета</h1>
            <p style="margin-bottom: 24px;">Выберите удобный способ, чтобы зачислить средства.</p>

            <div class="option-card selected" onclick="selectOption(this)">
                <div class="option-icon">💳</div>
                <div class="option-info">
                    <div class="option-title">Карта •••• 1234</div>
                    <div class="option-subtitle">Visa / MasterCard</div>
                    <div class="badges">
                        <span class="badge badge-success">0 ₽ комиссия</span>
                        <span class="badge badge-success">Мгновенно</span>
                    </div>
                </div>
            </div>

            <div class="option-card" onclick="selectOption(this)">
                <div class="option-icon">⚡</div>
                <div class="option-info">
                    <div class="option-title">СБП (Система быстрых платежей)</div>
                    <div class="option-subtitle">По номеру телефона</div>
                    <div class="badges">
                        <span class="badge badge-success">0 ₽ комиссия</span>
                        <span class="badge badge-success">Мгновенно</span>
                    </div>
                </div>
            </div>

            <div class="option-card" onclick="selectOption(this)">
                <div class="option-icon">➕</div>
                <div class="option-info">
                    <div class="option-title">Новая карта</div>
                    <div class="option-subtitle">Добавить карту другого банка</div>
                </div>
            </div>

            <button class="btn btn-primary" onclick="goToScreen(2)">Продолжить</button>
        </div>

        <!-- ЭКРАН 2: Ввод данных и Резюме -->
        <div id="screen-2" class="screen">
            <button class="back-btn" onclick="goToScreen(1)">← Назад</button>
            <h2>Пополнение с карты •••• 1234</h2>

            <div class="amount-input-wrapper">
                <input type="number" id="amountInput" class="amount-input" value="10000" placeholder="0" oninput="updateSummary()">
                <div style="font-size: 14px; color: var(--text-secondary); margin-top: 8px;">₽</div>
            </div>

            <div class="quick-amounts">
                <div class="chip" onclick="setAmount(1000)">+1 000 ₽</div>
                <div class="chip" onclick="setAmount(5000)">+5 000 ₽</div>
                <div class="chip" onclick="setAmount(10000)">+10 000 ₽</div>
            </div>

            <div class="summary-block">
                <div class="summary-row">
                    <span class="summary-label">Спишется с карты</span>
                    <span class="summary-value" id="debitAmount">10 000 ₽</span>
                </div>
                <div class="summary-row">
                    <span class="summary-label">Комиссия</span>
                    <span class="summary-value" style="color: var(--success);">0 ₽</span>
                </div>
                <div class="summary-row">
                    <span class="summary-label" style="font-weight: 600; color: var(--text-primary);">На счет поступит</span>
                    <span class="summary-value highlight" id="creditAmount">10 000 ₽</span>
                </div>
            </div>

            <div class="security-note">
                🔒 Защищено стандартом PCI DSS. Мы не храним данные вашей карты.
            </div>

            <button class="btn btn-primary" id="payBtn" onclick="processPayment()">Пополнить на 10 000 ₽</button>
        </div>

        <!-- ЭКРАН 3: Статус операции (Загрузка -> Успех) -->
        <div id="screen-3" class="screen">
            <!-- Состояние загрузки -->
            <div id="loading-state" class="status-container">
                <div class="loading-spinner"></div>
                <h2>Обработка платежа</h2>
                <p>Средства списаны, идет зачисление.<br>Это займет несколько секунд.</p>
            </div>

            <!-- Состояние успеха -->
            <div id="success-state" class="status-container hidden">
                <div class="success-icon">✓</div>
                <h2 id="successAmount">10 000 ₽ успешно зачислены</h2>
                <p style="margin-bottom: 32px;">Средства уже доступны на вашем счете и готовы к использованию.</p>
                
                <button class="btn btn-primary" onclick="goToScreen(1)">На главный экран</button>
                <button class="btn btn-secondary">Скачать чек операции</button>
            </div>
        </div>

    </div>

    <script>
        // Навигация между экранами
        function goToScreen(screenNumber) {
            // Скрываем все экраны
            document.querySelectorAll('.screen').forEach(screen => {
                screen.classList.remove('active');
            });
            // Показываем нужный
            document.getElementById(`screen-${screenNumber}`).classList.add('active');
            
            // Сброс состояния 3-го экрана при возврате на 1-й
            if (screenNumber === 1) {
                document.getElementById('loading-state').classList.remove('hidden');
                document.getElementById('success-state').classList.add('hidden');
            }
        }

        // Выбор опции на 1 экране
        function selectOption(element) {
            document.querySelectorAll('.option-card').forEach(card => {
                card.classList.remove('selected');
            });
            element.classList.add('selected');
        }

        // Форматирование числа с пробелами (10000 -> 10 000)
        function formatNumber(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ");
        }

        // Установка суммы из чипсов
        function setAmount(amount) {
            document.getElementById('amountInput').value = amount;
            updateSummary();
        }

        // Обновление итоговой суммы на 2 экране
        function updateSummary() {
            const input = document.getElementById('amountInput');
            let val = parseInt(input.value) || 0;
            
            document.getElementById('debitAmount').innerText = formatNumber(val) + " ₽";
            document.getElementById('creditAmount').innerText = formatNumber(val) + " ₽";
            
            const btn = document.getElementById('payBtn');
            if (val >= 100) {
                btn.disabled = false;
                btn.innerText = `Пополнить на ${formatNumber(val)} ₽`;
            } else {
                btn.disabled = true;
                btn.innerText = `Введите сумму от 100 ₽`;
            }
        }

        // Имитация процесса оплаты
        function processPayment() {
            goToScreen(3);
            const amount = document.getElementById('amountInput').value;
            
            // Имитация задержки сети (2 секунды)
            setTimeout(() => {
                document.getElementById('loading-state').classList.add('hidden');
                document.getElementById('success-state').classList.remove('hidden');
                document.getElementById('successAmount').innerText = `${formatNumber(amount)} ₽ успешно зачислены`;
            }, 2000);
        }

        // Инициализация
        updateSummary();
    </script>
</body>
</html>
