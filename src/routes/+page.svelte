<script lang="ts">
  import TurkeyMap from '$lib/components/TurkeyMap.svelte';
  import SidePanel from '$lib/components/SidePanel.svelte';
  import InfoPanel from '$lib/components/InfoPanel.svelte';
  import DraggableShape from '$lib/components/DraggableShape.svelte';

  let showCityNames = false;
  let selectedCities = [];
  let cityColors = {};
  let shapes = [];
  let mapContainer;

  function handleSelectionChange(event) {
    selectedCities = event.detail;
  }

  function handleColorChange(event) {
    const { cities, color } = event.detail;
    cities.forEach(city => {
      cityColors[city] = color;
    });
    cityColors = { ...cityColors };
  }

  function handleAddShape(event) {
    shapes = [...shapes, { shape: event.detail, x: 100, y: 100 }];
  }

  function exportPNG() {
    const svgElement = mapContainer.querySelector('svg');
    const svgString = new XMLSerializer().serializeToString(svgElement);
    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d');
    const img = new Image();

    const svgBlob = new Blob([svgString], { type: 'image/svg+xml;charset=utf-8' });
    const url = URL.createObjectURL(svgBlob);

    img.onload = () => {
      canvas.width = img.width;
      canvas.height = img.height;
      ctx.drawImage(img, 0, 0);
      const pngUrl = canvas.toDataURL('image/png');
      const a = document.createElement('a');
      a.href = pngUrl;
      a.download = 'turkey-map.png';
      a.click();
      URL.revokeObjectURL(url);
    };
    img.src = url;
  }
</script>

<SidePanel bind:showCityNames on:addShape={handleAddShape} on:exportPNG={exportPNG} />
<main bind:this={mapContainer}>
  <TurkeyMap
    {showCityNames}
    {cityColors}
    bind:selectedCities
    on:selectionChange={handleSelectionChange}
  />
  {#each shapes as shape, i}
    <DraggableShape bind:x={shape.x} bind:y={shape.y} shape={shape.shape} />
  {/each}
</main>
<InfoPanel {selectedCities} on:colorChange={handleColorChange} />

<style>
  main {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin-left: 220px;
    margin-right: 220px;
  }
</style>
