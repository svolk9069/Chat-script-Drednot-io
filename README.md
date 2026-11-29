// ==UserScript==
// @name         Drednot Chat Helper
// @namespace    https://drednot.io/
// @version      1.0.0
// @description  Visual chat helper with character counter and compact chat toggles.
// @match        https://drednot.io/*
// @match        https://test.drednot.io/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==

(() => {
    'use strict';

    const KEY = '__drednotChatInputGlow';
    const OVERLAY_ID = 'drednot-chat-input-glow';
    const STYLE_ID = 'drednot-chat-input-glow-style';
    const SETTINGS_ID = 'drednot-chat-settings';
    const SETTINGS_STORAGE_KEY = 'drednot-chat-helper-settings-v1';
    const PALETTES = {
        'blue-violet': {
            label: 'Сине-фиолетовая',
            colors: ['#53d8ff', '#568bff', '#7868ff', '#b16cff'],
            glows: ['rgba(83, 216, 255, .72)', 'rgba(86, 139, 255, .78)', 'rgba(120, 104, 255, .78)', 'rgba(177, 108, 255, .78)']
        },
        'ice-blue': {
            label: 'Ледяная',
            colors: ['#a4f5ff', '#57d7ff', '#4b9dff', '#7778ff'],
            glows: ['rgba(164, 245, 255, .72)', 'rgba(87, 215, 255, .78)', 'rgba(75, 157, 255, .78)', 'rgba(119, 120, 255, .78)']
        },
        'violet': {
            label: 'Фиолетовая',
            colors: ['#8d8bff', '#9c78ff', '#bd74ff', '#e08bff'],
            glows: ['rgba(141, 139, 255, .72)', 'rgba(156, 120, 255, .78)', 'rgba(189, 116, 255, .78)', 'rgba(224, 139, 255, .78)']
        },
        'mint': {
            label: 'Мятная',
            colors: ['#6bffe0', '#49d7d0', '#54b5ff', '#8d8aff'],
            glows: ['rgba(107, 255, 224, .72)', 'rgba(73, 215, 208, .78)', 'rgba(84, 181, 255, .78)', 'rgba(141, 138, 255, .78)']
        },
        'rose': {
            label: 'Розово-синяя',
            colors: ['#ff9fcf', '#df8cff', '#a88bff', '#77b9ff'],
            glows: ['rgba(255, 159, 207, .72)', 'rgba(223, 140, 255, .78)', 'rgba(168, 139, 255, .78)', 'rgba(119, 185, 255, .78)']
        },
        'sunset': {
            label: 'Закатная',
            colors: ['#ffc078', '#ff8b9b', '#d67cff', '#8a8aff'],
            glows: ['rgba(255, 192, 120, .72)', 'rgba(255, 139, 155, .78)', 'rgba(214, 124, 255, .78)', 'rgba(138, 138, 255, .78)']
        }
    };
    const PALETTE_VARIABLES = [1, 2, 3, 4].flatMap(index => [
        '--dch-color-' + index,
        '--dch-glow-' + index
    ]);
    const DEFAULT_SETTINGS = {
        palette: 'blue-violet',
        animations: true,
        menuKey: 'KeyM'
    };

    function loadSettings() {
        let saved;
        try {
            saved = window.localStorage.getItem(SETTINGS_STORAGE_KEY);
        } catch (error) {
            console.error('[Chat Helper] Не удалось прочитать настройки.', error);
            return { ...DEFAULT_SETTINGS };
        }
        if (!saved) return { ...DEFAULT_SETTINGS };

        let parsed;
        try {
            parsed = JSON.parse(saved);
        } catch (error) {
            console.warn('[Chat Helper] Настройки повреждены, используются значения по умолчанию.', error);
            return { ...DEFAULT_SETTINGS };
        }
        if (!parsed || typeof parsed !== 'object') return { ...DEFAULT_SETTINGS };
        return {
            palette: Object.prototype.hasOwnProperty.call(PALETTES, parsed.palette)
                ? parsed.palette
                : DEFAULT_SETTINGS.palette,
            animations: typeof parsed.animations === 'boolean'
                ? parsed.animations
                : DEFAULT_SETTINGS.animations,
            menuKey: typeof parsed.menuKey === 'string' && parsed.menuKey.length > 0 && parsed.menuKey.length <= 32
                ? parsed.menuKey
                : DEFAULT_SETTINGS.menuKey
        };
    }

    function saveSettings(settings) {
        try {
            window.localStorage.setItem(SETTINGS_STORAGE_KEY, JSON.stringify(settings));
        } catch (error) {
            console.error('[Chat Helper] Не удалось сохранить настройки.', error);
        }
    }

    const previous = window[KEY];
    if (previous && typeof previous.stop === 'function') previous.stop();

    const style = document.createElement('style');
    style.id = STYLE_ID;
    style.textContent = `
        @keyframes drednot-chat-glow-rgb {
            0%, 100% { border-color: var(--dch-color-1, #53d8ff); box-shadow: 0 0 7px var(--dch-glow-1, rgba(83, 216, 255, .72)), 0 0 20px var(--dch-glow-1, rgba(83, 216, 255, .3)); }
            25% { border-color: var(--dch-color-2, #568bff); box-shadow: 0 0 8px var(--dch-glow-2, rgba(86, 139, 255, .78)), 0 0 22px var(--dch-glow-2, rgba(86, 139, 255, .34)); }
            50% { border-color: var(--dch-color-3, #7868ff); box-shadow: 0 0 8px var(--dch-glow-3, rgba(120, 104, 255, .78)), 0 0 22px var(--dch-glow-3, rgba(120, 104, 255, .34)); }
            75% { border-color: var(--dch-color-4, #b16cff); box-shadow: 0 0 8px var(--dch-glow-4, rgba(177, 108, 255, .78)), 0 0 22px var(--dch-glow-4, rgba(177, 108, 255, .34)); }
        }
        @keyframes drednot-chat-typing-flare {
            0%, 100% { box-shadow: 0 0 7px var(--dch-glow-1, rgba(83, 216, 255, .65)), 0 0 18px var(--dch-glow-2, rgba(86, 139, 255, .35)); }
            45% { box-shadow: 0 0 12px 2px var(--dch-glow-3, rgba(120, 104, 255, .82)), 0 0 26px var(--dch-glow-4, rgba(177, 108, 255, .55)); }
        }
        @keyframes drednot-chat-palette-enter {
            0% { opacity: 0; transform: scale(.94); }
            70% { opacity: 1; transform: scale(1.015); }
            100% { opacity: 1; transform: scale(1); }
        }
        @keyframes drednot-chat-input-pulse {
            0%, 100% { text-shadow: 0 0 4px var(--dch-glow-1, rgba(83, 216, 255, .42)); }
            45% { text-shadow: 0 0 10px var(--dch-glow-4, rgba(177, 108, 255, .72)); }
        }
        @keyframes drednot-chat-text-palette {
            0%, 100% { color: var(--dch-color-1, #8deaff); text-shadow: 0 0 4px var(--dch-glow-1, rgba(83, 216, 255, .42)); }
            25% { color: var(--dch-color-2, #9abaff); text-shadow: 0 0 4px var(--dch-glow-2, rgba(86, 139, 255, .45)); }
            50% { color: var(--dch-color-3, #b2aaff); text-shadow: 0 0 4px var(--dch-glow-3, rgba(120, 104, 255, .45)); }
            75% { color: var(--dch-color-4, #d3a8ff); text-shadow: 0 0 4px var(--dch-glow-4, rgba(177, 108, 255, .45)); }
        }
        @keyframes drednot-chat-counter-bump {
            0% { transform: scale(1); }
            45% { transform: scale(1.12); }
            100% { transform: scale(1); }
        }
        #${OVERLAY_ID} {
            position: fixed;
            box-sizing: border-box;
            border: 2px solid transparent;
            border-radius: 7px;
            background: transparent !important;
            background-image: none !important;
            display: none;
            pointer-events: none;
            z-index: 2147483647;
        }
        #${OVERLAY_ID}.dch-active {
            display: block;
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite;
        }
        #${OVERLAY_ID}.dch-typing {
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite, drednot-chat-typing-flare .32s ease-out;
        }
        #${OVERLAY_ID}.dch-opening {
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite, drednot-chat-palette-enter .48s cubic-bezier(.16, 1, .3, 1);
        }
        #chat-input {
            padding-right: 58px !important;
        }
        #chat-input.dch-active {
            animation: drednot-chat-text-palette 5.2s ease-in-out infinite;
            caret-color: #ffffff;
        }
        #chat-input.dch-active.dch-typing {
            animation: drednot-chat-text-palette 5.2s ease-in-out infinite, drednot-chat-input-pulse .32s ease-out;
        }
        #chat-input::placeholder {
            animation: none !important;
            color: rgba(215, 232, 244, .62);
            text-shadow: none;
        }
        .dch-toggle-track {
            position: relative !important;
            display: inline-block !important;
            box-sizing: border-box !important;
            width: 26px !important;
            height: 14px !important;
            margin: 0 5px 0 -31px !important;
            padding: 0 !important;
            vertical-align: middle !important;
            border: 1px solid rgba(133, 170, 197, .55) !important;
            border-radius: 999px !important;
            background: linear-gradient(135deg, #1a2639, #27364d) !important;
            box-shadow: inset 0 1px 3px rgba(0, 0, 0, .6) !important;
            pointer-events: none !important;
            transition: background .18s ease, border-color .18s ease, box-shadow .18s ease !important;
        }
        .dch-toggle-track::after {
            content: "";
            position: absolute;
            left: 2px;
            top: 2px;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #d7e8f4;
            box-shadow: 0 1px 3px rgba(0, 0, 0, .55);
            transition: transform .18s cubic-bezier(.2,.8,.2,1), background .18s ease, box-shadow .18s ease;
        }
        .dch-toggle-track.dch-toggle-on {
            border-color: var(--dch-color-3, #8475ff) !important;
            background: linear-gradient(110deg, var(--dch-color-1, #165c92), var(--dch-color-3, #4b55b9), var(--dch-color-4, #7955bd)) !important;
            box-shadow: 0 0 7px var(--dch-glow-2, rgba(86, 139, 255, .36)), inset 0 0 4px rgba(255, 255, 255, .12) !important;
        }
        .dch-toggle-track.dch-toggle-on::after {
            transform: translateX(12px);
            background: #fff;
            box-shadow: 0 0 6px var(--dch-glow-3, rgba(143, 133, 255, .8));
        }
        #opt_chat_messages:focus-visible + .dch-toggle-track,
        #opt_chat_bubbles:focus-visible + .dch-toggle-track {
            outline: 2px solid var(--dch-color-3, rgba(143, 133, 255, .78));
            outline-offset: 2px;
        }
        #${OVERLAY_ID}-counter {
            position: fixed;
            display: flex;
            align-items: center;
            justify-content: center;
            box-sizing: border-box;
            width: 48px;
            height: 18px;
            border: 1px solid var(--dch-color-1, rgba(0, 238, 255, .58));
            border-radius: 999px;
            background: rgba(11, 16, 32, .82);
            color: var(--dch-color-1, #bafaff);
            font: 600 10px/1 Consolas, monospace;
            letter-spacing: -.03em;
            pointer-events: none;
            z-index: 2147483647;
            transition: color .12s ease, border-color .12s ease, box-shadow .12s ease;
        }
        #${OVERLAY_ID}-counter.dch-active {
            box-shadow: 0 0 7px var(--dch-glow-2, rgba(86, 139, 255, .45)), 0 0 16px var(--dch-glow-3, rgba(120, 104, 255, .28));
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite;
        }
        #${OVERLAY_ID}-counter.dch-count-bump {
            animation: drednot-chat-counter-bump .2s ease-out;
        }
        #${OVERLAY_ID}-counter.dch-active.dch-count-bump {
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite, drednot-chat-counter-bump .2s ease-out;
        }
        #${OVERLAY_ID}-counter.dch-active.dch-opening {
            animation: drednot-chat-glow-rgb 5.2s ease-in-out infinite, drednot-chat-palette-enter .48s cubic-bezier(.16, 1, .3, 1);
        }
        #${SETTINGS_ID}[hidden] {
            display: none !important;
        }
        #${SETTINGS_ID} {
            position: fixed;
            left: 50%;
            top: 50%;
            z-index: 2147483647;
            box-sizing: border-box;
            width: min(440px, calc(100vw - 24px));
            max-height: min(560px, 82vh);
            overflow: hidden;
            border: 1px solid rgba(135, 160, 220, .45);
            border-radius: 12px;
            background: linear-gradient(145deg, rgba(20, 27, 45, .98), rgba(31, 35, 62, .98));
            color: #eef2ff;
            box-shadow: 0 18px 60px rgba(0, 0, 0, .55), 0 0 24px rgba(110, 110, 255, .16);
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transform: translate(-50%, -47%) scale(.97);
            transition: opacity .2s ease, transform .24s cubic-bezier(.2,.8,.2,1), visibility 0s linear .24s;
            font: 14px/1.45 system-ui, sans-serif;
        }
        #${SETTINGS_ID}.dch-settings-open {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
            transform: translate(-50%, -50%) scale(1);
            transition-delay: 0s;
        }
        #${SETTINGS_ID} * {
            box-sizing: border-box;
        }
        .dch-settings-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            padding: 14px 16px;
            border-bottom: 1px solid rgba(150, 165, 210, .18);
            background: rgba(255, 255, 255, .035);
            cursor: grab;
            user-select: none;
            touch-action: none;
        }
        .dch-settings-header:active {
            cursor: grabbing;
        }
        .dch-settings-title {
            margin: 0;
            font-size: 15px;
            font-weight: 700;
        }
        .dch-settings-subtitle {
            display: block;
            margin-top: 2px;
            color: #aab4d4;
            font-size: 11px;
            font-weight: 400;
        }
        .dch-settings-close {
            flex: 0 0 auto;
            width: 30px;
            height: 30px;
            border: 1px solid rgba(180, 190, 225, .22);
            border-radius: 8px;
            background: rgba(255, 255, 255, .06);
            color: #edf0ff;
            font-size: 18px;
            cursor: pointer;
        }
        .dch-settings-close:hover,
        .dch-settings-button:hover {
            background: rgba(145, 130, 255, .2);
            border-color: rgba(170, 155, 255, .65);
        }
        .dch-settings-tabs {
            display: flex;
            gap: 6px;
            padding: 10px 14px 0;
        }
        .dch-settings-tab {
            padding: 8px 12px;
            border: 1px solid transparent;
            border-radius: 8px 8px 0 0;
            background: transparent;
            color: #aeb8d8;
            font: inherit;
            cursor: pointer;
        }
        .dch-settings-tab[aria-selected="true"] {
            border-color: rgba(150, 160, 220, .22);
            border-bottom-color: transparent;
            background: rgba(130, 130, 255, .12);
            color: #fff;
        }
        .dch-settings-content {
            max-height: min(440px, calc(82vh - 112px));
            overflow-y: auto;
            padding: 16px;
        }
        .dch-settings-page[hidden] {
            display: none !important;
        }
        .dch-settings-field + .dch-settings-field {
            margin-top: 20px;
        }
        .dch-settings-label {
            display: block;
            margin-bottom: 7px;
            color: #f0f2ff;
            font-weight: 600;
        }
        .dch-settings-help {
            margin: 5px 0 0;
            color: #9da8c8;
            font-size: 12px;
        }
        .dch-settings-select {
            width: 100%;
            padding: 9px 10px;
            border: 1px solid rgba(160, 170, 220, .32);
            border-radius: 8px;
            outline: none;
            background: #202640;
            color: #fff;
            font: inherit;
        }
        .dch-palette-preview {
            display: flex;
            gap: 7px;
            margin-top: 10px;
        }
        .dch-palette-preview span {
            flex: 1;
            height: 8px;
            border-radius: 999px;
            box-shadow: 0 0 8px currentColor;
        }
        .dch-settings-switch-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            padding: 12px;
            border: 1px solid rgba(150, 160, 220, .18);
            border-radius: 9px;
            background: rgba(255, 255, 255, .035);
        }
        .dch-settings-switch-row input {
            width: 18px;
            height: 18px;
            accent-color: #8d7aff;
        }
        .dch-settings-button {
            padding: 8px 12px;
            border: 1px solid rgba(160, 170, 220, .32);
            border-radius: 8px;
            background: rgba(255, 255, 255, .06);
            color: #fff;
            font: inherit;
            cursor: pointer;
        }
        .dch-keybind-current {
            display: inline-block;
            min-width: 42px;
            padding: 4px 8px;
            border: 1px solid rgba(160, 170, 220, .3);
            border-radius: 6px;
            background: rgba(10, 14, 28, .5);
            color: #d7ceff;
            text-align: center;
        }
        html.dch-no-animations #${OVERLAY_ID},
        html.dch-no-animations #${OVERLAY_ID}-counter,
        html.dch-no-animations #chat-input,
        html.dch-no-animations #${SETTINGS_ID},
        html.dch-no-animations #${SETTINGS_ID} * {
            animation: none !important;
            transition: none !important;
        }
        html.dch-no-animations #${OVERLAY_ID}.dch-active {
            border-color: var(--dch-color-2, #568bff);
            box-shadow: 0 0 8px var(--dch-glow-2, rgba(86, 139, 255, .45));
        }
        html.dch-no-animations #${OVERLAY_ID}-counter.dch-active {
            border-color: var(--dch-color-2, #568bff);
        }
        html.dch-no-animations #chat-input.dch-active {
            color: var(--dch-color-3, #7868ff);
        }
    `;

    const overlay = document.createElement('div');
    overlay.id = OVERLAY_ID;
    overlay.setAttribute('aria-hidden', 'true');
    const counter = document.createElement('div');
    counter.id = OVERLAY_ID + '-counter';
    counter.setAttribute('aria-hidden', 'true');
    counter.addEventListener('animationend', event => {
        if (event.animationName === 'drednot-chat-counter-bump') {
            counter.classList.remove('dch-count-bump');
        }
    });
    const settingsPanel = document.createElement('section');
    settingsPanel.id = SETTINGS_ID;
    settingsPanel.hidden = true;
    settingsPanel.setAttribute('role', 'dialog');
    settingsPanel.setAttribute('aria-label', 'Настройки помощника чата');
    settingsPanel.innerHTML = `
        <header class="dch-settings-header">
            <div>
                <h2 class="dch-settings-title">Настройки чата</h2>
                <span class="dch-settings-subtitle">Открыть или закрыть: <b class="dch-keybind-current" data-current-key></b></span>
            </div>
            <button type="button" class="dch-settings-close" aria-label="Закрыть настройки">×</button>
        </header>
        <nav class="dch-settings-tabs" aria-label="Разделы настроек">
            <button type="button" class="dch-settings-tab" data-tab="main" aria-selected="true">Главная</button>
            <button type="button" class="dch-settings-tab" data-tab="keybinds" aria-selected="false">Кейбинды</button>
        </nav>
        <div class="dch-settings-content">
            <div class="dch-settings-page" data-page="main">
                <div class="dch-settings-field">
                    <label class="dch-settings-label" for="dch-palette-select">Цвет подсветки</label>
                    <select class="dch-settings-select" id="dch-palette-select"></select>
                    <div class="dch-palette-preview" aria-hidden="true"></div>
                    <p class="dch-settings-help">Выбери плавную цветовую схему рамки и текста.</p>
                </div>
                <div class="dch-settings-field dch-settings-switch-row">
                    <div>
                        <label class="dch-settings-label" for="dch-animations-enabled">Анимация подсветки</label>
                        <p class="dch-settings-help">Отключи, если нужна неподвижная подсветка.</p>
                    </div>
                    <input type="checkbox" id="dch-animations-enabled">
                </div>
            </div>
            <div class="dch-settings-page" data-page="keybinds" hidden>
                <div class="dch-settings-field">
                    <span class="dch-settings-label">Открыть / закрыть настройки</span>
                    <button type="button" class="dch-settings-button" data-assign-key>Назначить клавишу</button>
                    <p class="dch-settings-help">Во время ввода в чат и другие текстовые поля горячая клавиша игнорируется.</p>
                </div>
            </div>
        </div>
    `;

    const state = {
        frameId: 0,
        stopped: false,
        typingTimer: 0,
        inputVisible: false,
        input: null,
        chat: null,
        chatOpen: null,
        chatAnimation: null,
        chatStyleSnapshot: null,
        chatObserver: null,
        settings: loadSettings(),
        settingsOpen: false,
        capturingKey: false,
        dragging: null,
        rootHadNoAnimationsClass: document.documentElement.classList.contains('dch-no-animations'),
        rootStyleSnapshot: PALETTE_VARIABLES.map(property => [
            property,
            document.documentElement.style.getPropertyValue(property),
            document.documentElement.style.getPropertyPriority(property)
        ]),
        toggleStyleSnapshots: new Map(),
        toggleTracks: new Map()
    };

    function styleChatToggle(toggle) {
        if (!toggle || !toggle.isConnected) return;
        const properties = [
            'opacity', 'position', 'z-index', 'box-sizing', 'width', 'min-width',
            'height', 'margin', 'padding', 'vertical-align', 'cursor'
        ];
        if (!state.toggleStyleSnapshots.has(toggle)) {
            state.toggleStyleSnapshots.set(toggle, properties.map(property => [
                property,
                toggle.style.getPropertyValue(property),
                toggle.style.getPropertyPriority(property)
            ]));
        }

        const values = {
            'opacity': '0',
            'position': 'relative',
            'z-index': '2',
            'box-sizing': 'border-box',
            'width': '26px',
            'min-width': '26px',
            'height': '14px',
            'margin': '0 5px 0 0',
            'padding': '0',
            'vertical-align': 'middle',
            'cursor': 'pointer'
        };
        for (const property of properties) {
            toggle.style.setProperty(property, values[property], 'important');
        }

        let track = state.toggleTracks.get(toggle);
        if (!track || !track.isConnected) {
            track = document.createElement('span');
            track.className = 'dch-toggle-track';
            track.setAttribute('aria-hidden', 'true');
            toggle.insertAdjacentElement('afterend', track);
            state.toggleTracks.set(toggle, track);
        }
        track.classList.toggle('dch-toggle-on', toggle.checked);
    }

    function styleChatToggles() {
        styleChatToggle(document.getElementById('opt_chat_messages'));
        styleChatToggle(document.getElementById('opt_chat_bubbles'));
    }

    function applySettings() {
        const palette = PALETTES[state.settings.palette] || PALETTES[DEFAULT_SETTINGS.palette];
        const root = document.documentElement;
        palette.colors.forEach((color, index) => {
            root.style.setProperty('--dch-color-' + (index + 1), color);
            root.style.setProperty('--dch-glow-' + (index + 1), palette.glows[index]);
        });
        root.classList.toggle('dch-no-animations', !state.settings.animations);

        const select = settingsPanel.querySelector('#dch-palette-select');
        const animations = settingsPanel.querySelector('#dch-animations-enabled');
        if (select) select.value = state.settings.palette;
        if (animations) animations.checked = state.settings.animations;

        const preview = settingsPanel.querySelector('.dch-palette-preview');
        if (preview) {
            preview.replaceChildren();
            palette.colors.forEach(color => {
                const swatch = document.createElement('span');
                swatch.style.background = color;
                swatch.style.color = color;
                preview.appendChild(swatch);
            });
        }

        const keyLabel = formatKey(state.settings.menuKey);
        settingsPanel.querySelectorAll('[data-current-key]').forEach(element => {
            element.textContent = keyLabel;
        });
    }

    function formatKey(code) {
        if (/^Key[A-Z]$/.test(code)) return code.slice(3);
        if (/^Digit[0-9]$/.test(code)) return code.slice(5);
        if (code === 'Space') return 'Пробел';
        return code;
    }

    function setSettingsTab(tabName) {
        settingsPanel.querySelectorAll('[data-tab]').forEach(button => {
            button.setAttribute('aria-selected', String(button.dataset.tab === tabName));
        });
        settingsPanel.querySelectorAll('[data-page]').forEach(page => {
            page.hidden = page.dataset.page !== tabName;
        });
    }

    function setSettingsOpen(open) {
        if (state.settingsOpen === open) return;
        state.settingsOpen = open;
        state.dragging = null;
        if (open) {
            settingsPanel.hidden = false;
            window.requestAnimationFrame(() => {
                if (state.settingsOpen) settingsPanel.classList.add('dch-settings-open');
            });
        } else {
            state.capturingKey = false;
            settingsPanel.querySelector('[data-assign-key]').textContent = 'Назначить клавишу';
            settingsPanel.classList.remove('dch-settings-open');
            window.setTimeout(() => {
                if (!state.settingsOpen) settingsPanel.hidden = true;
            }, 240);
        }
    }

    function isEditableTarget(target) {
        if (!(target instanceof Element)) return false;
        if (!target.isConnected) return false;
        const computed = getComputedStyle(target);
        if (computed.display === 'none' || computed.visibility === 'hidden' || computed.opacity === '0') return false;
        return target.matches('input, textarea, select, [role="textbox"], [contenteditable]:not([contenteditable="false"])') ||
            target.isContentEditable;
    }

    function onSettingsHotkey(event) {
        if (state.capturingKey) {
            if (event.code === 'Escape') {
                state.capturingKey = false;
                settingsPanel.querySelector('[data-assign-key]').textContent = 'Назначить клавишу';
                event.preventDefault();
                event.stopPropagation();
                return;
            }
            if (event.code.startsWith('Shift') || event.code.startsWith('Control') ||
                event.code.startsWith('Alt') || event.code.startsWith('Meta') ||
                event.code === 'Unidentified') return;

            state.settings.menuKey = event.code;
            state.capturingKey = false;
            saveSettings(state.settings);
            applySettings();
            settingsPanel.querySelector('[data-assign-key]').textContent = 'Назначить клавишу';
            event.preventDefault();
            event.stopPropagation();
            return;
        }

        if (event.defaultPrevented || event.repeat || event.ctrlKey || event.altKey || event.metaKey) return;
        if (state.settingsOpen && event.code === 'Escape') {
            setSettingsOpen(false);
            event.preventDefault();
            event.stopPropagation();
            return;
        }
        if (isEditableTarget(event.target) || isEditableTarget(document.activeElement)) return;
        if (event.code !== state.settings.menuKey) return;

        event.preventDefault();
        event.stopPropagation();
        setSettingsOpen(!state.settingsOpen);
    }

    function setupSettings() {
        const select = settingsPanel.querySelector('#dch-palette-select');
        for (const [paletteId, palette] of Object.entries(PALETTES)) {
            const option = document.createElement('option');
            option.value = paletteId;
            option.textContent = palette.label;
            select.appendChild(option);
        }
        applySettings();

        settingsPanel.querySelectorAll('[data-tab]').forEach(button => {
            button.addEventListener('click', () => setSettingsTab(button.dataset.tab));
        });
        settingsPanel.querySelector('.dch-settings-close').addEventListener('click', () => {
            setSettingsOpen(false);
        });
        settingsPanel.querySelector('[data-assign-key]').addEventListener('click', event => {
            state.capturingKey = true;
            event.currentTarget.textContent = 'Нажми клавишу… (Esc — отмена)';
            event.currentTarget.focus();
        });
        select.addEventListener('change', () => {
            state.settings.palette = select.value;
            saveSettings(state.settings);
            applySettings();
        });
        settingsPanel.querySelector('#dch-animations-enabled').addEventListener('change', event => {
            state.settings.animations = event.currentTarget.checked;
            saveSettings(state.settings);
            applySettings();
            if (!state.settings.animations && state.chatAnimation) {
                state.chatAnimation.cancel();
                state.chatAnimation = null;
                restoreChatInlineStyles(state.chat);
            }
        });

        const header = settingsPanel.querySelector('.dch-settings-header');
        header.addEventListener('pointerdown', event => {
            if (event.button !== 0 || (event.target instanceof Element && event.target.closest('button'))) return;
            const rect = settingsPanel.getBoundingClientRect();
            settingsPanel.style.left = rect.left + 'px';
            settingsPanel.style.top = rect.top + 'px';
            settingsPanel.style.transform = 'scale(1)';
            state.dragging = {
                pointerId: event.pointerId,
                offsetX: event.clientX - rect.left,
                offsetY: event.clientY - rect.top,
                width: rect.width,
                height: rect.height
            };
            header.setPointerCapture(event.pointerId);
            event.preventDefault();
        });
        header.addEventListener('pointermove', event => {
            if (!state.dragging || state.dragging.pointerId !== event.pointerId) return;
            const maxLeft = Math.max(8, window.innerWidth - state.dragging.width - 8);
            const maxTop = Math.max(8, window.innerHeight - state.dragging.height - 8);
            const left = Math.min(maxLeft, Math.max(8, event.clientX - state.dragging.offsetX));
            const top = Math.min(maxTop, Math.max(8, event.clientY - state.dragging.offsetY));
            settingsPanel.style.left = left + 'px';
            settingsPanel.style.top = top + 'px';
        });
        const stopDragging = event => {
            if (state.dragging && state.dragging.pointerId === event.pointerId) state.dragging = null;
        };
        header.addEventListener('pointerup', stopDragging);
        header.addEventListener('pointercancel', stopDragging);
        header.addEventListener('lostpointercapture', () => {
            state.dragging = null;
        });
    }

    function restoreChatToggleStyles() {
        for (const track of state.toggleTracks.values()) track.remove();
        state.toggleTracks.clear();
        for (const [toggle, snapshot] of state.toggleStyleSnapshots) {
            for (const [property, value, priority] of snapshot) {
                if (value) toggle.style.setProperty(property, value, priority);
                else toggle.style.removeProperty(property);
            }
        }
        state.toggleStyleSnapshots.clear();
    }

    function restoreChatInlineStyles(chat) {
        const snapshot = state.chatStyleSnapshot;
        if (!snapshot || snapshot.element !== chat) return;
        for (const [property, value, priority] of snapshot.values) {
            if (value) chat.style.setProperty(property, value, priority);
            else chat.style.removeProperty(property);
        }
        state.chatStyleSnapshot = null;
    }

    function animateChat(chat, opening) {
        if (state.chatAnimation) {
            state.chatAnimation.cancel();
            state.chatAnimation = null;
        }

        restoreChatInlineStyles(chat);
        if (!state.settings.animations) return;

        if (!opening) {
            const computed = getComputedStyle(chat);
            state.chatStyleSnapshot = {
                element: chat,
                values: ['display', 'visibility', 'pointer-events'].map(property => [
                    property,
                    chat.style.getPropertyValue(property),
                    chat.style.getPropertyPriority(property)
                ])
            };
            if (computed.display === 'none') chat.style.setProperty('display', 'block', 'important');
            if (computed.visibility === 'hidden') chat.style.setProperty('visibility', 'visible', 'important');
            chat.style.setProperty('pointer-events', 'none', 'important');
        }

        const animation = chat.animate(
            opening
                ? [
                    { opacity: 0, transform: 'translateY(12px) scale(.97)', filter: 'blur(3px)' },
                    { opacity: 1, transform: 'translateY(0) scale(1)', filter: 'blur(0)' }
                ]
                : [
                    { opacity: 1, transform: 'translateY(0) scale(1)', filter: 'blur(0)' },
                    { opacity: 0, transform: 'translateY(10px) scale(.97)', filter: 'blur(2px)' }
                ],
            { duration: opening ? 420 : 240, easing: opening ? 'cubic-bezier(.16,1,.3,1)' : 'cubic-bezier(.4,0,.2,1)', fill: 'both' }
        );
        state.chatAnimation = animation;
        animation.onfinish = () => {
            if (state.chatAnimation !== animation) return;
            animation.cancel();
            state.chatAnimation = null;
            if (!opening) restoreChatInlineStyles(chat);
        };
    }

    function syncChatAnimation() {
        const chat = document.getElementById('chat');
        if (!chat) return;
        const opening = !chat.classList.contains('closed');
        if (chat !== state.chat) {
            if (state.chatAnimation) state.chatAnimation.cancel();
            restoreChatInlineStyles(state.chat);
            state.chat = chat;
            state.chatOpen = opening;
            if (opening) animateChat(chat, true);
            return;
        }
        if (state.chatOpen === opening) return;
        state.chatOpen = opening;
        animateChat(chat, opening);
    }

    function updateCounter(input) {
        const count = input && typeof input.value === 'string' ? input.value.length : 0;
        const limit = 300;
        const text = count + '/' + limit;
        if (counter.textContent !== text) {
            counter.textContent = text;
            counter.style.color = count >= limit ? '#ff8b9b' : count >= limit * 0.9 ? '#ffd27a' : '';
            counter.style.borderColor = count >= limit ? 'rgba(255, 90, 120, .8)' :
                count >= limit * 0.9 ? 'rgba(255, 190, 80, .75)' : '';
        }
        const title = 'Символов в сообщении';
        if (counter.title !== title) counter.title = title;
    }

    function animateCounter() {
        counter.classList.remove('dch-count-bump');
        void counter.offsetWidth;
        counter.classList.add('dch-count-bump');
    }

    function animateInput(input, typing) {
        overlay.classList.add('dch-active');
        counter.classList.add('dch-active');
        input.classList.add('dch-active');
        overlay.classList.remove('dch-typing', 'dch-opening');
        counter.classList.remove('dch-opening');
        input.classList.remove('dch-typing', 'dch-opening');
        void overlay.offsetWidth;
        overlay.classList.add(typing ? 'dch-typing' : 'dch-opening');
        counter.classList.toggle('dch-opening', !typing);
        if (typing) input.classList.add('dch-typing');
        else input.classList.add('dch-opening');
        window.clearTimeout(state.typingTimer);
        state.typingTimer = 0;
        if (typing) {
            state.typingTimer = window.setTimeout(() => {
                overlay.classList.remove('dch-typing');
                input.classList.remove('dch-typing');
                state.typingTimer = 0;
            }, 320);
        }
    }

    function deactivatePalette() {
        window.clearTimeout(state.typingTimer);
        state.typingTimer = 0;
        overlay.classList.remove('dch-active', 'dch-typing', 'dch-opening');
        counter.classList.remove('dch-active', 'dch-opening');
        if (state.input) state.input.classList.remove('dch-active', 'dch-typing', 'dch-opening');
        state.input = null;
        state.inputVisible = false;
    }

    function onChatInput(event) {
        const input = event.target;
        if (input && input.id === 'chat-input') {
            updateCounter(input);
            animateCounter();
            animateInput(input, true);
        } else if (input && (input.id === 'opt_chat_messages' || input.id === 'opt_chat_bubbles')) {
            styleChatToggle(input);
        }
    }

    function updatePosition() {
        const input = document.getElementById('chat-input');
        const chat = document.getElementById('chat');
        if (!input || !input.isConnected || !document.body || (chat && chat.classList.contains('closed'))) {
            deactivatePalette();
            overlay.style.display = 'none';
            counter.style.display = 'none';
            return;
        }

        const rect = input.getBoundingClientRect();
        if (rect.width < 2 || rect.height < 2 || getComputedStyle(input).visibility === 'hidden') {
            deactivatePalette();
            overlay.style.display = 'none';
            counter.style.display = 'none';
            return;
        }

        if (state.input !== input) deactivatePalette();
        if (!state.inputVisible) {
            state.input = input;
            state.inputVisible = true;
            animateInput(input, false);
        }
        overlay.style.display = overlay.classList.contains('dch-active') ? 'block' : 'none';
        overlay.style.left = (rect.left - 2) + 'px';
        overlay.style.top = (rect.top - 2) + 'px';
        overlay.style.width = (rect.width + 4) + 'px';
        overlay.style.height = (rect.height + 4) + 'px';
        counter.style.display = 'flex';
        counter.style.left = (rect.right - 55) + 'px';
        counter.style.top = (rect.top + (rect.height - 18) / 2) + 'px';
        updateCounter(input);
    }

    function update() {
        syncChatAnimation();
        updatePosition();
    }

    function frame() {
        if (state.stopped) return;
        updatePosition();
        state.frameId = window.requestAnimationFrame(frame);
    }

    function stop() {
        if (state.stopped) return;
        state.stopped = true;
        window.cancelAnimationFrame(state.frameId);
        deactivatePalette();
        document.removeEventListener('keydown', onSettingsHotkey, true);
        if (state.chatObserver) state.chatObserver.disconnect();
        if (state.chatAnimation) state.chatAnimation.cancel();
        restoreChatInlineStyles(state.chat);
        restoreChatToggleStyles();
        document.removeEventListener('input', onChatInput, true);
        document.removeEventListener('change', onChatInput, true);
        window.removeEventListener('resize', updatePosition);
        window.removeEventListener('scroll', updatePosition, true);
        if (window.visualViewport) {
            window.visualViewport.removeEventListener('resize', updatePosition);
            window.visualViewport.removeEventListener('scroll', updatePosition);
        }
        for (const [property, value, priority] of state.rootStyleSnapshot) {
            if (value) document.documentElement.style.setProperty(property, value, priority);
            else document.documentElement.style.removeProperty(property);
        }
        document.documentElement.classList.toggle('dch-no-animations', state.rootHadNoAnimationsClass);
        overlay.remove();
        counter.remove();
        settingsPanel.remove();
        style.remove();
        if (window[KEY] === state) delete window[KEY];
    }

    state.stop = stop;
    document.head.appendChild(style);
    document.body.appendChild(overlay);
    document.body.appendChild(counter);
    document.body.appendChild(settingsPanel);
    setupSettings();
    state.chatObserver = new MutationObserver(() => {
        syncChatAnimation();
        styleChatToggles();
    });
    state.chatObserver.observe(document.body, {
        subtree: true,
        childList: true,
        attributes: true,
        attributeFilter: ['class']
    });
    document.addEventListener('input', onChatInput, true);
    document.addEventListener('change', onChatInput, true);
    document.addEventListener('keydown', onSettingsHotkey, true);
    styleChatToggles();
    window.addEventListener('resize', updatePosition);
    window.addEventListener('scroll', updatePosition, true);
    if (window.visualViewport) {
        window.visualViewport.addEventListener('resize', updatePosition);
        window.visualViewport.addEventListener('scroll', updatePosition);
    }
    window[KEY] = state;
    update();
    state.frameId = window.requestAnimationFrame(frame);
    console.info('[Chat Helper] Привет. Остановить: window.' + KEY + '.stop()');
})();
