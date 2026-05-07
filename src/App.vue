<script setup>
</script>

<template>
  <div class="app-container">
    <header>
      <h1 class="hero-title">The Amazing Spider-Man</h1>
    </header>

    <main class="comic-page">
      <!-- Issue Info -->
      <div class="comic-panel panel-hero issue-header">
        <div class="issue-left">
          <div class="marvel-box">MARVEL COMICS GROUP</div>
          <div class="price-box">12¢<br>IND.</div>
        </div>
        <div class="comics-code">APPROVED BY THE COMICS CODE</div>
      </div>

      <!-- Hero Panel -->
      <div class="comic-panel panel-hero image-panel">
        <div class="caption">NEW YORK CITY IS UNDER ATTACK! ONLY ONE HERO CAN SAVE THE DAY!</div>
        <img src="/images/homem aranha.jpg" class="comic-image" alt="Spider-Man Swinging" />
        <div class="halftone-overlay"></div>
        <div class="action-word" style="bottom: 40px; right: 50px;">THWIP!</div>
        <div class="speech-bubble" style="top: 80px; right: 80px;">
          My spider-sense is tingling!
        </div>
      </div>

      <!-- Villain 1: Doc Ock -->
      <div class="comic-panel panel-half image-panel">
        <div class="caption">MEANWHILE, DOCTOR OCTOPUS STRIKES!</div>
        <img src="/images/octopus.png" class="comic-image" alt="Doctor Octopus" />
        <div class="halftone-overlay"></div>
        <div class="speech-bubble bubble-right" style="top: 60px; right: 20px; width: 200px;">
          You can't stop me, Wall-Crawler!
        </div>
      </div>

      <!-- Story Text Panel -->
      <div class="comic-panel panel-half bg-yellow text-panel">
        <div class="panel-content">
          <h2>THE SINISTER SIX RETURN!</h2>
          <p>
            Peter Parker thought he had seen the last of his greatest foes, but a new alliance has been forged in the shadows of the city. 
            <br><br>
            Will our friendly neighborhood Spider-Man have the strength to defeat them all? Or will this be the end of the web-slinger?
          </p>
          <div class="action-word" style="bottom: 20px; right: 20px; font-size: 3rem; color: var(--marvel-red);">BAM!</div>
        </div>
      </div>

      <!-- Villain 2: Green Goblin -->
      <div class="comic-panel panel-half bg-blue image-panel">
        <img src="/images/batman.png" class="comic-image" alt="Batman" />
        <div class="halftone-overlay"></div>
        <div class="caption bottom">THE GREEN GOBLIN ATTACKS FROM ABOVE!</div>
        <div class="action-word" style="top: 20px; left: 20px; font-size: 2.5rem; color: #4CAF50; text-shadow: 2px 2px 0 #000, -1px -1px 0 #fff;">HAHAHA!</div>
      </div>

      <!-- Cliffhanger Panel -->
      <div class="comic-panel panel-half bg-red cliffhanger-panel">
        <div class="panel-content">
          <h2>TO BE CONTINUED...</h2>
          <p>
            IN THE NEXT THRILLING ISSUE OF THE AMAZING SPIDER-MAN!
          </p>
          <div class="cta-container">
            <button class="cta-button">
              SUBSCRIBE NOW!
            </button>
          </div>
        </div>
      </div>

    </main>
  </div>
</template>

<style scoped>
.app-container {
  padding-bottom: 50px;
}

.issue-header {
  min-height: 80px; 
  padding: 10px 20px; 
  background-color: var(--white); 
  grid-column: span 12; 
  display: flex; 
  justify-content: space-between; 
  align-items: center;
}

.issue-left {
  display: flex; 
  gap: 15px;
}

.marvel-box {
  border: 3px solid var(--black); 
  padding: 5px 10px; 
  font-weight: bold; 
  font-family: 'Bangers', cursive; 
  font-size: 1.5rem;
  background-color: var(--marvel-red);
  color: var(--white);
}

.price-box {
  border: 3px solid var(--black); 
  padding: 5px; 
  font-weight: bold;
  text-align: center;
  background-color: var(--white);
}

.comics-code {
  font-family: 'Bangers', cursive; 
  font-size: 2rem;
  text-align: right;
}

.image-panel {
  padding: 0; 
  position: relative;
}

.bubble-right::before {
  left: auto;
  right: 30%;
  border-width: 15px 0 0 15px;
  border-color: transparent transparent transparent var(--black);
}

.bubble-right::after {
  left: auto;
  right: 32%;
  border-width: 10px 0 0 10px;
  border-color: transparent transparent transparent var(--white);
}

.text-panel h2 {
  font-size: 3rem; 
  margin-bottom: 1rem;
}

.text-panel p {
  font-size: 1.2rem; 
  line-height: 1.5; 
  font-weight: bold;
}

.cliffhanger-panel {
  text-align: center; 
  color: var(--marvel-yellow);
}

.cliffhanger-panel h2 {
  font-size: 4rem; 
  letter-spacing: 2px; 
  text-shadow: 3px 3px 0 var(--black);
}

.cliffhanger-panel p {
  font-size: 1.5rem; 
  font-weight: bold; 
  margin-top: 1rem; 
  color: var(--white); 
  text-shadow: 2px 2px 0 var(--black);
}

.cta-container {
  margin-top: auto; 
  padding-top: 2rem;
}

.cta-button {
  background: var(--marvel-yellow); 
  border: 4px solid var(--black); 
  font-family: 'Bangers', cursive; 
  font-size: 2rem; 
  padding: 10px 30px; 
  cursor: pointer; 
  box-shadow: 4px 4px 0 var(--black); 
  transition: transform 0.1s, box-shadow 0.1s;
}

.cta-button:active {
  transform: translate(4px, 4px);
  box-shadow: 0px 0px 0 var(--black) !important;
}

.cta-button:hover {
  background: var(--white);
}

@media (max-width: 768px) {
  .issue-header {
    flex-direction: column;
    gap: 10px;
    align-items: flex-start;
  }
}
</style>
