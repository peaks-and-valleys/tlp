<script lang="ts">
  import type { Snippet } from 'svelte';
  import type { LayoutData } from './$types';

  let { children }: { data: LayoutData; children: Snippet } = $props();
</script>

<div class="wrapper">
  <main>
    {@render children()}
  </main>
</div>

<style>
  .wrapper {
    display: flex;
    flex-direction: column;
    min-block-size: 100vb;
    min-block-size: 100dvb;
  }

  main {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
  }
</style>
