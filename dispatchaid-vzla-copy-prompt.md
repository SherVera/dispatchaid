# DispatchAid Vzla Copy Handoff

I am continuing work on a phone-first prototype called **DispatchAid Vzla**.

## Goal
Build a mobile-first website/tool that connects urgent needs in Venezuela with people offering help. The key product idea is trust: a need is only marked fulfilled after both sides confirm the help arrived.

## Current Prototype
Use `dispatchaid-vzla-standalone.html` as the current working copy. It is a standalone single-file HTML prototype with the DispatchAid logo embedded, so it can be opened or uploaded without extra assets.

## Main Flows
- Home dashboard with three core jobs: `Necesito ayuda`, `Puedo ayudar`, `Confirmar entrega`
- Role context: `Reporto`, `Ayudo`, `Coordino`
- Priority case: `Atender primero`
- Case cards with verification, reporter, update time, report method, progress, and status
- Reporting flow with `Texto`, `Video/foto`, `Voz`, and `Link social`
- Offer flow with ranked match suggestions, scores, and reason chips
- WhatsApp/copy actions
- Double-confirmation proof screen

## Design Direction
Make it feel like a trusted field tool used mostly on phones. Prioritize speed, clarity, trust, and operational usefulness over marketing.

## Next Good Improvements
- Add a real public case detail page
- Add better WhatsApp message templates
- Add a coordinator dashboard view
- Add simulated geolocation/locality filters
- Add clearer proof/evidence upload states
- Convert the single-file prototype into a real app when ready
