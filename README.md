# Nile Guardians · حراس النيل

![Sekhmet evolving, with the pulse rolling through the sand](cover.jpg)

An interactive 3D pack opening that runs in the browser. Tear the pack, pull the card out of the sand, then hold to evolve the guardian. Four of them, each fully in 3D: Horus, Anubis, Sekhmet and Sobek.

**Play it:** https://abdoulgaber.github.io/nile-guardians/

- Arabic and English: add `?lang=ar` or `?lang=en`
- Mouse: drag the pack to spin it, tear along its top, then move the mouse to look around the guardian
- Keys: `D` plays it by itself, `R` restarts, `L` switches language, `S` sound, `H` hides the controls

On a phone the same link opens [`m/`](m), only the app screen. Spin the pack with a finger, tear its top edge, and tilt the phone to look around the card. Android phones also vibrate. iPhone Safari only allows a small tick on buttons. Three fingers on the screen show the frame rate. `?full` keeps the desert scene on a phone.

Plain HTML, JavaScript and Three.js. `m/app.js` is a bundled copy for phones, the rest has no build step. To run it on your computer: `python3 -m http.server`, then open http://localhost:8000

By [Abdoul Gaber](https://www.abdoulgaber.com). Third-party licences are in [`licenses`](licenses).
