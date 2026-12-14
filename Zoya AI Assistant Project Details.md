# Zoya AI Assistant Project Details

- Project ID:
zoya-ai-assistant

- Project Name:
Zoya AI Assistant

- Project Type:
AI Tool / Voice Assistant Web App

-Project Category / Purpose:
AI Assistant

-Status:
Updating

-Featured:
Yes

-Languages:
TypeScript / TSX: 55%, CSS / Tailwind CSS: 25%, HTML: 8%, JavaScript: 7%, Markdown / Documentation: 5%

-Version:
1.0.0

-Last Updated Date:
2026-07-07

-Created Year:
2026

-Short Description:
Zoya AI Assistant is a real-time voice-to-voice anime-style AI companion web app powered by Gemini Live API with a futuristic hologram avatar interface.

-Long Description:
Zoya AI Assistant is a React, TypeScript, Vite, and Tailwind CSS based real-time voice assistant web app designed around Gemini Live API audio-to-audio interaction. The project focuses on creating a voice-only assistant experience without a normal text chat interface. Zoya is designed as a cute, soft, charming, witty, anime-inspired AI girlfriend assistant with a futuristic hologram-style visual identity. The app is planned around clean voice architecture, including microphone input, Gemini Live session handling, audio streaming, audio playback, assistant state management, and safe browser tool-call responses. The visual system uses three anime girl video states: Anime Girl Standing for idle/listening/default presence, Anime Girl Thinking for processing/thinking/connecting, and Anime Girl Talking for speaking/audio-output moments. The latest development focus is fixing the avatar video loading issue where the fallback hologram appears instead of the real assets, improving the Gemini Live voice response loop, and polishing the hologram UI so Zoya feels more natural, alive, expressive, and premium.

-Purpose of this Project:
This project was built to create a more emotional, visually engaging, and realistic voice-first AI assistant experience than a standard chatbot. It solves the problem of boring voice assistants by combining real-time AI voice interaction, anime companion personality, and a futuristic holographic UI.

-Logo Asset Path:
assets/icons/zoya-ai-logo.png

-Screenshot Previews:
assets/screenshots/zoya-ai-preview.png

-Tags / Hashtags:
AI assistant, voice assistant, Gemini Live, anime hologram, React, TypeScript

-Current Features:
* React, TypeScript, Vite, and Tailwind CSS based web app structure
* Voice-only assistant concept with no normal text chat interface
* Gemini Live API audio-to-audio assistant architecture plan
* Assistant state system for disconnected, connecting, idle, listening, thinking, speaking, and error
* Soft, charming, witty, anime-style AI girlfriend assistant personality direction
* Planned AudioStreamer logic for microphone capture and audio processing
* Planned LiveSession logic for Gemini Live connection, setup, audio streaming, and response handling
* Safe browser tool-call concept with instant toolResponse handling
* Fullscreen dark futuristic UI direction
* Hologram-style anime avatar UI concept
* Three anime girl video-state system planned: Anime Girl Standing, Anime Girl Thinking, and Anime Girl Talking
* State-to-video mapping plan for standing, thinking, and talking visual states
* Repair prompt created for fixing the “thinking forever / no reply” issue
* Video asset loading fix prompt created for the fallback hologram issue
* Offline rebuild ZIP vault created with prompts, guides, checklists, starter code, reference images, and backup files
* Quantum Mentor-Lab project details file created for project-list entry

-Future Features:
* Fully repair Gemini Live voice pipeline so Zoya hears and replies reliably
* Implement proper microphone PCM audio streaming and Gemini audio playback queue
* Add stable speech-end detection to prevent infinite thinking state
* Add realistic female voice configuration and natural short response timing
* Add full hologram anime avatar using the three prepared videos
* Fix public video paths so Anime Girl Standing, Anime Girl Thinking, and Anime Girl Talking load correctly
* Add smooth crossfade transitions between standing, thinking, and talking videos
* Add voice-reactive glow, waveform, particles, scanlines, shimmer, and projection base effects
* Add developer debug panel for audio chunks, setup status, tool calls, video loading, and errors
* Add long-term memory for user preferences and past conversations
* Add settings for voice behavior, microphone device, debug mode, and assistant controls
* Optimize the UI for mobile and desktop screens
* Create a polished production build and prepare the app for future deployment

-How to Use / Installation Guide:
1. Open the existing Zoya AI Assistant project folder or create a new React + TypeScript + Vite project.
2. Install all required dependencies using `npm install`.
3. Configure Tailwind CSS and apply the dark futuristic theme.
4. Add Gemini API configuration in `.env` using variables such as `VITE_GEMINI_API_KEY` and `VITE_GEMINI_MODEL`.
5. Create or repair `src/lib/gemini/LiveSession.ts` to manage Gemini Live connection, setup, audio sending, audio receiving, tool calls, and cleanup.
6. Create or repair `src/lib/audio/AudioStreamer.ts` to capture microphone input, convert audio correctly, stream it to Gemini, and clean up media tracks.
7. Add a reliable playback queue so Gemini audio output plays smoothly without overlap or freezing.
8. Add speech-end detection or Gemini turn-complete handling so Zoya does not stay stuck in thinking mode.
9. Place the three anime avatar videos inside `public/videos/`.
10. Rename the videos safely as `anime-girl-standing.mp4`, `anime-girl-thinking.mp4`, and `anime-girl-talking.mp4`.
11. Create or update `src/lib/character/zoyaVideoAssets.ts` and reference the files with Vite public paths such as `/videos/anime-girl-standing.mp4`.
12. Create or update `src/lib/character/zoyaStateMapper.ts` so idle/listening/default uses standing, thinking/connecting uses thinking, and speaking uses talking.
13. Create or update `src/components/ZoyaHologramAvatar.tsx` so the correct video plays according to the assistant state.
14. Add hologram effects such as cyan glow, scanlines, shimmer, floating particles, projection base, and voice-reactive animations.
15. Fix layout overflow so the main hologram area does not show an unwanted white scrollbar.
16. Run the app with `npm run dev`.
17. Open browser DevTools and confirm `/videos/anime-girl-standing.mp4`, `/videos/anime-girl-thinking.mp4`, and `/videos/anime-girl-talking.mp4` return HTTP 200.
18. Test the full assistant flow: user speaks, Zoya listens, Zoya thinks, Zoya speaks, and the visual avatar switches correctly.
19. Confirm the fallback hologram appears only if a real video file is missing or fails to load.
20. Build the final version using `npm run build` and preview it with `npm run preview`.
