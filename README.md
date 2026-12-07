# **Load using this script below**
```javascript
// ==UserScript==
// @name         Atlantic Loader
// @namespace    https://github.com/ZombieZach12/Atlantic
// @match        *://*.kour.io/*
// @run-at       document-start
// @grant        GM_xmlhttpRequest
// @connect      raw.githubusercontent.com
// @icon         https://raw.githubusercontent.com/ZombieZach12/Atlantic/main/Logo/Atlantic.png
// ==/UserScript==

GM_xmlhttpRequest({
    method: 'GET',
    url: 'https://raw.githubusercontent.com/ZombieZach12/Atlantic/refs/heads/main/Script.js?t=' + Date.now(),
    onload: r => {
        if (r.status !== 200) return;
        const s = document.createElement('script');
        s.textContent = r.responseText;
        (document.head || document.documentElement).appendChild(s);
        s.remove();
    }
});
```
[![Join our Discord](https://invidget.switchblade.xyz/XCt2EsJRF)](https://discord.gg/XCt2EsJRF)   
