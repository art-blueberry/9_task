<!DOCTYPE html>
<html lang="ru">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Словарные слова — тренажёр ЕГЭ</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        /* ==== ТЕПЛЫЙ ВИНТАЖНЫЙ СТИЛЬ ==== */
        body {
            font-family: 'Georgia', serif;
            background-color: #f5f0e6;
            color: #4a3b32;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 24px 16px;
        }

        .external-toggles {
            display: flex;
            gap: 16px;
            margin-bottom: 24px;
            width: 100%;
            max-width: 640px;
        }

        .ext-btn {
            background: #fdfbf7;
            color: #8e7a6b;
            border: 1px solid #e6ded3;
            border-radius: 4px;
            padding: 8px 24px;
            font-size: 16px;
            font-weight: 700;
            font-family: 'Georgia', serif;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .ext-btn:hover {
            background: #f4efe6;
            border-color: #d4c5b5;
        }

        .ext-btn.active {
            background: #4a3b32;
            color: #fdfbf7;
            border-color: #4a3b32;
            box-shadow: 0 4px 10px rgba(74, 59, 50, 0.2);
        }

        .app {
            width: 100%;
            max-width: 640px;
            background: #fdfbf7;
            border: 1px solid #e6ded3;
            border-radius: 8px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
            position: relative;
        }

        .main-title {
            text-align: center;
            font-size: 26px;
            font-weight: 700;
            margin-bottom: 4px;
            color: #3a2d25;
        }

        .subtitle {
            text-align: center;
            font-size: 15px;
            font-style: italic;
            color: #8e7a6b;
            margin-bottom: 32px;
        }

        .header {
            display: flex;
            justify-content: flex-end;
            margin-bottom: 8px;
        }

        .counter {
            font-size: 14px;
            color: #8e7a6b;
            font-style: italic;
        }

        .progress-bar {
            height: 4px;
            background: #f0ebe1;
            border-radius: 2px;
            margin-bottom: 40px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            width: 0%;
            background: #8e7a6b;
            border-radius: 2px;
            transition: width .3s ease;
        }

        .word-display {
            text-align: center;
            font-size: 48px;
            font-weight: 700;
            letter-spacing: 2px;
            margin-bottom: 16px;
            min-height: 64px;
            color: #3a2d25;
        }

        .word-display .gap {
            display: inline-block;
            min-width: 46px;
            border-bottom: 3px solid #d4c5b5;
            color: #8e7a6b;
            margin: 0 6px;
            transition: color .2s;
        }

        .word-display .gap.correct {
            color: #4a7c59;
            border-color: #4a7c59;
        }

        .word-display .gap.wrong {
            color: #b34a4a;
            border-color: #b34a4a;
        }

        .hint {
            text-align: center;
            color: #a69686;
            font-size: 15px;
            margin-bottom: 36px;
        }

        .options {
            display: flex;
            justify-content: center;
            gap: 24px;
            margin-bottom: 36px;
        }

        .option-btn {
            flex: 0 0 100px;
            height: 76px;
            font-size: 34px;
            font-weight: 700;
            font-family: 'Georgia', serif;
            color: #4a3b32;
            background: #fdfbf7;
            border: 1px solid #d4c5b5;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s;
            user-select: none;
        }

        .option-btn:hover:not(:disabled) {
            background: #f4efe6;
            border-color: #b8a696;
            transform: translateY(-2px);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
        }

        .option-btn:disabled {
            cursor: default;
        }

        .option-btn.correct {
            background: #e8f0e9;
            border-color: #4a7c59;
            color: #4a7c59;
        }

        .option-btn.wrong {
            background: #faeaea;
            border-color: #b34a4a;
            color: #b34a4a;
        }

        .option-btn.dim {
            opacity: .5;
        }

        .message {
            text-align: center;
            min-height: 28px;
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 24px;
        }

        .message.ok {
            color: #4a7c59;
        }

        .message.err {
            color: #b34a4a;
        }

        .controls {
            display: flex;
            justify-content: center;
            gap: 12px;
        }

        .btn {
            padding: 12px 32px;
            font-size: 16px;
            font-weight: 600;
            font-family: 'Georgia', serif;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s;
            border: 1px solid transparent;
        }

        .btn-primary {
            background: #4a3b32;
            color: #fdfbf7;
        }

        .btn-primary:hover:not(:disabled) {
            background: #3a2d25;
            transform: translateY(-1px);
            box-shadow: 0 4px 10px rgba(74, 59, 50, 0.2);
        }

        .btn-primary:disabled {
            background: #e6ded3;
            color: #a69686;
            cursor: default;
        }

        .btn-ghost {
            background: transparent;
            color: #8e7a6b;
            border: 1px solid #d4c5b5;
        }

        .btn-ghost:hover {
            background: #f4efe6;
            color: #4a3b32;
        }

        .final-screen {
            text-align: center;
            padding: 10px 0;
        }

        .final-screen h2 {
            font-size: 26px;
            margin-bottom: 16px;
            color: #3a2d25;
        }

        .score-big {
            font-size: 56px;
            font-weight: 700;
            margin: 16px 0;
            color: #4a7c59;
        }

        .final-controls {
            display: flex;
            flex-direction: column;
            gap: 12px;
            align-items: center;
            margin-top: 24px;
        }

        .wrong-title {
            margin-bottom: 12px;
            color: #8e7a6b;
            font-size: 15px;
            font-weight: 600;
        }

        .wrong-list {
            text-align: left;
            background: #f4efe6;
            border: 1px solid #e6ded3;
            border-radius: 6px;
            padding: 16px 8px 16px 16px;
            margin: 0 auto 24px;
            max-width: 420px;
            max-height: 220px;
            overflow-y: auto;
            font-size: 17px;
            color: #4a3b32;
            line-height: 1.8;
        }

        .wrong-list::-webkit-scrollbar {
            width: 8px;
        }

        .wrong-list::-webkit-scrollbar-track {
            background: transparent;
            margin: 8px 0;
        }

        .wrong-list::-webkit-scrollbar-thumb {
            background: #d4c5b5;
            border-radius: 10px;
        }

        .wrong-list::-webkit-scrollbar-thumb:hover {
            background: #b8a696;
        }

        .wrong-list {
            scrollbar-width: thin;
            scrollbar-color: #d4c5b5 transparent;
        }

        .wrong-list .rw {
            display: flex;
            justify-content: space-between;
            padding: 6px 12px 6px 0;
            border-bottom: 1px solid #e6ded3;
        }

        .wrong-list .rw:last-child {
            border-bottom: none;
        }

        .wrong-letter {
            color: #b34a4a;
            font-weight: 700;
        }

        .hidden {
            display: none !important;
        }

        @media (max-width: 420px) {
            .app {
                padding: 24px 16px;
            }

            .word-display {
                font-size: 36px;
            }

            .option-btn {
                flex: 0 0 80px;
                height: 64px;
                font-size: 28px;
            }

            .external-toggles {
                gap: 10px;
            }

            .ext-btn {
                padding: 8px 16px;
                font-size: 14px;
            }
        }
    </style>
</head>

<body>

    <div class="external-toggles" id="extToggles">
        <button class="ext-btn" data-count="10">10 слов</button>
        <button class="ext-btn active" data-count="20">20 слов</button>
    </div>

    <div class="app">
        <div id="quizScreen">
            <h1 class="main-title">Словарные слова</h1>
            <p class="subtitle">(тренажёр для задания 9)</p>

            <div class="header">
                <div class="counter" id="counter">1 / 20</div>
            </div>

            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>

            <div class="word-display" id="wordDisplay"></div>
            <div class="hint">Выберите пропущенную букву</div>

            <div class="options" id="options"></div>
            <div class="message" id="message"></div>

            <div class="controls">
                <button class="btn btn-primary" id="nextBtn" disabled>Дальше</button>
            </div>
        </div>

        <div id="finalScreen" class="final-screen hidden">
            <h2 id="finalTitle">Тренировка завершена!</h2>
            <div class="score-big" id="finalScore">0 / 20</div>
            <p id="finalComment" class="subtitle"></p>

            <div id="wrongBlock" class="hidden">
                <p class="wrong-title">Слова, где были ошибки:</p>
                <div class="wrong-list" id="wrongList"></div>
            </div>

            <div class="final-controls">
                <button class="btn btn-primary hidden" id="repeatBtn">Повторить слова с ошибками</button>
                <button class="btn btn-ghost" id="restartBtn">Пройти новую сессию</button>
            </div>
        </div>
    </div>

    <script>
        const RAW_WORDS = [
            "абажур", "аббревиатура", "абитуриент", "абонемент", "абориген", "авангард", "авантюра", "адаптация", "адвокат", "адекватный", "адъюнкт", "адъютант", "ажиотаж", "академия", "акварель", "аккомпанировать", "аксессуар", "аксиома", "актуальный", "алеть", "аллея", "альбатрос", "альманах", "алюминий", "амбразура", "амортизатор", "амплитуда", "амплуа", "анахронизм", "анекдот", "аннотация", "аномалия", "антагонизм", "антенна", "антология", "антракт", "аплодисменты", "апогей", "аппетит", "апартаменты", "апелляция", "априори", "арматура", "аромат", "артикуляция", "артиллерия", "асессор", "ассамблея", "ассортимент", "аттестат", "аттракцион", "аффект",
            "багаж", "бадминтон", "базар", "балагур", "баланс", "баллон", "барельеф", "барокко", "баррикада", "бассейн", "бастион", "батальон", "батискаф", "белиберда", "беллетристика", "бестселлер", "бетон", "биатлон", "бильярд", "биссектриса", "бойкот", "бриллиант", "бюллетень",
            "вагон", "вакансия", "вакуум", "вакханалия", "валентность", "ватрушка", "вегетарианский", "велосипед", "веранда", "вереница", "вермишель", "вернисаж", "вестибюль", "ветеран", "ветеринар", "вибрация", "винегрет", "виолончель", "виртуоз", "витрина", "водевиль", "волейбол",
            "габарит", "галерея", "гардероб", "гармония", "гарнизон", "гастроном", "генеалогия", "гигиена", "гипотеза", "горизонт", "горчица", "грейпфрут", "гроссмейстер", "гуманизм", "гуттаперча",
            "дебаты", "дезертир", "декадентство", "декларация", "дельтаплан", "демократия", "демонстрировать", "депутат", "деривация", "десант", "детектив", "дефицит", "диапазон", "дилетант", "дипломат", "директива", "дирижёр", "дискуссия", "диссертация", "дифирамб", "диффузия", "довлеть", "доминанта", "досконально",
            "евангелие",
            "жакет", "жасмин", "желатин", "жокей", "жонглёр", "жужелица", "жюри",
            "забастовка", "запанибрата", "зодиак",
            "игнорировать", "идеал", "идеология", "идиллия", "идиома", "иероглиф", "иждивенец", "иллюзия", "иллюстрация", "импрессионизм", "ингредиент", "инженер", "инициатива", "интеллектуальный", "интеллигентный", "инцидент", "интрига", "ипподром",
            "кавалерия", "кавалькада", "кавычки", "какаду", "какофония", "каламбур", "калейдоскоп", "календарь", "калибр", "каллиграфия", "каморка", "каньон", "карикатура", "карнавал", "карьера", "кассета", "катавасия", "катастрофа", "католик", "кафтан", "коварный", "колдовать", "коллега", "коллекция", "коллизия", "колонна", "комбинация", "комбинезон", "комиссия", "комментарий", "компетентный", "комплимент", "компоновать", "компромат", "компромисс", "компьютер", "комфорт", "конкурент", "консервы", "конституция", "контекст", "конференция", "конфорка", "концепция", "коралл", "коричневый", "корифей", "корректор", "коррозия", "коттедж", "коэффициент", "креветка",
            "лабиринт", "лаконизм", "ламинировать", "ландшафт", "легион", "лейтмотив", "либерал", "либретто", "линолеум",
            "мавзолей", "магнолия", "мажорный", "майонез", "макулатура", "мандарин", "манипуляция", "манифест", "мансарда", "массаж", "медальон", "менталитет", "меридиан", "метафора", "метеорология", "меценат", "миссия", "модернизм", "мотив", "моцион",
            "наваждение", "нарцисс", "новелла", "номинальный", "ностальгия",
            "оазис", "обелиск", "озон", "окаймлять", "оккупация", "оппонент", "оптимист", "оранжерея", "оратор", "оригинальный", "ориентир", "орнамент", "офицер", "ошеломить",
            "павильон", "палеограф", "палисадник", "памфлет", "панорама", "пантомима", "папоротник", "параграф", "парадокс", "парашют", "пародия", "пассажир", "пасквиль", "патронташ", "перила", "период", "периферия", "перпендикуляр", "пессимист", "подростковый", "поколение", "понтон", "поролон", "презентация", "президент", "прерогатива", "престиж", "прецедент", "привередливый", "привилегия", "примитивный", "приоритет", "пропаганда",
            "рафинад", "реабилитация", "реальный", "регалия", "регент", "регистр", "регламент", "режиссёр", "резиденция", "резонёр", "реквием", "реквизит", "рекомендовать", "ремарка", "ремесло", "реминисценция", "репродукция", "реставрировать", "ресурс", "реферат", "рецензия", "ридикюль", "риторический",
            "саванна", "санаторий", "сандалия", "сарафан", "сарказм", "секунда", "семантика", "семинар", "сентиментализм", "сертификат", "силуэт", "симметричный", "симптомы", "симулировать", "синхронный", "сиреневый", "смятение", "стипендия", "стремиться", "суверенитет",
            "такелаж", "тамада", "темперамент", "теория", "терраса", "терцина", "трактат", "трасса", "тренер", "тренировать", "троллейбус",
            "университет", "ураган", "утрамбовать",
            "фабула", "фаворит", "фатальный", "фаэтон", "феерический", "фейерверк", "фельетон", "феминизм", "фестиваль", "фешенебельный", "феномен", "фигура", "филармония", "фонарь", "фонтан", "фразеология",
            "халат", "хаос", "характер", "ходатайство",
            "целлофан", "целлюлоза", "центнер", "цивилизация", "циклон", "цилиндр",
            "человек", "чемпион",
            "шаблон", "шампиньон", "шарада", "шасси", "шедевр", "шеренга", "шоссе",
            "эвкалипт", "эволюция", "эвфемизм", "эгида", "эквивалент", "экземпляр", "экзистенциализм", "эклектизм", "эксперимент", "экспонат", "экстремальный", "элегия", "элемент", "эликсир", "эпатаж", "эскадра", "эстакада"
        ];

        const SIMILAR = {
            "а": ["о"], "о": ["а"],
            "и": ["е", "ы"], "е": ["и"], "ы": ["и"],
            "у": ["ю"], "ю": ["у"],
            "э": ["е"], "ё": ["о"]
        };
        const VOWELS = "аеёиоуыэюя";

        // Точно выверенные границы корней [начало, конец] для каждого слова
        const ROOT_INDICES = {
            "абажур": [0, 6], "аббревиатура": [4, 11], "абитуриент": [0, 9], "абонемент": [0, 9], "абориген": [0, 8],
            "авангард": [0, 8], "авантюра": [0, 8], "адаптация": [0, 7], "адвокат": [0, 6], "адекватный": [0, 7],
            "адъюнкт": [0, 7], "адъютант": [0, 7], "ажиотаж": [0, 7], "академия": [0, 5], "акварель": [0, 7],
            "аккомпанировать": [4, 11], "аксессуар": [0, 9], "аксиома": [0, 6], "актуальный": [0, 6], "алеть": [0, 5],
            "аллея": [0, 5], "альбатрос": [0, 9], "альманах": [0, 8], "алюминий": [0, 7], "амбразура": [0, 9],
            "амортизатор": [0, 9], "амплитуда": [0, 8], "амплуа": [0, 6], "анахронизм": [0, 8], "анекдот": [0, 7],
            "аннотация": [0, 7], "аномалия": [0, 7], "антагонизм": [0, 8], "антенна": [0, 6], "антология": [0, 7],
            "антракт": [0, 7], "аплодисменты": [4, 10], "апогей": [0, 6], "аппетит": [0, 7], "апартаменты": [0, 8],
            "апелляция": [0, 7], "априори": [0, 7], "арматура": [0, 7], "аромат": [0, 6], "артикуляция": [0, 8],
            "артиллерия": [0, 8], "асессор": [0, 7], "ассамблея": [0, 8], "ассортимент": [4, 10], "аттестат": [0, 7],
            "аттракцион": [0, 8], "аффект": [0, 6],
            "багаж": [0, 5], "бадминтон": [0, 9], "базар": [0, 5], "балагур": [0, 7], "баланс": [0, 6],
            "баллон": [0, 6], "барельеф": [0, 8], "барокко": [0, 7], "баррикада": [0, 8], "бассейн": [0, 7],
            "бастион": [0, 7], "батальон": [0, 8], "батискаф": [0, 8], "белиберда": [0, 9], "беллетристика": [0, 12],
            "бестселлер": [0, 10], "бетон": [0, 5], "биатлон": [0, 7], "бильярд": [0, 7], "биссектриса": [0, 10],
            "бойкот": [0, 6], "бриллиант": [0, 9], "бюллетень": [0, 9],
            "вагон": [0, 5], "вакансия": [0, 7], "вакуум": [0, 6], "вакханалия": [0, 9], "валентность": [0, 7],
            "ватрушка": [0, 7], "вегетарианский": [0, 10], "велосипед": [0, 9], "веранда": [0, 7], "вереница": [0, 7],
            "вермишель": [0, 9], "вернисаж": [0, 8], "вестибюль": [0, 9], "ветеран": [0, 7], "ветеринар": [0, 9],
            "вибрация": [0, 7], "винегрет": [0, 8], "виолончель": [0, 10], "виртуоз": [0, 7], "витрина": [0, 7],
            "водевиль": [0, 8], "волейбол": [0, 8],
            "габарит": [0, 7], "галерея": [0, 7], "гардероб": [0, 8], "гармония": [0, 7], "гарнизон": [0, 8],
            "гастроном": [0, 9], "генеалогия": [0, 9], "гигиена": [0, 7], "гипотеза": [0, 7], "горизонт": [0, 8],
            "горчица": [0, 7], "грейпфрут": [0, 9], "гроссмейстер": [0, 12], "гуманизм": [0, 7], "гуттаперча": [0, 10],
            "дебаты": [0, 6], "дезертир": [0, 8], "декадентство": [0, 8], "декларация": [0, 8], "дельтаплан": [0, 9],
            "демократия": [0, 9], "демонстрировать": [0, 10], "депутат": [0, 7], "деривация": [0, 8], "десант": [0, 6],
            "детектив": [0, 8], "дефицит": [0, 7], "диапазон": [0, 8], "дилетант": [0, 8], "дипломат": [0, 8],
            "директива": [0, 9], "дирижёр": [0, 7], "дискуссия": [0, 8], "диссертация": [0, 10], "дифирамб": [0, 8],
            "диффузия": [0, 8], "довлеть": [0, 7], "доминанта": [0, 8], "досконально": [2, 8],
            "евангелие": [0, 9],
            "жакет": [0, 5], "жасмин": [0, 6], "желатин": [0, 7], "жокей": [0, 5], "жонглёр": [0, 7],
            "жужелица": [0, 8], "жюри": [0, 4],
            "забастовка": [3, 8], "запанибрата": [3, 10], "зодиак": [0, 6],
            "игнорировать": [0, 9], "идеал": [0, 5], "идеология": [0, 8], "идиллия": [0, 7], "идиома": [0, 6],
            "иероглиф": [0, 8], "иждивенец": [0, 9], "иллюзия": [0, 7], "иллюстрация": [0, 10], "импрессионизм": [0, 13],
            "ингредиент": [0, 10], "инженер": [0, 7], "инициатива": [0, 9], "интеллектуальный": [0, 12], "интеллигентный": [0, 12],
            "инцидент": [0, 8], "интрига": [0, 7], "ипподром": [0, 8],
            "кавалерия": [0, 9], "кавалькада": [0, 9], "кавычки": [0, 7], "какаду": [0, 6], "какофония": [0, 8],
            "каламбур": [0, 8], "калейдоскоп": [0, 11], "календарь": [0, 9], "калибр": [0, 6], "каллиграфия": [0, 10],
            "каморка": [0, 7], "каньон": [0, 6], "карикатура": [0, 10], "карнавал": [0, 8], "карьера": [0, 7],
            "кассета": [0, 7], "катавасия": [0, 9], "катастрофа": [0, 9], "католик": [0, 7], "кафтан": [0, 6],
            "коварный": [0, 7], "колдовать": [0, 9], "коллега": [0, 7], "коллекция": [0, 8], "коллизия": [0, 8],
            "колонна": [0, 7], "комбинация": [0, 9], "комбинезон": [0, 10], "комиссия": [0, 8], "комментарий": [0, 10],
            "компетентный": [0, 11], "комплимент": [0, 10], "компоновать": [0, 10], "компромат": [0, 9], "компромисс": [0, 10],
            "компьютер": [0, 9], "комфорт": [0, 7], "конкурент": [0, 9], "консервы": [0, 8], "конституция": [0, 10],
            "контекст": [0, 8], "конференция": [0, 10], "конфорка": [0, 8], "концепция": [0, 9], "коралл": [0, 6],
            "коричневый": [0, 9], "корифей": [0, 7], "корректор": [0, 9], "коррозия": [0, 8], "коттедж": [0, 7],
            "коэффициент": [0, 11], "креветка": [0, 8],
            "лабиринт": [0, 8], "лаконизм": [0, 8], "ламинировать": [0, 11], "ландшафт": [0, 8], "легион": [0, 6],
            "лейтмотив": [0, 9], "либерал": [0, 7], "либретто": [0, 8], "линолеум": [0, 8],
            "мавзолей": [0, 8], "магнолия": [0, 8], "мажорный": [0, 7], "майонез": [0, 7], "макулатура": [0, 9],
            "мандарин": [0, 8], "манипуляция": [0, 10], "манифест": [0, 8], "мансарда": [0, 8], "массаж": [0, 6],
            "медальон": [0, 8], "менталитет": [0, 10], "меридиан": [0, 8], "метафора": [0, 8], "метеорология": [0, 12],
            "меценат": [0, 7], "миссия": [0, 6], "модернизм": [0, 9], "мотив": [0, 5], "моцион": [0, 6],
            "наваждение": [3, 8], "нарцисс": [0, 7], "новелла": [0, 7], "номинальный": [0, 9], "ностальгия": [0, 10],
            "оазис": [0, 5], "обелиск": [2, 6], "озон": [0, 4], "окаймлять": [2, 8], "оккупация": [2, 8],
            "оппонент": [2, 8], "оптимист": [2, 8], "оранжерея": [0, 9], "оратор": [0, 6], "оригинальный": [0, 10],
            "ориентир": [0, 8], "орнамент": [0, 8], "офицер": [0, 6], "ошеломить": [2, 8],
            "павильон": [0, 8], "палеограф": [0, 9], "палисадник": [0, 10], "памфлет": [0, 7], "панорама": [0, 8],
            "пантомима": [0, 9], "папоротник": [0, 10], "параграф": [0, 8], "парадокс": [0, 8], "парашют": [0, 7],
            "пародия": [0, 7], "пассажир": [0, 8], "пасквиль": [0, 8], "патронташ": [0, 9], "перила": [0, 6],
            "период": [0, 6], "периферия": [0, 9], "перпендикуляр": [0, 13], "пессимист": [0, 9], "подростковый": [3, 9],
            "поколение": [2, 8], "понтон": [0, 6], "поролон": [0, 7], "презентация": [3, 10], "президент": [3, 9],
            "прерогатива": [3, 10], "престиж": [3, 7], "прецедент": [3, 8], "привередливый": [3, 10], "привилегия": [3, 9],
            "примитивный": [3, 9], "приоритет": [3, 8], "пропаганда": [4, 9],
            "рафинад": [0, 7], "реабилитация": [2, 11], "реальный": [0, 6], "регалия": [0, 7], "регент": [0, 6],
            "регистр": [0, 7], "регламент": [0, 9], "режиссёр": [0, 8], "резиденция": [0, 10], "резонёр": [0, 7],
            "реквием": [0, 8], "реквизит": [0, 8], "рекомендовать": [0, 12], "ремарка": [0, 7], "ремесло": [0, 7],
            "реминисценция": [0, 13], "репродукция": [0, 11], "реставрировать": [0, 13], "ресурс": [0, 6], "реферат": [0, 7],
            "рецензия": [0, 8], "ридикюль": [0, 8], "риторический": [0, 9],
            "саванна": [0, 7], "санаторий": [0, 8], "сандалия": [0, 8], "сарафан": [0, 7], "сарказм": [0, 7],
            "секунда": [0, 7], "семантика": [0, 8], "семинар": [0, 7], "сентиментализм": [0, 14], "сертификат": [0, 10],
            "силуэт": [0, 6], "симметричный": [0, 11], "симптомы": [0, 8], "симулировать": [0, 10], "синхронный": [0, 9],
            "сиреневый": [0, 9], "смятение": [0, 8], "стипендия": [0, 9], "стремиться": [0, 8], "суверенитет": [0, 10],
            "такелаж": [0, 7], "тамада": [0, 6], "темперамент": [0, 10], "теория": [0, 6], "терраса": [0, 7],
            "терцина": [0, 7], "трактат": [0, 7], "трасса": [0, 6], "тренер": [0, 6], "тренировать": [0, 10],
            "троллейбус": [0, 10],
            "университет": [0, 10], "ураган": [0, 6], "утрамбовать": [2, 10],
            "фабула": [0, 6], "фаворит": [0, 7], "фатальный": [0, 8], "фаэтон": [0, 6], "феерический": [0, 10],
            "фейерверк": [0, 9], "фельетон": [0, 8], "феминизм": [0, 8], "фестиваль": [0, 9], "фешенебельный": [0, 12],
            "феномен": [0, 7], "фигура": [0, 6], "филармония": [0, 10], "фонарь": [0, 6], "фонтан": [0, 6],
            "фразеология": [0, 11],
            "халат": [0, 5], "хаос": [0, 4], "характер": [0, 8], "ходатайство": [0, 10],
            "целлофан": [0, 8], "целлюлоза": [0, 9], "центнер": [0, 7], "цивилизация": [0, 10], "циклон": [0, 6],
            "цилиндр": [0, 7],
            "человек": [0, 7], "чемпион": [0, 7],
            "шаблон": [0, 6], "шампиньон": [0, 9], "шарада": [0, 6], "шасси": [0, 5], "шедевр": [0, 6],
            "шеренга": [0, 7], "шоссе": [0, 5],
            "эвкалипт": [0, 8], "эволюция": [0, 8], "эвфемизм": [0, 8], "эгида": [0, 5], "эквивалент": [0, 9],
            "экземпляр": [0, 9], "экзистенциализм": [0, 14], "эклектизм": [0, 9], "эксперимент": [0, 11], "экспонат": [0, 8],
            "экстремальный": [0, 11], "элегия": [0, 6], "элемент": [0, 7], "эликсир": [0, 7], "эпатаж": [0, 6],
            "эскадра": [0, 7], "эстакада": [0, 8]
        };

        const STRESS_DICT = {
            "абажур": "абажУр", "аббревиатура": "аббревиатУра", "абитуриент": "абитуриЕнт", "абонемент": "абонемЕнт", "абориген": "аборигЕн",
            "авангард": "авангАрд", "авантюра": "авантЮра", "адаптация": "адаптАция", "адвокат": "адвокАт", "адекватный": "адеквАтный",
            "ажиотаж": "ажиотАж", "академия": "акадЕмия", "акварель": "акварЕль", "аккомпанировать": "аккомпанИровать",
            "аксессуар": "аксессуАр", "аксиома": "аксиОма", "актуальный": "актуАльный", "алеть": "алЕть", "аллея": "аллЕя",
            "альбатрос": "альбатрОс", "альманах": "альманАх", "алюминий": "алюмИний", "амбразура": "амбразУра", "амортизатор": "амортизАтор",
            "амплитуда": "амплитУда", "амплуа": "амплуА", "анахронизм": "анахронИзм", "анекдот": "анекдОт", "аннотация": "аннотАция",
            "аномалия": "аномАлия", "антагонизм": "антагонИзм", "антенна": "антЕнна", "антология": "антолОгия", "антракт": "антрАкт",
            "аплодисменты": "аплодисмЕнты", "апогей": "апогЕй", "аппетит": "аппетИт", "апартаменты": "апартамЕнты", "апелляция": "апеллЯция",
            "априори": "априОри", "арматура": "арматУра", "аромат": "аромАт", "артикуляция": "артикулЯция", "артиллерия": "артиллЕрия",
            "асессор": "асЕссор", "ассамблея": "ассамблЕя", "ассортимент": "ассортиМЕнт", "аттестат": "аттестАт", "аттракцион": "аттракциОн",
            "аффект": "аффЕкт", "багаж": "багАж", "бадминтон": "бадминтОн", "базар": "базАр", "балагур": "балагУр",
            "баланс": "балАнс", "баллон": "баллОн", "барельеф": "барельЕф", "барокко": "барОкко", "баррикада": "баррикАда",
            "бассейн": "бассЕйн", "бастион": "бастиОн", "батальон": "батальОн", "батискаф": "батискАф", "белиберда": "белибердА",
            "беллетристика": "беллетрИстика", "бестселлер": "бестсЕллер", "бетон": "бетОн", "биатлон": "биатлОн", "бильярд": "бильЯрд",
            "биссектриса": "биссектрИса", "бойкот": "бойкОт", "бриллиант": "бриллиАнт", "бюллетень": "бюллетЕнь"
        };

        function isStressed(word, index) {
            const lowerWord = word.toLowerCase();
            const stressWord = STRESS_DICT[lowerWord];
            if (stressWord) {
                for (let i = 0; i < stressWord.length; i++) {
                    if (stressWord[i] === stressWord[i].toUpperCase() && stressWord[i] !== stressWord[i].toLowerCase()) {
                        return i === index;
                    }
                }
            }
            return false;
        }

        function makeTask(word) {
            const lowerWord = word.toLowerCase();
            let bounds = ROOT_INDICES[lowerWord];
            if (!bounds) bounds = [0, word.length];

            let start = bounds[0];
            let end = bounds[1];

            const rootVowels = [];

            for (let i = start; i < end; i++) {
                if (VOWELS.includes(word[i].toLowerCase())) {
                    if (!isStressed(word, i)) {
                        rootVowels.push(i);
                    }
                }
            }

            let candidates = rootVowels;
            if (candidates.length === 0) {
                for (let i = start; i < end; i++) {
                    if (VOWELS.includes(word[i].toLowerCase())) candidates.push(i);
                }
            }

            if (candidates.length === 0) return null;

            const idx = candidates[Math.floor(Math.random() * candidates.length)];
            const correct = word[idx].toLowerCase();

            let wrongPool = SIMILAR[correct] || ["о", "е", "и", "а"];
            const wrong = wrongPool[Math.floor(Math.random() * wrongPool.length)];
            const opts = Math.random() < 0.5 ? [correct, wrong] : [wrong, correct];

            return { word, gapIndex: idx, correct, wrong, options: opts };
        }

        function buildSession(n) {
            const pool = [...RAW_WORDS];
            for (let i = pool.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [pool[i], pool[j]] = [pool[j], pool[i]];
            }
            const tasks = [];
            for (const w of pool) {
                if (tasks.length >= n) break;
                const t = makeTask(w);
                if (t) tasks.push(t);
            }
            return tasks;
        }

        function buildFromWords(wrongList) {
            const tasks = [];
            for (const item of wrongList) {
                const t = makeTask(item.word);
                if (t) tasks.push(t);
            }
            for (let i = tasks.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [tasks[i], tasks[j]] = [tasks[j], tasks[i]];
            }
            return tasks;
        }

        let sessionSize = 20;
        let tasks = [];
        let current = 0;
        let score = 0;
        let answered = false;
        let wrongWords = [];
        let isRepeatMode = false;

        const $ = id => document.getElementById(id);
        const quizScreen = $("quizScreen");
        const finalScreen = $("finalScreen");
        const wordDisplay = $("wordDisplay");
        const optionsBox = $("options");
        const messageEl = $("message");
        const nextBtn = $("nextBtn");
        const counterEl = $("counter");
        const progressFill = $("progressFill");
        const finalScore = $("finalScore");
        const finalComment = $("finalComment");
        const finalTitle = $("finalTitle");
        const extToggles = $("extToggles");
        const wrongBlock = $("wrongBlock");
        const wrongList = $("wrongList");
        const repeatBtn = $("repeatBtn");
        const restartBtn = $("restartBtn");

        extToggles.addEventListener("click", (e) => {
            const btn = e.target.closest(".ext-btn");
            if (!btn) return;

            const newSize = Number(btn.dataset.count);
            if (newSize === sessionSize) return;

            sessionSize = newSize;
            [...extToggles.children].forEach(b => {
                b.classList.toggle("active", Number(b.dataset.count) === sessionSize);
            });
            startNewSession();
        });

        function renderWord(task, showCorrect) {
            const w = task.word;
            let html = "";
            for (let i = 0; i < w.length; i++) {
                if (i === task.gapIndex) {
                    let cls = "gap";
                    if (showCorrect === true) cls += " correct";
                    if (showCorrect === false) cls += " wrong";
                    html += `<span class="${cls}">${showCorrect === undefined ? "?" : task.correct}</span>`;
                } else {
                    html += w[i];
                }
            }
            wordDisplay.innerHTML = html;
        }

        function renderOptions(task) {
            optionsBox.innerHTML = "";
            task.options.forEach(letter => {
                const btn = document.createElement("button");
                btn.className = "option-btn";
                btn.textContent = letter.toUpperCase();
                btn.dataset.letter = letter;
                btn.addEventListener("click", () => onChoose(letter, btn));
                optionsBox.appendChild(btn);
            });
        }

        function updateProgress() {
            const total = tasks.length;
            counterEl.textContent = `${current + 1} / ${total}`;
            progressFill.style.width = ((current) / total * 100) + "%";
        }

        function showTask() {
            answered = false;
            messageEl.textContent = "";
            messageEl.className = "message";
            nextBtn.disabled = true;
            nextBtn.textContent = current === tasks.length - 1 ? "Завершить" : "Дальше";
            const task = tasks[current];
            renderWord(task);
            renderOptions(task);
            updateProgress();
        }

        function onChoose(letter, btn) {
            if (answered) return;
            answered = true;

            const task = tasks[current];
            const isCorrect = letter === task.correct;

            [...optionsBox.children].forEach(b => {
                b.disabled = true;
                if (b.dataset.letter === task.correct) b.classList.add("correct");
                else if (b === btn && !isCorrect) b.classList.add("wrong");
                else b.classList.add("dim");
            });

            renderWord(task, isCorrect);

            if (isCorrect) {
                score++;
                messageEl.textContent = "Верно!";
                messageEl.className = "message ok";
            } else {
                wrongWords.push({
                    word: task.word,
                    wrongIndex: task.gapIndex,
                    correct: task.correct
                });
                messageEl.textContent = `Ошибка. Правильно: ${task.correct.toUpperCase()}`;
                messageEl.className = "message err";
            }

            nextBtn.disabled = false;
        }

        nextBtn.addEventListener("click", () => {
            current++;
            if (current >= tasks.length) {
                finish();
            } else {
                showTask();
            }
        });

        function finish() {
            progressFill.style.width = "100%";
            quizScreen.classList.add("hidden");
            finalScreen.classList.remove("hidden");

            const total = tasks.length;
            finalScore.textContent = `${score} / ${total}`;

            const uniqueWrongWords = [];
            const seen = new Set();
            for (const item of wrongWords) {
                if (!seen.has(item.word)) {
                    seen.add(item.word);
                    uniqueWrongWords.push(item);
                }
            }
            wrongWords = uniqueWrongWords;

            if (isRepeatMode) {
                finalTitle.textContent = "Повтор завершён!";
                if (wrongWords.length === 0) {
                    finalComment.textContent = "Отлично! Все слова из повтора теперь без ошибок.";
                } else {
                    finalComment.textContent = `Осталось повторить: ${wrongWords.length}`;
                }
            } else {
                finalTitle.textContent = "Тренировка завершена!";
                if (score === total) finalComment.textContent = "Идеально! Вы готовы к заданию 9.";
                else if (score >= total * 0.8) finalComment.textContent = "Отличный результат! Ещё чуть-чуть до идеала.";
                else if (score >= total * 0.6) finalComment.textContent = "Неплохо, но стоит повторить словарные слова.";
                else finalComment.textContent = "Стоит ещё потренироваться.";
            }

            if (wrongWords.length > 0) {
                wrongBlock.classList.remove("hidden");
                wrongList.innerHTML = "";

                wrongWords.forEach(item => {
                    const div = document.createElement("div");
                    div.className = "rw";

                    const w = item.word;
                    const idx = item.wrongIndex;
                    const htmlWord = w.slice(0, idx) + `<span class="wrong-letter">${w[idx]}</span>` + w.slice(idx + 1);

                    div.innerHTML = `<span>${htmlWord}</span>`;
                    wrongList.appendChild(div);
                });

                repeatBtn.classList.remove("hidden");
                repeatBtn.textContent = `Повторить слова с ошибками (${wrongWords.length})`;
            } else {
                wrongBlock.classList.add("hidden");
                repeatBtn.classList.add("hidden");
            }
        }

        function startNewSession() {
            tasks = buildSession(sessionSize);
            current = 0;
            score = 0;
            wrongWords = [];
            isRepeatMode = false;
            finalScreen.classList.add("hidden");
            quizScreen.classList.remove("hidden");
            showTask();
        }

        function startRepeat() {
            tasks = buildFromWords(wrongWords);
            current = 0;
            score = 0;
            wrongWords = [];
            isRepeatMode = true;
            finalScreen.classList.add("hidden");
            quizScreen.classList.remove("hidden");
            showTask();
        }

        repeatBtn.addEventListener("click", startRepeat);
        restartBtn.addEventListener("click", startNewSession);

        startNewSession();
    </script>
</body>

</html>
