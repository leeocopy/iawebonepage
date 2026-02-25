<template>
  <div class="blob-wrapper" ref="wrapper">
    <!-- Very light noise texture -->
    <div class="noise-overlay"></div>

    <div class="blob-container">
      <!-- Blob 1: Soft Blue -->
      <div class="blob b-blue"></div>
      
      <!-- Blob 2: Soft Purple -->
      <div class="blob b-purple"></div>
      
      <!-- Blob 3: Soft Teal -->
      <div class="blob b-teal"></div>
    </div>
  </div>
</template>

<style scoped>
.blob-wrapper {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

/* Light grain texture */
.noise-overlay {
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
  opacity: 0.03; /* very subtle */
  mix-blend-mode: multiply;
  z-index: 10;
}

.blob-container {
  position: absolute;
  inset: 0;
  filter: blur(80px); /* Massive blur for softness */
}

/* Blobs base */
.blob {
  position: absolute;
  border-radius: 50%;
  opacity: 0.5; /* Keep them subtle against the light background */
  will-change: transform, opacity;
}

/* Specific Blobs */
.b-blue {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle at center, #D6E4FF 0%, transparent 70%);
  top: 10%;
  left: 15%;
  animation: driftBlue 12s ease-in-out infinite alternate;
}

.b-purple {
  width: 450px;
  height: 450px;
  background: radial-gradient(circle at center, #EAE0FE 0%, transparent 70%);
  bottom: 0%;
  right: 15%;
  animation: driftPurple 15s ease-in-out infinite alternate;
}

.b-teal {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle at center, #D1FAE5 0%, transparent 70%);
  bottom: -10%;
  left: 40%;
  animation: driftTeal 10s ease-in-out infinite alternate;
}

/* Drift Animations */
@keyframes driftBlue {
  0%   { transform: translate(0px, 0px) scale(0.98); opacity: 0.5; }
  100% { transform: translate(50px, 30px) scale(1.04); opacity: 0.7; }
}

@keyframes driftPurple {
  0%   { transform: translate(0px, 0px) scale(1); opacity: 0.5; }
  100% { transform: translate(-60px, -40px) scale(0.98); opacity: 0.65; }
}

@keyframes driftTeal {
  0%   { transform: translate(0px, 0px) scale(1.02); opacity: 0.4; }
  100% { transform: translate(40px, -50px) scale(1); opacity: 0.6; }
}

/* Responsive Scaling */
@media (max-width: 1024px) {
  .blob { transform: scale(0.8); }
}

@media (max-width: 768px) {
  .blob { transform: scale(0.6); }
  .b-blue { top: 0; left: -10%; }
  .b-purple { bottom: -10%; right: -10%; }
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .b-blue, .b-purple, .b-teal {
    animation: none !important;
  }
}
</style>
