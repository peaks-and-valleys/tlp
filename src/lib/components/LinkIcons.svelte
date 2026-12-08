<script lang="ts">
  import Button from './Button.svelte';
</script>

<!-- SVG icons are sourced from Tabler Icons -->
<ul class="content" aria-label="External links">
  <li>
    <Button
      href="https://tohlpeaks.bandcamp.com/"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-bandcamp"
      >
        <title id="icon-title-bandcamp">Bandcamp</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path d="M8.5 6h13.5l-7 12h-13z" />
      </svg>
    </Button>
  </li>
  <li>
    <Button
      href="https://shop.tohlpeaks.party/"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-shop"
      >
        <title id="icon-title-shop">Merchandise Shop</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path
          d="M6.331 8h11.339a2 2 0 0 1 1.977 2.304l-1.255 8.152a3 3 0 0 1 -2.966 2.544h-6.852a3 3 0 0 1 -2.965 -2.544l-1.255 -8.152a2 2 0 0 1 1.977 -2.304"
        /><path d="M9 11v-5a3 3 0 0 1 6 0v5" />
      </svg>
    </Button>
  </li>
  <li>
    <Button
      href="https://soundcloud.com/tohlpeaks"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-soundcloud"
      >
        <title id="icon-title-soundcloud">SoundCloud</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path
          d="M17 11h1c1.38 0 3 1.274 3 3c0 1.657 -1.5 3 -3 3l-6 0v-10c3 0 4.5 1.5 5 4z"
        /><path d="M9 8l0 9" /><path d="M6 17l0 -7" /><path d="M3 16l0 -2" />
      </svg>
    </Button>
  </li>
  <li>
    <Button
      href="https://www.youtube.com/@tohlpeaks"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-youtube"
      >
        <title id="icon-title-youtube">YouTube</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path
          d="M2 8a4 4 0 0 1 4 -4h12a4 4 0 0 1 4 4v8a4 4 0 0 1 -4 4h-12a4 4 0 0 1 -4 -4v-8z"
        /><path d="M10 9l5 3l-5 3z" />
      </svg>
    </Button>
  </li>
  <li>
    <Button
      href="https://bsky.app/profile/tohlpeaks.party"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        role="img"
        aria-labelledby="icon-title-bluesky"
        class="icon"
      >
        <title id="icon-title-bluesky">Bluesky</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path
          d="M6.335 5.144c-1.654 -1.199 -4.335 -2.127 -4.335 .826c0 .59 .35 4.953 .556 5.661c.713 2.463 3.13 2.75 5.444 2.369c-4.045 .665 -4.889 3.208 -2.667 5.41c1.03 1.018 1.913 1.59 2.667 1.59c2 0 3.134 -2.769 3.5 -3.5c.333 -.667 .5 -1.167 .5 -1.5c0 .333 .167 .833 .5 1.5c.366 .731 1.5 3.5 3.5 3.5c.754 0 1.637 -.571 2.667 -1.59c2.222 -2.203 1.378 -4.746 -2.667 -5.41c2.314 .38 4.73 .094 5.444 -2.369c.206 -.708 .556 -5.072 .556 -5.661c0 -2.953 -2.68 -2.025 -4.335 -.826c-2.293 1.662 -4.76 5.048 -5.665 6.856c-.905 -1.808 -3.372 -5.194 -5.665 -6.856z"
        />
      </svg>
    </Button>
  </li>
  <li>
    <Button
      href="https://x.com/tohlpeaks"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-x"
      >
        <title id="icon-title-x">X (Twitter)</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path d="M4 4l11.733 16h4.267l-11.733 -16l-4.267 0" /><path
          d="M4 20l6.768 -6.768m2.46 -2.46l6.772 -6.772"
        />
      </svg>
    </Button>
  </li>

  <li>
    <Button
      href="https://www.instagram.com/tohlpeaks"
      rel="external noopener noreferrer"
      target="_blank"
      --button-padding="var(--spacing-xs)"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="icon"
        role="img"
        aria-labelledby="icon-title-instagram"
      >
        <title id="icon-title-instagram">Instagram</title><path
          stroke="none"
          d="M0 0h24v24H0z"
          fill="none"
        /><path
          d="M4 8a4 4 0 0 1 4 -4h8a4 4 0 0 1 4 4v8a4 4 0 0 1 -4 4h-8a4 4 0 0 1 -4 -4z"
        /><path d="M9 12a3 3 0 1 0 6 0a3 3 0 0 0 -6 0" /><path
          d="M16.5 7.5v.01"
        />
      </svg>
    </Button>
  </li>
</ul>

<style>
  .content {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
    list-style: none;
    gap: var(--spacing-2xs);
    padding: 0;
    margin: 0;
    line-height: 0;

    .icon {
      inline-size: var(--text-2xl);
      block-size: 100%;
      stroke-width: 1.5;
    }
  }
</style>
