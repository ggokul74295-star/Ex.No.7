# EXP 7: Exploration of Prompting Techniques for Audio Generation

**Date:** 04-12-2026  
**Register No.:** 212225230078  

---

## Aim
To explore and compare prompting techniques for AI-powered audio generation across **music**, **sound effects (SFX)**, and **speech/voice**, and to understand how prompt specificity, structure, and multimodal cues shape tempo, mood, clarity, and relevance.

---

## Procedure & Methodology

1. **Basics of AI Audio Generation:** Review text-to-audio, music, and speech synthesis concepts (e.g., conditioning audio generation on descriptive text prompts, tempo/instrumentation cues, acoustic environment tags, or reference audio/style conditioning).
2. **Simple / Naive Prompting:** Begin with broad, single-sentence instructions to observe baseline outputs and ambiguity.
3. **Refined & Parameterized Prompting:** Specify genre, instrumentation, tempo (BPM), mood, duration, acoustic space, and vocal delivery.
4. **Interactive / Iterative Prompting:** Generate an initial audio concept, then issue follow-up refinement prompts (e.g., extending length, adjusting energy, or layering instruments).
5. **Domain-Specific Exploration:** Test prompts across **Music**, **Sound Effects**, **Speech/Voice**, and **Multimodal (Text + Audio/Reference)** workflows.
6. **Optimization & Evaluation:** Record expected/observed characteristics across clarity, mood alignment, tempo/pacing, and production usability.

---

## Set of Prompts & Expected Audio Characteristics

### 1. Music Generation (Naive vs. Refined vs. Interactive)
* **Naive Prompt:**  
  > "Generate relaxing background music."
  * *Expected Behavior:* Broad, generic ambient or gentle synth/piano output with unpredictable tempo, structure, and length.

* **Refined Prompt:**  
  > "Generate a 3-minute ambient music track with soft felt piano, light fingerpicked acoustic guitar, and warm, subtle electronic pads. Keep the tempo slow (around 60 BPM) with gentle dynamics to create a calm, focused atmosphere for studying."
  * *Expected Behavior:* Cohesive slow-tempo bed (~60 BPM), warm piano/guitar timbre, and steady energy suitable for background focus.

* **Interactive Follow-Up Prompt:**  
  > "Keep the same 60 BPM piano and warm pad texture, but introduce a soft, unobtrusive Rhodes electric piano melody at 0:45 and fade out smoothly during the final 15 seconds."
  * *Expected Behavior:* Iterative layer addition and clean ending without restarting the track.

### 2. Sound Effects (SFX) & Ambient Audio
* **Basic SFX Prompt:**  
  > "Rain sound effect."

* **Refined SFX Prompt:**  
  > "Medium-intensity rainfall hitting a glass windowpane with distant, soft rolling thunder and light wind rustling through leaves outdoors. Clean stereo field, no background music, 30-second seamless loop."
  * *Expected Behavior:* Distinct tactile rain-on-glass texture, subtle distant thunder, and consistent ambience for looping.

### 3. Speech / Voice Generation
* **Basic Speech Prompt:**  
  > "Read this announcement for a tech workshop."

* **Refined Speech Prompt:**  
  > "Speak in a clear, warm, energetic male or female host voice at a moderate pace (around 145 words per minute) with light studio reverb and natural pauses. Deliver a 20-second welcome announcement for an AI and Robotics student workshop."
  * *Expected Behavior:* Controlled pacing, clear articulation, and natural emphasis suited to a podcast or event intro.

### 4. Multimodal Prompting (Text + Reference Audio / Style Cue)
* **Multimodal Prompt:**  
  > "Using the attached 10-second acoustic guitar riff as the harmonic and rhythmic motif, expand it into a 60-second lo-fi study beat with soft vinyl crackle, mellow sub-bass, and a laid-back 72 BPM boom-bap drum groove."
  * *Expected Behavior:* Preserves the core musical motif from the reference clip while transferring requested rhythm, texture, and length.

---

## Observations & Insights

| Prompt Dimension | Impact on Generated Audio | Practical Takeaway |
| :--- | :--- | :--- |
| **Tempo & Pacing (BPM / WPM)** | Controls energy, groove, and speech intelligibility | Always state an approximate BPM for music or pacing/tone for voice |
| **Instrumentation & Timbre** | Determines tonal warmth, density, and frequency balance | Pair 2–4 complementary elements rather than listing 10+ instruments |
| **Acoustic Space & Mix Cues** | Shapes realism (close-miked, room reverb, stereo ambience) | Specify dry/close vs. spacious/ambient and explicitly exclude unwanted music/SFX |
| **Iterative Refinement** | Enables targeted edits without losing the core idea | Lock in the base mood first, then adjust layers, transitions, or duration |

---

## Optimization Report: Best Prompting Practices by Audio Type

1. **Music Generation:** Anchor prompts with **mood + genre + 2–3 core instruments + BPM + duration/structure**. Avoid vague adjectives like *"good"* or *"epic"* without specifying instruments and tempo.
2. **Sound Effects (SFX):** Specify **sound source + surface/medium + distance/perspective + duration/loopability**, and state *"no music"* when pure SFX is needed.
3. **Speech & Narration:** Define **speaker tone, pace, emotional intent, and room acoustics**, and keep target scripts concise so cadence stays natural.
4. **Multimodal (Audio + Text):** Explicitly state **what to keep** from the reference audio (melody, rhythm, or voice character) and **what to transform** (arrangement, instrumentation, or length).

---

## Conclusion
Experimenting across naive, refined, interactive, and multimodal prompts shows that specificity and structure directly control AI audio generation quality. Starting with a simple prompt helps establish a baseline, while adding concrete attributes—such as tempo, instrumentation, acoustic environment, and iterative refinements—produces targeted, usable audio for music, sound effects, and speech applications.
## RESULT:
The lab exercise resulted in a working prototype and prompt progression for a personal productivity assistant powered by large language models. Through this experiment:

Tailored LLM prompts across basic, structured, and preference-adaptive levels for daily task management, smart reminders, wellness suggestions, and general queries.

Built a state-persisting interaction flow that adapts to user feedback over time.

Demonstrated practical prompt engineering and lightweight application prototyping for everyday personal and academic organization.
