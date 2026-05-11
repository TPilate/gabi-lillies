<template>
  <div class="sketch-container">
    <div ref="sketchContainer" class="p5-container"></div>
    <div class="text-overlay">Flowers for a beautiful girl far far away</div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const sketchContainer = ref(null)

const sketch = (p) => {
  let flowers = []
  let scaleFactor = 1

  p.setup = function () {
    const width = window.innerWidth
    const height = window.innerHeight
    p.createCanvas(width, height)
    p.background(20, 24, 40)

    // Calculate scale factor based on screen size
    scaleFactor = Math.min(width, height) / 1000

    // Create flowers with responsive positioning
    flowers = [
      { x: width * 0.25, y: height * 0.35, size: 80 * scaleFactor, color: [200, 50, 150] },
      { x: width * 0.75, y: height * 0.25, size: 70 * scaleFactor, color: [220, 80, 180] },
      { x: width * 0.5, y: height * 0.65, size: 90 * scaleFactor, color: [210, 40, 140] },
      { x: width * 0.2, y: height * 0.7, size: 60 * scaleFactor, color: [230, 100, 190] },
      { x: width * 0.85, y: height * 0.6, size: 75 * scaleFactor, color: [195, 60, 160] },
    ]
  }

  p.draw = function () {
    p.background(20, 24, 40, 50)

    flowers.forEach((flower) => {
      drawLilies(flower.x, flower.y, flower.size, flower.color)
    })
  }

  function drawLilies(x, y, size, color) {
    const stem = size * 1.8

    // Draw stem
    p.stroke(50, 150, 80)
    p.strokeWeight(Math.max(1, size * 0.04))
    p.line(x, y, x + p.sin(p.frameCount * 0.005) * 10, y + stem)

    // Draw leaves
    drawLeaf(x - size * 0.25, y + stem * 0.2, size * 0.35, color)
    drawLeaf(x + size * 0.25, y + stem * 0.4, size * 0.35, color)

    // Draw petals (6 petals for a lily)
    const petals = 6
    for (let i = 0; i < petals; i++) {
      const angle = (i / petals) * p.TWO_PI + p.frameCount * 0.001
      const offsetDist = size * 0.15
      const petX = x + p.cos(angle) * offsetDist
      const petY = y + p.sin(angle) * offsetDist

      drawLilyPetal(petX, petY, size * 0.65, angle, color)
    }

    // Draw inner stamens
    drawStamens(x, y, size)
  }

  function drawLilyPetal(x, y, size, angle, color) {
    p.push()
    p.translate(x, y)
    p.rotate(angle)

    // Main petal shape - more elongated and trumpet-like
    p.fill(color[0], color[1], color[2], 240)
    p.noStroke()

    // Create more realistic lily petal with curved edges
    p.beginShape()
    // Top point
    p.vertex(0, -size * 1.2)
    // Right curve
    p.bezierVertex(size * 0.25, -size * 0.8, size * 0.35, -size * 0.3, size * 0.3, size * 0.3)
    // Bottom right
    p.bezierVertex(size * 0.25, size * 0.5, 0, size * 0.6, 0, size * 0.6)
    // Bottom left
    p.bezierVertex(0, size * 0.6, -size * 0.25, size * 0.5, -size * 0.3, size * 0.3)
    // Left curve
    p.bezierVertex(-size * 0.35, -size * 0.3, -size * 0.25, -size * 0.8, 0, -size * 1.2)
    p.endShape(p.CLOSE)

    // Petal texture and shading
    p.fill(color[0] + 30, color[1] + 20, color[2] + 20, 150)
    p.beginShape()
    p.vertex(0, -size * 1.0)
    p.bezierVertex(size * 0.15, -size * 0.6, size * 0.2, -size * 0.2, size * 0.15, size * 0.2)
    p.bezierVertex(size * 0.1, size * 0.4, 0, size * 0.45, 0, size * 0.45)
    p.bezierVertex(-size * 0.1, size * 0.4, -size * 0.15, size * 0.2, -size * 0.15, size * 0.2)
    p.bezierVertex(-size * 0.2, -size * 0.2, -size * 0.15, -size * 0.6, 0, -size * 1.0)
    p.endShape(p.CLOSE)

    // Highlights on petal
    p.fill(255, 255, 255, 120)
    p.beginShape()
    p.vertex(-size * 0.08, -size * 0.7)
    p.bezierVertex(-size * 0.12, -size * 0.4, -size * 0.1, 0, -size * 0.08, size * 0.2)
    p.bezierVertex(-size * 0.05, size * 0.3, 0, size * 0.35, size * 0.05, size * 0.2)
    p.bezierVertex(size * 0.08, 0, size * 0.1, -size * 0.4, size * 0.08, -size * 0.8)
    p.endShape(p.CLOSE)

    // Add spots on some petals for realism
    if (Math.random() > 0.5) {
      p.fill(200, 100, 120, 180)
      p.noStroke()
      for (let i = 0; i < 3; i++) {
        const spotX = (Math.random() - 0.5) * size * 0.4
        const spotY = (Math.random() - 0.8) * size * 0.8
        const spotSize = size * 0.04
        p.ellipse(spotX, spotY, spotSize, spotSize * 1.5)
      }
    }

    p.pop()
  }

  function drawStamens(x, y, size) {
    // Central stigma
    p.fill(255, 200, 80, 255)
    p.noStroke()
    p.ellipse(x, y, size * 0.25, size * 0.2)

    // Stamens with anthers
    const stamenCount = 6
    for (let i = 0; i < stamenCount; i++) {
      const angle = (i / stamenCount) * p.TWO_PI
      const stamenLength = size * 0.5
      const sx = x + p.cos(angle) * stamenLength * 0.3
      const sy = y + p.sin(angle) * stamenLength * 0.3
      const ex = x + p.cos(angle) * stamenLength
      const ey = y + p.sin(angle) * stamenLength

      // Stamen filament
      p.stroke(180, 150, 100)
      p.strokeWeight(Math.max(0.5, size * 0.02))
      p.line(sx, sy, ex, ey)

      // Anther (pollen sac)
      p.fill(255, 180, 60, 200)
      p.noStroke()
      p.ellipse(ex, ey, size * 0.08, size * 0.12)

      // Pollen
      p.fill(255, 200, 80, 150)
      for (let j = 0; j < 3; j++) {
        const px = ex + (Math.random() - 0.5) * size * 0.12
        const py = ey + (Math.random() - 0.5) * size * 0.15
        p.ellipse(px, py, size * 0.03)
      }
    }
  }

  function drawLeaf(x, y, size, color) {
    p.push()
    p.translate(x, y)

    p.fill(60, 180, 100, 200)
    p.noStroke()

    p.beginShape()
    p.vertex(0, 0)
    p.bezierVertex(size * 0.5, -size * 0.3, size * 0.6, -size * 0.8, 0, -size)
    p.bezierVertex(-size * 0.6, -size * 0.8, -size * 0.5, -size * 0.3, 0, 0)
    p.endShape(p.CLOSE)

    p.stroke(40, 150, 70)
    p.strokeWeight(Math.max(0.5, size * 0.02))
    p.line(0, 0, 0, -size)

    p.pop()
  }

  p.windowResized = function () {
    if (sketchContainer.value) {
      const width = window.innerWidth
      const height = window.innerHeight
      p.resizeCanvas(width, height)

      // Recalculate scale factor
      scaleFactor = Math.min(width, height) / 1000

      // Recalculate flower positions and sizes
      flowers = [
        { x: width * 0.25, y: height * 0.35, size: 80 * scaleFactor, color: [200, 50, 150] },
        { x: width * 0.75, y: height * 0.25, size: 70 * scaleFactor, color: [220, 80, 180] },
        { x: width * 0.5, y: height * 0.65, size: 90 * scaleFactor, color: [210, 40, 140] },
        { x: width * 0.2, y: height * 0.7, size: 60 * scaleFactor, color: [230, 100, 190] },
        { x: width * 0.85, y: height * 0.6, size: 75 * scaleFactor, color: [195, 60, 160] },
      ]
    }
  }
}

