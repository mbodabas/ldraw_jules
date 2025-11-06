<script lang="ts">
  import { createEventDispatcher } from 'svelte';
  export let selectedCities = [];
  let notes = '';
  let groupColor = '#ff0000'; // Default color

  const dispatch = createEventDispatcher();

  function handleColorChange() {
    dispatch('colorChange', { cities: selectedCities, color: groupColor });
  }
</script>

<div class="info-panel">
  <h3>Selected Cities</h3>
  {#if selectedCities.length > 0}
    <ul>
      {#each selectedCities as city}
        <li>{city}</li>
      {/each}
    </ul>
    <div class="color-picker">
      <label for="group-color">Group Color:</label>
      <input type="color" id="group-color" bind:value={groupColor} on:input={handleColorChange} />
    </div>
    <textarea bind:value={notes} placeholder="Add notes for this group..."></textarea>
  {:else}
    <p>Click on a city to select it. Hold Shift to select multiple cities.</p>
  {/if}
</div>

<style>
  .info-panel {
    position: fixed;
    top: 0;
    right: 0;
    width: 200px;
    height: 100%;
    background-color: #f0f0f0;
    padding: 1rem;
    box-shadow: -2px 0 5px rgba(0, 0, 0, 0.1);
    display: flex;
    flex-direction: column;
  }
  ul {
    list-style-type: none;
    padding: 0;
    margin: 0;
    max-height: 200px;
    overflow-y: auto;
  }
  li {
    margin-bottom: 0.5rem;
  }
  .color-picker {
    margin-top: 1rem;
    display: flex;
    align-items: center;
  }
  .color-picker label {
    margin-right: 0.5rem;
  }
  textarea {
    width: 100%;
    height: 150px;
    margin-top: 1rem;
    resize: vertical;
  }
</style>
