<script lang="ts">
  import { createEventDispatcher } from 'svelte';
  export let showCityNames = false;
  const dispatch = createEventDispatcher();
</script>

<div class="side-panel">
  <h2>Tools</h2>
  <label>
    <input type="checkbox" bind:checked={showCityNames} />
    Show City Names
  </label>

  <div class="shape-controls">
    <h4>Add Shapes</h4>
    <button on:click={() => dispatch('addShape', '▲')}>Add Mountain</button>
    <button on:click={() => dispatch('addShape', '⛏️')}>Add Mine</button>
  </div>

  <div class="export-controls">
    <h4>Export</h4>
    <button on:click={() => dispatch('exportPNG')}>Export as PNG</button>
  </div>
</div>

<style>
  .side-panel {
    position: fixed;
    top: 0;
    left: 0;
    width: 200px;
    height: 100%;
    background-color: #f0f0f0;
    padding: 1rem;
    box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1);
  }
</style>