onMounted(() => {
  if (sketchContainer.value && window.p5) {
    new window.p5(sketch, sketchContainer.value)
  }
})

</script>

<style scoped>
.sketch-container {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  margin: 0;
  padding: 0;
  background: linear-gradient(135deg, #141828 0%, #1a1f3a 100%);
}

.p5-container {
  width: 100%;
  height: 100%;
}

.text-overlay {
  position: absolute;
  bottom: 40px;
  left: 50%;
  right: 20px;
  transform: translateX(-50%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  font-size: clamp(16px, 4vw, 24px);
  color: rgba(255, 255, 255, 0.8);
  text-align: center;
  letter-spacing: 1px;
  font-weight: 300;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
  animation: fadeInUp 2s ease-out;
  max-width: 90%;
  line-height: 1.4;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}

/* Mobile (small screens) */
@media (max-width: 480px) {
  .text-overlay {
    bottom: 30px;
    letter-spacing: 0.5px;
  }
}

/* Tablets */
@media (max-width: 768px) {
  .text-overlay {
    bottom: 35px;
  }
}

/* Landscape mobile */
@media (max-height: 600px) {
  .text-overlay {
    bottom: 20px;
    font-size: clamp(14px, 3vw, 20px);
  }
}

:global(body) {
  margin: 0;
  padding: 0;
  overflow: hidden;
}

:global(html) {
  margin: 0;
  padding: 0;
}
</style>
