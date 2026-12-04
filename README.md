<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 280" width="900" height="280">
  <defs>
    <!-- Deep Night to Horizon Bloom Sky -->
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#050816" />
      <stop offset="45%" stop-color="#0D1F4B" />
      <stop offset="78%" stop-color="#1E5F9E" />
      <stop offset="100%" stop-color="#8CF5FF" />
    </linearGradient>

    <!-- Intense Horizon Bloom -->
    <radialGradient id="horizonBloom" cx="50%" cy="76%" r="55%">
      <stop offset="0%" stop-color="#FFF9C4" stop-opacity="0.95" />
      <stop offset="28%" stop-color="#64FFDA" stop-opacity="0.55" />
      <stop offset="65%" stop-color="#2979FF" stop-opacity="0.2" />
      <stop offset="100%" stop-color="#0D1F4B" stop-opacity="0" />
    </radialGradient>

    <!-- Rising Overworld Planet / Moon Bloom -->
    <radialGradient id="planetGlow" cx="84%" cy="38%" r="36%">
      <stop offset="0%" stop-color="#69F0AE" stop-opacity="0.65" />
      <stop offset="50%" stop-color="#40C4FF" stop-opacity="0.3" />
      <stop offset="100%" stop-color="#0D1F4B" stop-opacity="0" />
    </radialGradient>

    <!-- Torch & Firefly Bloom -->
    <radialGradient id="warmBloom" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#FFE082" stop-opacity="0.95" />
      <stop offset="45%" stop-color="#FF9100" stop-opacity="0.45" />
      <stop offset="100%" stop-color="#FF9100" stop-opacity="0" />
    </radialGradient>

    <radialGradient id="cyanBloom" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#A7FFEB" stop-opacity="0.9" />
      <stop offset="50%" stop-color="#00E5FF" stop-opacity="0.35" />
      <stop offset="100%" stop-color="#00E5FF" stop-opacity="0" />
    </radialGradient>

    <!-- SVG Bloom Filter -->
    <filter id="bloom" x="-40%" y="-40%" width="180%" height="180%">
      <feGaussianBlur stdDeviation="4" result="blur" />
      <feMerge>
        <feMergeNode in="blur" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
  </defs>

  <style>
    @keyframes twinkle {
      0%, 100% { opacity: 0.35; }
      50% { opacity: 1; }
    }
    @keyframes floatUp {
      0%, 100% { transform: translateY(0px); opacity: 0.6; }
      50% { transform: translateY(-8px); opacity: 1; }
    }
    @keyframes pulseGlow {
      0%, 100% { opacity: 0.78; }
      50% { opacity: 1; }
    }
    .star1 { animation: twinkle 2.2s infinite ease-in-out; }
    .star2 { animation: twinkle 3.1s infinite ease-in-out 0.7s; }
    .star3 { animation: twinkle 1.8s infinite ease-in-out 1.1s; }
    .firefly1 { animation: floatUp 3.2s infinite ease-in-out; }
    .firefly2 { animation: floatUp 4.1s infinite ease-in-out 1.2s; }
    .firefly3 { animation: floatUp 2.7s infinite ease-in-out 0.5s; }
    .pulse { animation: pulseGlow 2.5s infinite ease-in-out; }
  </style>

  <!-- 1. Sky Background & Atmospheric Bloom -->
  <rect width="900" height="280" fill="url(#sky)" />
  <rect width="900" height="280" fill="url(#planetGlow)" class="pulse" />
  <rect width="900" height="280" fill="url(#horizonBloom)" />

  <!-- 2. Giant Rising Pixelated Minecraft World (Right Horizon) -->
  <g shape-rendering="crispEdges">
    <!-- Atmospheric Rim -->
    <circle cx="775" cy="128" r="144" fill="#80D8FF" opacity="0.35" filter="url(#bloom)" />
    <circle cx="775" cy="128" r="136" fill="#1E88E5" />
    <!-- Pixelated Continents on the Planet -->
    <g fill="#43A047">
      <rect x="690" y="32" width="64" height="24" />
      <rect x="674" y="56" width="96" height="32" />
      <rect x="662" y="88" width="72" height="28" />
      <rect x="750" y="96" width="84" height="36" />
      <rect x="780" y="132" width="90" height="44" />
      <rect x="684" y="148" width="64" height="32" />
    </g>
    <g fill="#76FF03" opacity="0.85">
      <rect x="698" y="40" width="32" height="12" />
      <rect x="682" y="64" width="48" height="16" />
      <rect x="766" y="104" width="44" height="16" />
      <rect x="796" y="144" width="48" height="20" />
    </g>
    <!-- Pixel Cloud Bands on Planet -->
    <g fill="#FFFFFF" opacity="0.45">
      <rect x="654" y="76" width="56" height="8" />
      <rect x="730" y="52" width="68" height="8" />
      <rect x="712" y="128" width="72" height="10" />
    </g>
  </g>

  <!-- 3. Blooming Pixel Stars (4-Point Pixel Crosses) -->
  <g shape-rendering="crispEdges" filter="url(#bloom)">
    <!-- Star A -->
    <g class="star1" fill="#FFFDE7">
      <rect x="116" y="42" width="4" height="12" />
      <rect x="112" y="46" width="12" height="4" />
    </g>
    <!-- Star B -->
    <g class="star2" fill="#FFF3B0">
      <rect x="268" y="28" width="4" height="16" />
      <rect x="262" y="34" width="16" height="4" />
    </g>
    <!-- Star C -->
    <g class="star3" fill="#B3E5FC">
      <rect x="432" y="50" width="4" height="12" />
      <rect x="428" y="54" width="12" height="4" />
    </g>
    <!-- Star D -->
    <g class="star1" fill="#FFE082">
      <rect x="548" y="26" width="4" height="12" />
      <rect x="544" y="30" width="12" height="4" />
    </g>
    <!-- Small Pixel Stars -->
    <g fill="#FFFFFF">
      <rect class="star2" x="64" y="78" width="4" height="4" />
      <rect class="star3" x="188" y="88" width="4" height="4" />
      <rect class="star1" x="344" y="64" width="4" height="4" />
      <rect class="star2" x="498" y="84" width="4" height="4" />
      <rect class="star3" x="612" y="58" width="4" height="4" />
      <rect class="star1" x="842" y="32" width="4" height="4" />
    </g>
  </g>

  <!-- 4. Bright Horizon Light Strip -->
  <rect x="0" y="196" width="900" height="16" fill="#E0F7FA" opacity="0.65" filter="url(#bloom)" />
  <rect x="260" y="200" width="380" height="10" fill="#FFFDE7" opacity="0.9" filter="url(#bloom)" />

  <!-- 5. Distant Pixel Tree Silhouettes -->
  <g shape-rendering="crispEdges" fill="#102E26">
    <rect x="48" y="176" width="12" height="32" />
    <rect x="32" y="152" width="44" height="28" />
    <rect x="136" y="182" width="10" height="26" />
    <rect x="122" y="162" width="38" height="22" />
    <rect x="780" y="174" width="12" height="34" />
    <rect x="762" y="148" width="48" height="28" />
  </g>

  <!-- 6. Steve Silhouette Standing Against the Horizon Bloom -->
  <g shape-rendering="crispEdges" transform="translate(438, 174)">
    <!-- Rim Light Aura -->
    <rect x="4" y="-2" width="20" height="46" fill="#FFF9C4" opacity="0.35" filter="url(#bloom)" />
    <!-- Silhouette -->
    <rect x="6" y="0" width="14" height="14" fill="#0B192C" />
    <rect x="6" y="14" width="14" height="16" fill="#0E2439" />
    <rect x="2" y="14" width="4" height="14" fill="#0B192C" />
    <rect x="20" y="14" width="4" height="14" fill="#0B192C" />
    <rect x="6" y="30" width="6" height="14" fill="#08121E" />
    <rect x="14" y="30" width="6" height="14" fill="#08121E" />
  </g>

  <!-- 7. Lush Pixelated Tall Grass Meadow & Minecraft Terrain -->
  <g shape-rendering="crispEdges">
    <!-- Base Meadow -->
    <rect x="0" y="208" width="900" height="18" fill="#2E7D32" />
    <rect x="0" y="226" width="900" height="24" fill="#1B5E20" />
    <rect x="0" y="250" width="900" height="30" fill="#103A18" />

    <!-- Pixel Grass Blades (Layered) -->
    <g fill="#4CAF50">
      <rect x="16" y="200" width="6" height="14" />
      <rect x="44" y="204" width="6" height="12" />
      <rect x="86" y="198" width="6" height="16" />
      <rect x="148" y="202" width="6" height="14" />
      <rect x="212" y="200" width="6" height="16" />
      <rect x="294" y="204" width="6" height="12" />
      <rect x="372" y="202" width="6" height="14" />
      <rect x="518" y="200" width="6" height="16" />
      <rect x="596" y="204" width="6" height="12" />
      <rect x="674" y="198" width="6" height="16" />
      <rect x="748" y="202" width="6" height="14" />
      <rect x="836" y="200" width="6" height="16" />
    </g>
    <g fill="#76FF03" opacity="0.65">
      <rect x="340" y="208" width="10" height="6" />
      <rect x="412" y="208" width="16" height="6" />
      <rect x="470" y="208" width="14" height="6" />
      <rect x="542" y="208" width="10" height="6" />
    </g>

    <!-- Glowing Pixel Wildflowers & Lanterns in the Grass -->
    <g filter="url(#bloom)">
      <rect x="72" y="242" width="6" height="6" fill="#FFAB00" />
      <rect x="164" y="256" width="6" height="6" fill="#40C4FF" />
      <rect x="248" y="236" width="6" height="6" fill="#FFEA00" />
      <rect x="332" y="260" width="6" height="6" fill="#FF5252" />
      <rect x="564" y="244" width="6" height="6" fill="#69F0AE" />
      <rect x="652" y="258" width="6" height="6" fill="#FFAB00" />
      <rect x="738" y="238" width="6" height="6" fill="#40C4FF" />
      <rect x="824" y="252" width="6" height="6" fill="#FFEA00" />
    </g>
  </g>

  <!-- 8. Animated Floating Fireflies with Soft Bloom -->
  <g class="firefly1">
    <circle cx="195" cy="188" r="18" fill="url(#warmBloom)" />
    <rect x="193" y="186" width="4" height="4" fill="#FFFDE7" shape-rendering="crispEdges" />
  </g>
  <g class="firefly2">
    <circle cx="628" cy="182" r="20" fill="url(#warmBloom)" />
    <rect x="626" y="180" width="4" height="4" fill="#FFFDE7" shape-rendering="crispEdges" />
  </g>
  <g class="firefly3">
    <circle cx="318" cy="196" r="16" fill="url(#cyanBloom)" />
    <rect x="316" y="194" width="4" height="4" fill="#E0F7FA" shape-rendering="crispEdges" />
  </g>
  <g class="firefly1">
    <circle cx="718" cy="194" r="16" fill="url(#cyanBloom)" />
    <rect x="716" y="192" width="4" height="4" fill="#E0F7FA" shape-rendering="crispEdges" />
  </g>

  <!-- 9. Crisp Pixel Frame -->
  <rect x="2" y="2" width="896" height="276" fill="none" stroke="#3B4D3B" stroke-width="4" shape-rendering="crispEdges" />
</svg>
