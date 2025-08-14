<template>
  <!-- The ref connects the SVG element to our D3 code -->
  <svg ref="svgRef"></svg>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import * as d3 from 'd3';

const svgRef = ref(null);

onMounted(() => {
  // Remove any previous SVG elements
  d3.select(svgRef.value).selectAll("*").remove();

  // Create the SVG container, centered group, and define its size
  const svg = d3
    .select(svgRef.value)
    .attr("width", 450)
    .attr("height", 450)
    .append("g")
    .attr("transform", "translate(225,225)");

  const outerRadius = 165;
  const innerRadius = 130;

  // Draw the outer circle (black) and inner circle (white)
  svg.append("circle").attr("r", outerRadius).attr("fill", "black");
  svg.append("circle").attr("r", innerRadius).attr("fill", "white");

  const crissCrossLines = Array.from({ length: 72 }, (_, i) => {
    return { angle: i * 10 };
  });

  // Draw criss-cross lines
  crissCrossLines.forEach(({ angle }) => {
    const rad = (angle * Math.PI) / 180;
    const x1 = 130 * Math.cos(rad);
    const y1 = 130 * Math.sin(rad);
    const x2 = 120 * Math.cos(rad);
    const y2 = 120 * Math.sin(rad);
    
    svg.append("line")
      .attr("x1", x1)
      .attr("y1", y1)
      .attr("x2", x2)
      .attr("y2", y2)
      .attr("stroke", "#A0A0A0")
      .attr("stroke-width", 2);
  });

  const wirePairs = [
    { color: "#2471B0" },
    { color: "#5AA43C" },
    { color: "black" },
    { color: "#AD2C1F" },
    { color: "white" }
  ];

  const centerPair = { x: 0, y: 0, color: "#F2DA0F" };

  const radius = 80;
  const pairSpacing = 20;

  // Calculate the positions for each wire pair
  wirePairs.forEach((pair, index) => {
    const angle = (-90 + index * 72) * (Math.PI / 180);
    pair.x = radius * Math.cos(angle);
    pair.y = radius * Math.sin(angle);
  });

  // Function to draw a wire group
  const drawWire = (cx, cy, color) => {
    svg.append("circle")
      .attr("cx", cx)
      .attr("cy", cy)
      .attr("r", 20)
      .attr("fill", "black");
    svg.append("circle")
      .attr("cx", cx)
      .attr("cy", cy)
      .attr("r", 18)
      .attr("fill", color);
    svg.append("circle")
      .attr("cx", cx)
      .attr("cy", cy)
      .attr("r", 10)
      .attr("fill", "white")
      .attr("stroke", "black")
      .attr("stroke-width", 1.5);

    const offsets = [
      { dx: 0, dy: -6 },
      { dx: -6, dy: 0 },
      { dx: 6, dy: 0 },
      { dx: 0, dy: 6 }
    ];
    
    offsets.forEach(({ dx, dy }) => {
      svg.append("circle")
        .attr("cx", cx + dx)
        .attr("cy", cy + dy)
        .attr("r", 5)
        .attr("fill", "black");
      svg.append("circle")
        .attr("cx", cx + dx)
        .attr("cy", cy + dy)
        .attr("r", 3.5)
        .attr("fill", "#AA7645");
    });
  };

  // Draw center wire groups (above and below the center)
  drawWire(centerPair.x, centerPair.y - pairSpacing, centerPair.color);
  drawWire(centerPair.x, centerPair.y + pairSpacing, centerPair.color);

  // Draw a dashed circle around the center
  svg.append("circle")
    .attr("cx", centerPair.x)
    .attr("cy", centerPair.y)
    .attr("r", 40)
    .attr("fill", "none")
    .attr("stroke", "#84C4C4")
    .attr("stroke-width", 1.5)
    .attr("stroke-dasharray", "10,6");

  // Draw wire pairs and their dashed circles
  wirePairs.forEach(({ x, y, color }) => {
    drawWire(x, y - pairSpacing, color);
    drawWire(x, y + pairSpacing, color);

    svg.append("circle")
      .attr("cx", x)
      .attr("cy", y)
      .attr("r", 40)
      .attr("fill", "none")
      .attr("stroke", "#84C4C4")
      .attr("stroke-width", 1.5)
      .attr("stroke-dasharray", "10,6");
  });

  // Draw the outer dashed circle
  svg.append("circle")
    .attr("r", 120)
    .attr("fill", "none")
    .attr("stroke", "#84C4C4")
    .attr("stroke-width", 2)
    .attr("stroke-dasharray", "10,6");
});
</script>

<style scoped>
/* The SVG will use its own space; add any component styles here if needed */
</style>
