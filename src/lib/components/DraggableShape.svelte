<script lang="ts">
  export let x = 50;
  export let y = 50;
  export let shape = '▲'; // Default to a triangle for mountains

  let dragging = false;
  let offsetX, offsetY;

  function onMouseDown(event) {
    dragging = true;
    offsetX = event.clientX - x;
    offsetY = event.clientY - y;
    window.addEventListener('mousemove', onMouseMove);
    window.addEventListener('mouseup', onMouseUp);
  }

  function onMouseMove(event) {
    if (dragging) {
      x = event.clientX - offsetX;
      y = event.clientY - offsetY;
    }
  }

  function onMouseUp() {
    dragging = false;
    window.removeEventListener('mousemove', onMouseMove);
    window.removeEventListener('mouseup', onMouseUp);
  }
</script>

<div
  class="draggable-shape"
  style="left: {x}px; top: {y}px;"
  on:mousedown={onMouseDown}
>
  {shape}
</div>

<style>
  .draggable-shape {
    position: absolute;
    cursor: move;
    font-size: 2rem;
    user-select: none;
  }
</style>
