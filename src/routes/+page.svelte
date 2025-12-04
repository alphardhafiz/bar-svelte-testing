<script>
  let data = [
    { year: 2019, population: 100 },
    { year: 2020, population: 85 },
    { year: 2021, population: 65 },
    { year: 2022, population: 45 },
    { year: 2023, population: 35 },
    { year: 2024, population: 25 },
    { year: 2025, population: 15 },
  ];

  const maxValue = Math.max(...data.map(d => d.population));
  const chartHeight = 300;
  const barWidth = 200;
  const gap = 30;

  function getBarHeight(value) {
    return (value / maxValue) * chartHeight;
  }
</script>

<div class="container">
  <div class="card">
    <h2>Populasi Penduduk per Tahun</h2>
    <p class="subtitle">Data dalam jutaan jiwa</p>
    
    <div class="chart-container" style="height: {chartHeight + 100}px">
      <svg width="100%" height={chartHeight + 100} class="chart-svg">
        <!-- Grid lines -->
        {#each [0, 25, 50, 75, 100] as percent}
          {@const y = chartHeight - (chartHeight * percent / 100)}
          <g>
            <line
              x1="0"
              y1={y}
              x2="100%"
              y2={y}
              stroke="#e2e8f0"
              stroke-width="1"
            />
            <text
              x="-10"
              y={y + 4}
              text-anchor="end"
              class="grid-label"
            >
              {Math.round(maxValue * percent / 100)}
            </text>
          </g>
        {/each}

        <!-- Bars and Bridges -->
        {#each data as item, index}
          {@const x = 50 + index * (barWidth + gap)}
          {@const barHeight = getBarHeight(item.population)}
          {@const y = chartHeight - barHeight}
          
          <g>
            <!-- Bar -->
            <rect
              x={x}
              y={y}
              width={barWidth}
              height={barHeight}
              class="bar"
              rx="3"
            />
            
            <!-- Value label on top of bar -->
            <text
              x={x + barWidth / 2}
              y={y - 8}
              text-anchor="middle"
              class="value-label"
            >
              <!-- {item.population} -->
            </text>

            <!-- Bridge to next bar - Full height polygon -->
            {#if index < data.length - 1}
              {@const nextBarHeight = getBarHeight(data[index + 1].population)}
              {@const nextY = chartHeight - nextBarHeight}
              {@const bridgeX1 = x + barWidth}
              {@const bridgeX2 = x + barWidth + gap}
              {@const points = `${bridgeX1},${y} ${bridgeX2},${nextY} ${bridgeX2},${chartHeight} ${bridgeX1},${chartHeight}`}
              
              <polygon
                points={points}
                class="bridge"
              />
            {/if}

            <!-- Year label -->
            <text
              x={x + barWidth / 2}
              y={chartHeight + 25}
              text-anchor="middle"
              class="year-label"
            >
              {item.year}
            </text>
          </g>
        {/each}
      </svg>
    </div>

    <!-- Legend -->
    <div class="legend">
      <div class="legend-item">
        <div class="legend-color bar-color"></div>
        <span>Populasi</span>
      </div>
      <div class="legend-item">
        <div class="legend-color bridge-color"></div>
        <span>Penghubung</span>
      </div>
    </div>
  </div>
</div>

<style>
  .container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    background: linear-gradient(to bottom right, #f8fafc, #f1f5f9);
    padding: 2rem;
  }

  .card {
    background: white;
    border-radius: 0.75rem;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
    padding: 2rem;
    width: 100%;
    max-width: 100rem;
  }

  h2 {
    font-size: 1.5rem;
    font-weight: bold;
    color: #1e293b;
    margin-bottom: 0.5rem;
  }

  .subtitle {
    color: #64748b;
    margin-bottom: 2rem;
  }

  .chart-container {
    position: relative;
  }

  .chart-svg {
    overflow: visible;
  }

  .grid-label {
    font-size: 0.75rem;
    fill: #64748b;
  }

  .bar {
    fill: #3b82f6;
    width: 200px;
    transition: fill 0.3s;
  }

  .bar:hover {
    fill: #2563eb;
  }

  .value-label {
    font-size: 0.875rem;
    font-weight: 600;
    fill: #334155;
  }

  .year-label {
    font-size: 0.875rem;
    font-weight: 500;
    fill: #475569;
  }

  .bridge {
    fill: #fbbf24;
    opacity: 0.6;
  }

  .legend {
    display: flex;
    justify-content: center;
    gap: 1.5rem;
    margin-top: 2rem;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .legend-color {
    width: 1rem;
    height: 1rem;
    border-radius: 0.25rem;
  }

  .bar-color {
    background-color: #3b82f6;
  }

  .bridge-color {
    background-color: #fbbf24;
  }

  .legend-item span {
    font-size: 0.875rem;
    color: #64748b;
  }
</style>