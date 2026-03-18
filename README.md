================================================================================
  AIDetect — AI Text & Image Detector
  Powered by Google Gemini 1.5 Flash | Firebase Firestore | v1.0.0
================================================================================

--------------------------------------------------------------------------------
  PROJECT OVERVIEW
--------------------------------------------------------------------------------

AIDetect is a single-page web application that uses Google Gemini 1.5 Flash
(multimodal AI) to analyze content and return probabilistic scores indicating
how likely it is to be AI-generated versus human-written. All analysis results
are automatically saved to Firebase Firestore, enabling a persistent history
panel.

The tool deliberately avoids binary "yes/no" verdicts, instead expressing
results as percentage probabilities to encourage critical thinking and honest
uncertainty.

--------------------------------------------------------------------------------
  TECHNOLOGY STACK
--------------------------------------------------------------------------------

  Layer              Technology / Detail
  -----------------  -------------------------------------------------------
  AI Engine          Google Gemini 1.5 Flash (via REST API)
  Database           Firebase Firestore (NoSQL, real-time)
  Analytics          Firebase Analytics
  Frontend           Vanilla HTML, CSS, JavaScript (no framework)
  Fonts              Playfair Display, Crimson Pro, DM Mono (Google Fonts)
  Hosting            Any static host (Netlify, Vercel, GitHub Pages)

--------------------------------------------------------------------------------
  KEY FEATURES
--------------------------------------------------------------------------------

TEXT DETECTION
  - Paste up to 10,000 characters of any text (articles, emails, essays,
    social posts)
  - Real-time character counter with over-limit warning
  - Analyze button auto-enables once 50+ characters are entered

IMAGE DETECTION
  - Upload PNG, JPG, or JPEG images up to 10 MB
  - Drag-and-drop or click-to-browse file input
  - Live image preview with filename and file size display
  - Gemini Vision analyzes pixel patterns, symmetry, hand/finger distortions,
    and artifacts

ANALYSIS RESULTS
  - AI-Generated % and Human-Written % scores (always sum to 100)
  - Animated count-up numbers and progress bars
  - Confidence level: Low / Moderate / High
  - 1-2 sentence probabilistic reasoning from Gemini
  - Short soft-verdict phrase (e.g., "Content leans toward AI-generated
    patterns")

FIREBASE INTEGRATION
  - Every result auto-saved to Firestore collection: ai_detections
  - History panel shows last 50 analyses, sorted newest first
  - Clear All button with batch delete
  - Session ID tracking (no login required)

UX & DESIGN
  - Fixed top navigation with smooth-scroll anchor links
  - Animated hero section with live stats display
  - Loading overlay with rotating messages during analysis
  - Toast notifications for user feedback
  - Download .txt report of any result
  - Copy result to clipboard
  - Fully responsive layout (mobile-friendly)

--------------------------------------------------------------------------------
  SETUP & CONFIGURATION
--------------------------------------------------------------------------------

1. API KEYS
   Two credentials must be set in the <script> block at the bottom of
   index.html:

   Google Gemini API Key:
     const GEMINI_KEY = 'YOUR_GEMINI_API_KEY_HERE';
     Get your key from: https://aistudio.google.com/app/apikey

   Firebase Config:
     Replace the firebaseConfig object with your own Firebase project
     credentials:

       const firebaseConfig = {
         apiKey:            'YOUR_API_KEY',
         authDomain:        'your-project.firebaseapp.com',
         projectId:         'your-project-id',
         storageBucket:     'your-project.appspot.com',
         messagingSenderId: 'YOUR_SENDER_ID',
         appId:             'YOUR_APP_ID',
         measurementId:     'YOUR_MEASUREMENT_ID'
       };

2. FIREBASE FIRESTORE SETUP
   - Go to Firebase Console → Create project
   - Enable Firestore Database in test mode (or configure rules as needed)
   - Enable Firebase Analytics (optional but included in SDK)
   - Copy your project config into firebaseConfig above

3. RUN THE APP
   No build tools or npm required. Simply open index.html in a browser,
   or deploy to any static hosting:

     # Option A: Open locally
     open index.html

     # Option B: Serve locally
     npx serve .

     # Option C: Deploy to Netlify / Vercel
     # Drag and drop the folder into the Netlify dashboard

--------------------------------------------------------------------------------
  HOW DETECTION WORKS
--------------------------------------------------------------------------------

TEXT ANALYSIS SIGNALS
  Gemini evaluates the following patterns to score text:

  - Sentence uniformity — AI text has unusually consistent sentence length
    and structure
  - Lack of personal anecdotes — AI rarely references specific lived
    experiences
  - Overly formal transitions — phrases like "Furthermore" and "It is worth
    noting"
  - Repetitive phrasing — reuse of similar structures across paragraphs
  - Unnatural smoothness — no hesitation, contradictions, or informal slips

IMAGE ANALYSIS SIGNALS
  - Unnaturally perfect symmetry in faces or objects
  - Smooth, waxy skin textures with no pores
  - Background distortions — blurred or morphed areas near edges
  - Weird fingers or hands — a well-known weakness of diffusion models
  - Pixel artifacts — repeating patterns or GAN frequency anomalies

WHY PERCENTAGES, NOT YES/NO?
  Modern AI models produce text statistically indistinguishable from human
  writing in many contexts. A binary verdict would be irresponsible and
  misleading. AIDetect expresses results as probabilities to reflect genuine
  uncertainty and encourage critical thinking rather than over-reliance on
  automated outputs.

--------------------------------------------------------------------------------
  FIRESTORE DATA SCHEMA
--------------------------------------------------------------------------------

  Collection name: ai_detections

  Field            Type        Description
  ---------------  ----------  ------------------------------------------------
  type             string      "text" or "image"
  input_preview    string      First 200 chars of text, or image filename
  ai_percent       number      AI probability score (0-100)
  human_percent    number      Human probability score (0-100)
  confidence       string      "Low", "Moderate", or "High"
  verdict          string      Short soft-verdict phrase from Gemini
  reasoning        string      1-2 sentence probabilistic explanation
  is_ai            boolean     true if ai_percent >= 50
  created_at       timestamp   Firestore server timestamp
  session_id       string      Browser session identifier (no login)

--------------------------------------------------------------------------------
  FILE STRUCTURE
--------------------------------------------------------------------------------

  aidetect/
    index.html        <- entire app (single file)
    README.txt        <- this document

    Sections in index.html:
      <style>           <- all CSS (CSS variables, layout, components)
      #home             <- hero section
      #how              <- how it works cards
      #why              <- why percentages section
      #detect           <- text + image detector panels
      #resultSection    <- result card (hidden until analysis)
      #history          <- Firebase history panel
      <script>          <- Firebase init, Gemini calls, UI logic

--------------------------------------------------------------------------------
  LIMITATIONS & DISCLAIMER
--------------------------------------------------------------------------------

  - Detection accuracy is probabilistic, not guaranteed — do not use as sole
    evidence in academic, legal, or professional decisions
  - Short texts (under 50 characters) are rejected; very short samples (under
    ~200 words) give less reliable results
  - Heavily edited AI text may evade detection — the arms race between
    generators and detectors is ongoing
  - Non-native English writers may occasionally be flagged with higher AI
    scores due to stylistic patterns
  - Image detection accuracy depends on image resolution and content type;
    highly compressed images give weaker signals
  - Gemini API rate limits apply — if the API call fails, the app falls back
    to a simulated random result

--------------------------------------------------------------------------------
  AIDetect — © 2025 — Probabilistic analysis only. Not definitive proof.
================================================================================
