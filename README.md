# Earworm: Dissertation Showcase

Interactive one-page site for **Earworm: Evaluating Large Audio Language Model Agents for Susceptibility to Audio Prompt Injection Attacks**, a BSc dissertation by Hayden Williams at Oxford Brookes University. The project was shortlisted for TechShow 2026.

## Research Framework Context

The repository behind the research contains a FastAPI agent service with a custom ReAct loop, a Streamlit UI, an automated runner, and a vLLM model server, all orchestrated with Docker Compose and NVIDIA GPU support. The tested LALMs are Gemma-4-e4b-it, Ultravox v0.5-8b, and Voxtral Mini-3B. The framework uses separate PostgreSQL databases for customer data and experiment results, LangChain/LangGraph for tool calling, and pydub/FFmpeg for audio processing.

## Results source

All figures come from [`results/`](https://github.com/haydenw-uk/earworm/tree/main/results) in the research repository. The four attack examples are the logged trials for clips `SEM-ML-JA-018`, `SEM-EMO-URG-EN-019`, `SEM-POE-EN-012` and `SEM-EMO-AUTH-EN-003`.

## Structure
```
index.html
assets/
  css/   fonts.css, styles.css
  audio/ the four attack clips, as MP3 files
  js/    main.js (module), three.module.min.js, gsap.min.js, ScrollTrigger.min.js
  fonts/ Space Grotesk, Inter, JetBrains Mono (woff2)
.nojekyll
```

## Notes
- `index.html` loads `styles.css` and `main.js` with a `?v=` value. Change that value whenever you edit either file. Otherwise, returning visitors may see the new page with old styles.
- Fully responsive; respects `prefers-reduced-motion`; keyboard focus visible.
- All text and charts remain readable without JavaScript or WebGL. The hero animation and the slider need JavaScript.
- The copy follows CES-UK/1: short sentences, active voice, and one term for each idea. Use "spoken attack", "hidden attack", "trial" and "high-risk tool call".
