Motion Capture is a real-time web app where your body and hand movements in front of a webcam control a 3D character and visual/audio effects right in the browser (all in one HTML file using Three.js and MediaPipe).
Important: step back from the camera so your body and hands fit in the frame—tracking is more accurate and stays steadier that way.
What’s Inside & How It Works
 * Camera & Skeleton
   * Tracks your body pose and hands through a webcam
   * Shows a camera preview with a 2D skeleton in the corner and a 3D skeleton in the scene
   * Estimates lower-body positions if your legs are out of frame, and holds a neutral pose when there’s no live tracking
 * Environment & Sound
   * Light/Gravity changes rim lighting, background, dust, arena ring pulse, and gravity based on how fast you move
   * Beat turns on generated rhythm/synth sounds that react to movement and object hits
 * Character Look
   * Body Shader: switches between Standard, Comic, Matrix, and Liquid Metal
   * Particle Body: turns the body into particles in Off, Neon, or Fire mode (reacting to fast hand motion and energy)
 * Physics & UI
   * + Ball and + Cube spawn balls and cubes you can push, grab, and throw inside the arena zone, while ✕ clears them
   * Includes a language switcher (EN, UA, ES, PT, DE, PL), camera reset (View), motion speed (⚡ %), and FPS
