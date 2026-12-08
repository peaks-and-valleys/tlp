<script lang="ts">
  import { onMount } from 'svelte';
  import { MediaQuery } from 'svelte/reactivity';

  type Choice = 'play' | 'pause';

  const STORAGE_KEY = 'tlp:bg-video';

  const sources = [1, 2, 3, 4, 5].map((n) => {
    const base = `/images/index/vis-${String(n).padStart(2, '0')}`;
    return { video: `${base}.mp4`, still: `${base}.webp` };
  });

  const reducedMotion = new MediaQuery('prefers-reduced-motion: reduce');

  let picked = $state<number | undefined>();
  let choice = $state<Choice | null>(null);
  let isPlaying = $state(false);
  let videoEl: HTMLVideoElement | undefined;

  const source = $derived(picked === undefined ? undefined : sources[picked]);
  const wantPlay = $derived(
    choice ? choice === 'play' : !reducedMotion.current
  );

  onMount(() => {
    try {
      const stored = localStorage.getItem(STORAGE_KEY);
      if (stored === 'play' || stored === 'pause') choice = stored;
    } catch {
      // Storage unavailable: fall back to the reduced-motion default.
    }
    picked = Math.floor(Math.random() * sources.length);
  });

  function apply(node: HTMLVideoElement | undefined, play: boolean) {
    if (play) node?.play().catch(() => {});
    else node?.pause();
  }

  // Re-runs whenever `wantPlay` changes (e.g. the reduced-motion setting).
  function playback(node: HTMLVideoElement) {
    videoEl = node;
    apply(node, wantPlay);
  }

  function toggle() {
    choice = isPlaying ? 'pause' : 'play';
    // Called directly so it also works when autoplay was blocked and
    // `wantPlay` did not change; the click counts as a user gesture.
    apply(videoEl, choice === 'play');
    try {
      localStorage.setItem(STORAGE_KEY, choice);
    } catch {
      // Ignore: the choice still applies for this visit.
    }
  }
</script>

{#if source}
  <!-- The poster is the still fallback: it shows while loading, when
       loading fails or autoplay is blocked, and when paused before the first
       play. preload="none" keeps reduced-motion visitors from downloading the
       video unless they press play. -->
  <video
    src={source.video}
    poster={source.still}
    {@attach playback}
    muted
    loop
    playsinline
    preload={wantPlay ? 'auto' : 'none'}
    disablepictureinpicture
    aria-hidden="true"
    tabindex="-1"
    onplay={() => (isPlaying = true)}
    onpause={() => (isPlaying = false)}
  ></video>

  <button
    type="button"
    class="toggle"
    aria-label={isPlaying ? 'Pause background video' : 'Play background video'}
    onclick={toggle}
  >
    <!-- SVG icons are sourced from Tabler Icons -->
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="24"
      height="24"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="1.5"
      stroke-linecap="round"
      stroke-linejoin="round"
      class="icon"
      aria-hidden="true"
    >
      <path stroke="none" d="M0 0h24v24H0z" fill="none" />
      {#if isPlaying}
        <path
          d="M6 6a1 1 0 0 1 1 -1h2a1 1 0 0 1 1 1v12a1 1 0 0 1 -1 1h-2a1 1 0 0 1 -1 -1z"
        />
        <path
          d="M14 6a1 1 0 0 1 1 -1h2a1 1 0 0 1 1 1v12a1 1 0 0 1 -1 1h-2a1 1 0 0 1 -1 -1z"
        />
      {:else}
        <path d="M7 4v16l13 -8z" />
      {/if}
    </svg>
  </button>
{/if}

<style>
  video {
    position: fixed;
    inset: 0;
    z-index: 0;
    inline-size: 100%;
    block-size: 100%;
    object-fit: cover;
    pointer-events: none;
    mix-blend-mode: screen;
    opacity: 40%;
  }

  .toggle {
    position: fixed;
    inset-block-end: var(--spacing-s);
    inset-inline-end: var(--spacing-s);
    z-index: 2;
    padding: var(--spacing-xxs);
    border: none;
    line-height: 0;
    color: var(--c-secondary);
    background: transparent;
    cursor: pointer;

    @media (any-hover) {
      &:hover {
        color: var(--c-primary);
      }
    }

    &:focus-visible {
      outline: 2px solid var(--c-primary);
      outline-offset: 2px;
    }

    .icon {
      inline-size: var(--text-xl);
      block-size: var(--text-xl);
    }
  }
</style>
