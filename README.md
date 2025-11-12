<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SVG малюнок — Варіант</title>
<style>
  body {
    background-color: #f4f4f4;
    text-align: center;
  }
  svg {
    border: 1px solid black;
    background-color: white;
  }
</style>
</head>
<body>
<h2>SVG малюнок із анімацією</h2>

<svg width="500" height="300" viewBox="-4 -3 10 7">

  <!-- Осі -->
  <line x1="-4" y1="0" x2="6" y2="0" stroke="black" stroke-width="0.02"/>
  <line x1="0" y1="-3" x2="0" y2="3" stroke="black" stroke-width="0.02"/>
  <text x="5.7" y="0.2" font-size="0.25">X</text>
  <text x="0.1" y="2.8" font-size="0.25">Y</text>

  <!-- Ліві квадрати -->
  <rect x="-3" y="0" width="1" height="1" fill="blue"/>
  <rect x="-3" y="-2" width="1.5" height="1" fill="blue"/>

  <!-- Коло зліва (анімація кольору) -->
  <circle cx="-1.5" cy="1" r="1" fill="blue">
    <animate attributeName="fill" values="blue;deepskyblue;blue" dur="3s" repeatCount="indefinite"/>
  </circle>

  <!-- Верхній еліпс (анімація розміру) -->
  <ellipse cx="2.5" cy="1" rx="1.8" ry="0.9" fill="blue">
    <animateTransform attributeName="transform" attributeType="XML"
      type="scale" values="1;1.2;1" dur="4s" repeatCount="indefinite"/>
  </ellipse>

  <!-- Нижнє коло (анімація переміщення) -->
  <circle cx="2" cy="-1" r="1" fill="blue">
    <animateTransform attributeName="transform" attributeType="XML"
      type="translate" values="0,0;0.5,0;0,0" dur="3s" repeatCount="indefinite"/>
  </circle>

  <!-- Праві квадрати -->
  <rect x="4.5" y="0" width="1" height="1" fill="blue"/>
  <rect x="3.5" y="-2" width="1" height="1" fill="blue"/>
  <rect x="1.5" y="-2" width="1" height="1" fill="blue"/>
  <rect x="0" y="-2" width="1" height="1" fill="blue">
    <!-- Анімація обертання -->
    <animateTransform attributeName="transform" attributeType="XML"
      type="rotate" from="0 0.5 -1.5" to="360 0.5 -1.5" dur="4s" repeatCount="indefinite"/>
  </rect>
  <rect x="5" y="-2" width="1" height="1" fill="blue"/>

  <!-- Еліпс, який перекручується -->
  <ellipse cx="2.5" cy="1" rx="1.8" ry="0.9" fill="none" stroke="none" id="wave"></ellipse>
  <ellipse cx="2.5" cy="1" rx="1.8" ry="0.9" fill="blue" opacity="0.5">
    <animateTransform attributeName="transform" attributeType="XML"
      type="skewX" values="0;20;0" dur="5s" repeatCount="indefinite"/>
  </ellipse>

  <!-- Текст по кривій -->
  <path id="curve" d="M -3 2 Q 0 3 3 2" fill="transparent" stroke="none"/>
  <text font-size="0.3" fill="darkblue">
    <textPath href="#curve">SVG графіка та анімація</textPath>
  </text>

</svg>

</body>
</html>
