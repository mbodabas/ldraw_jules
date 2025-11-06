<script lang="ts">
  import { createEventDispatcher } from 'svelte';
  import turkeyGeo from '$lib/tr-cities.json';
  export let showCityNames = false;
  export let selectedCities = [];
  export let cityColors = {};

  const dispatch = createEventDispatcher();

  function getPathData(city) {
    const { type, coordinates } = city.geometry;
    if (type === 'Polygon') {
      return coordinates.map(ring =>
        ring.map((point, i) =>
          i === 0 ? `M${point[0]},${point[1]}` : `L${point[0]},${point[1]}`
        ).join(' ')
      ).join(' ');
    } else if (type === 'MultiPolygon') {
      return coordinates.map(polygon =>
        polygon.map(ring =>
          ring.map((point, i) =>
            i === 0 ? `M${point[0]},${point[1]}` : `L${point[0]},${point[1]}`
          ).join(' ')
        ).join(' ')
      ).join(' ');
    }
    return '';
  }

  const getCentroid = (rings) => {
    const points = rings[0];
    if (!points || points.length === 0) return { x: 0, y: 0 };
    const sum = points.reduce((acc, point) => {
      acc[0] += point[0];
      acc[1] += point[1];
      return acc;
    }, [0, 0]);
    return { x: sum[0] / points.length, y: sum[1] / points.length };
  }

  const handleCityClick = (e, city) => {
    const cityName = city.properties.name;
    const index = selectedCities.indexOf(cityName);

    if (e.shiftKey) {
      if (index > -1) {
        selectedCities = selectedCities.filter(c => c !== cityName);
      } else {
        selectedCities = [...selectedCities, cityName];
      }
    } else {
      selectedCities = index > -1 && selectedCities.length === 1 ? [] : [cityName];
    }

    dispatch('selectionChange', selectedCities);
  };

  function getFillColor(cityName) {
    if (cityColors[cityName]) {
      return cityColors[cityName];
    }
    return selectedCities.includes(cityName) ? '#4a90e2' : '#ccc';
  }
</script>

<svg width="100%" height="100%" viewBox="0 0 1000 500">
  {#each turkeyGeo.features as city}
    {@const centroid = getCentroid(city.geometry.type === 'Polygon' ? city.geometry.coordinates : city.geometry.coordinates[0])}
    <g on:click={(e) => handleCityClick(e, city)}>
      <path
        d={getPathData(city)}
        fill={getFillColor(city.properties.name)}
        stroke="#fff"
        stroke-width="0.5"
      >
        <title>{city.properties.name}</title>
      </path>
      {#if showCityNames}
        <text
          x={centroid.x}
          y={centroid.y}
          text-anchor="middle"
          alignment-baseline="middle"
          font-size="8"
          fill="#333"
          class="city-name"
        >
          {city.properties.name}
        </text>
      {/if}
    </g>
  {/each}
</svg>

<style>
  path:hover {
    fill: #a288a6;
  }
  .city-name {
    pointer-events: none;
  }
</style>
