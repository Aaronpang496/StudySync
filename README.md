# 🎮 StudySync Arcade

<a href="https://lounge.ai/@aaronpang496"><img src="https://lounge.ai/api/badge/aaronpang496" alt="Aaron Pang on AI Lounge" height="28"></a>

A Streamlit study arcade that turns vocabulary and exam panic into 6 mini-games, powered by XP, 5-heart survival modes, and free Pollinations AI decks—with $0.00 in server budget. 📚🔥
👉 Live link: https://studysync-hlzzpjye23smhg43h4jtyq.streamlit.app/

*(Yes, a Secondary 1 student built this. No, it will not automatically pass my math tests.)*

---

## 🤔 What Even Is This?

StudySync is a gamified study app built with **Streamlit** that tries to trick your brain into revising before exams. Instead of staring at a sad textbook, you earn XP, flip 3D-styled cards, survive 5-life modes, or ask AI to generate a 5-card deck on whatever topic you forgot to study for.

## 🚀 Modes & Features

* **📇 Flashcards:** 3D-flipped cards with Prev / Flip / Next controls and a progress bar.
* **🧠 Learn:** Pick the right definition, earn **+10 XP**, and get confetti balloons when you don't embarrass yourself.
* **📝 Test:** Multiple-choice quiz with score tracking and retake support.
* **🎮 Match Game:** Pair terms and definitions with a live timer, move counter, and **5 lives** (one wrong click and it's 💀).
* **🧩 Scramble:** Unscramble the term letter-by-letter using a clue (**+15 XP**).
* **⚖️ True/False (Survival):** Streak-based survival mode with **5 lives** and **+5 XP** per right call.
* **🤖 AI Deck Generator:** Type any topic in the sidebar to pull 5 cards via `text.pollinations.ai`—or leave it blank to get thrown into the `HARD_WORDS` pit (`Obfuscate`, `Stoichiometry`, `Zeitgeist`, etc.).
* **🔊 Sound Effects:** Auto-playing right/wrong SFX via Mixkit.

## ⚠️ Known "Features" (Open an Issue & I'll Blame Streamlit)

* **🔄 Reruns Everywhere:** `st.rerun()` and `st.session_state` keep the arcade moving, though Match Game's 1-second refresh loop and shuffled lists can feel chaotic on slower connections.
* **🧠 Session-Only Memory:** XP, streaks, and decks live in `st.session_state`—refreshing or closing the tab resets your progress.
* **🎲 AI JSON Roulette:** Pollinations occasionally returns spicy formatting, so there's bracket-slicing to rescue valid JSON arrays.

## 🧰 Tech Stack

* **UI & State:** Python + Streamlit + custom Nunito CSS
* **Deck Generation:** `requests` + Pollinations Text API (with a built-in hard-vocab fallback)
* **Audio:** HTML `<audio>` SFX
