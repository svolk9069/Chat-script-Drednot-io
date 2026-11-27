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

    const previous = window[KEY];
    if (previous && typeof previous.stop === 'function') previous.stop();

    const style = document.createElement('style');
    style.id = STYLE_ID;
    style.textContent = `
        @keyframes drednot-chat-glow-rgb {
            0%, 100% {
                border-color: #00f5ff;
                box-shadow: 0 0 7px rgba(0, 245, 255, .8), 0 0 20px rgba(0, 100, 255, .48);
            }
            25% {
                border-color: #185bff;
                box-shadow: 0 0 8px rgba(24, 91, 255, .82), 0 0 22px rgba(70, 0, 255, .45);
            }
            50% {
                border-color: #a000ff;
                box-shadow: 0 0 8px rgba(160, 0, 255, .82), 0 0 22px rgba(255, 0, 180, .42);
            }
            75% {
                border-color: #ff18d8;
                box-shadow: 0 0 8px rgba(255, 24, 216, .82), 0 0 22px rgba(145, 0, 255, .45);
            }
        }
        @keyframes drednot-chat-typing-flare {
            0% { box-shadow: 0 0 7px rgba(0, 245, 255, .8), 0 0 20px rgba(0, 100, 255, .48); }
            45% { box-shadow: 0 0 13px 3px rgba(0, 245, 255, .92), 0 0 28px rgba(255, 24, 216, .72); }
            100% { box-shadow: 0 0 7px rgba(0, 245, 255, .8), 0 0 20px rgba(0, 100, 255, .48); }
        }
        @keyframes drednot-chat-text-rainbow {
            0%, 100% { color: #43f5ff; text-shadow: 0 0 3px rgba(67, 245, 255, .45); }
            25% { color: #6a8bff; text-shadow: 0 0 3px rgba(106, 139, 255, .45); }
            50% { color: #d477ff; text-shadow: 0 0 3px rgba(212, 119, 255, .45); }
            75% { color: #ff78d7; text-shadow: 0 0 3px rgba(255, 120, 215, .45); }
        }
        @keyframes drednot-chat-counter-enter {
            from { opacity: 0; transform: translateY(3px) scale(.86); }
            to { opacity: 1; transform: translateY(0) scale(1); }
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
            animation: drednot-chat-glow-rgb 3.2s linear infinite;
            pointer-events: none;
            z-index: 2147483647;
        }
        #${OVERLAY_ID}.dch-typing {
            animation: drednot-chat-glow-rgb 3.2s linear infinite, drednot-chat-typing-flare .28s ease-out;
        }
        #chat-input {
            padding-right: 58px !important;
        }
        #chat-input:focus {
            animation: drednot-chat-text-rainbow 5s linear infinite;
            caret-color: #ffffff;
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
            border-color: #00eaff !important;
            background: linear-gradient(110deg, #075e88, #5635a6, #a322a0) !important;
            box-shadow: 0 0 7px rgba(0, 225, 255, .36), inset 0 0 4px rgba(255, 255, 255, .12) !important;
        }
        .dch-toggle-track.dch-toggle-on::after {
            transform: translateX(12px);
            background: #fff;
            box-shadow: 0 0 6px rgba(0, 238, 255, .85);
        }
        #opt_chat_messages:focus-visible + .dch-toggle-track,
        #opt_chat_bubbles:focus-visible + .dch-toggle-track {
            outline: 2px solid rgba(0, 238, 255, .75);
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
            border: 1px solid rgba(0, 238, 255, .58);
            border-radius: 999px;
            background: rgba(11, 16, 32, .82);
            color: #bafaff;
            font: 600 10px/1 Consolas, monospace;
            letter-spacing: -.03em;
            box-shadow: 0 0 7px rgba(0, 238, 255, .2);
            pointer-events: none;
            z-index: 2147483647;
            animation: drednot-chat-counter-enter .22s ease-out both;
            transition: color .12s ease, border-color .12s ease, box-shadow .12s ease;
        }
        #${OVERLAY_ID}-counter.dch-count-bump {
            animation: drednot-chat-counter-bump .2s ease-out;
        }
    `;

    const overlay = document.createElement('div');
    overlay.id = OVERLAY_ID;
    overlay.setAttribute('aria-hidden', 'true');
    const counter = document.createElement('div');
    counter.id = OVERLAY_ID + '-counter';
    counter.setAttribute('aria-hidden', 'true');

    const state = {
        frameId: 0,
        stopped: false,
        testLimit: false,
        chat: null,
        chatOpen: null,
        chatAnimation: null,
        chatStyleSnapshot: null,
        chatObserver: null,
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
            { duration: opening ? 260 : 220, easing: 'cubic-bezier(.2,.8,.2,1)', fill: 'both' }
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
        const limit = state.testLimit ? 1200 : 300;
        const text = count + '/' + limit;
        if (counter.textContent !== text) {
            counter.textContent = text;
            counter.style.color = count >= limit ? '#ff8b9b' : count >= limit * 0.9 ? '#ffd27a' : '#bafaff';
            counter.style.borderColor = count >= limit ? 'rgba(255, 90, 120, .8)' :
                count >= limit * 0.9 ? 'rgba(255, 190, 80, .75)' : 'rgba(0, 238, 255, .58)';
        }
        const title = state.testLimit
            ? 'Тест отображения счётчика; реальный лимит чата не изменён'
            : 'Символов в сообщении';
        if (counter.title !== title) counter.title = title;
    }

    function animateCounter() {
        counter.classList.remove('dch-count-bump');
        void counter.offsetWidth;
        counter.classList.add('dch-count-bump');
    }

    function animateTyping() {
        overlay.classList.remove('dch-typing');
        void overlay.offsetWidth;
        overlay.classList.add('dch-typing');
    }

    function onChatInput(event) {
        const input = event.target;
        if (input && input.id === 'chat-input') {
            updateCounter(input);
            animateCounter();
            animateTyping();
        } else if (input && (input.id === 'opt_chat_messages' || input.id === 'opt_chat_bubbles')) {
            styleChatToggle(input);
        }
    }

    function updatePosition() {
        const input = document.getElementById('chat-input');
        if (!input || !input.isConnected || !document.body) {
            overlay.style.display = 'none';
            counter.style.display = 'none';
            return;
        }

        const rect = input.getBoundingClientRect();
        if (rect.width < 2 || rect.height < 2 || getComputedStyle(input).visibility === 'hidden') {
            overlay.style.display = 'none';
            counter.style.display = 'none';
            return;
        }

        overlay.style.display = 'block';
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
        overlay.remove();
        counter.remove();
        style.remove();
        if (window[KEY] === state) delete window[KEY];
    }

    state.stop = stop;
    state.test1200 = function () {
        state.testLimit = true;
        update();
        animateCounter();
        console.info('[Chat Helper] Тестовый вид 0/1200 включён; лимит отправки не менялся.');
    };
    state.normal300 = function () {
        state.testLimit = false;
        update();
        animateCounter();
        console.info('[Chat Helper] Обычный счётчик 0/300 восстановлен.');
    };
    document.head.appendChild(style);
    document.body.appendChild(overlay);
    document.body.appendChild(counter);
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
    console.info('[Chat Helper] Визуальный помощник включён. Тест счётчика: window.' + KEY +
        '.test1200(); обычный вид: window.' + KEY + '.normal300(); остановить: window.' + KEY + '.stop()');
})();
