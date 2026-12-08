<!--
  Shared link/button. Renders <a> when `href` is given, <button> otherwise;
  both share the same default style.
  Custom properties: --button-padding (default 0).
-->
<script lang="ts">
  import type {
    HTMLAnchorAttributes,
    HTMLButtonAttributes
  } from 'svelte/elements';

  type Props =
    | (HTMLAnchorAttributes & { href: string })
    | (HTMLButtonAttributes & { href?: undefined });

  let props: Props = $props();
</script>

{#if props.href !== undefined}
  {@const { children, class: className, ...rest } = props}
  <a {...rest} class={['button', className]}>{@render children?.()}</a>
{:else}
  {@const { children, class: className, ...rest } = props}
  <button type="button" {...rest} class={['button', className]}>
    {@render children?.()}
  </button>
{/if}

<style>
  .button {
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-2xs);
    padding: var(--button-padding, 0);
    border: none;
    font: inherit;
    line-height: inherit;
    text-decoration: none;
    color: var(--color-text);
    background: transparent;
    cursor: pointer;

    @media (any-hover) {
      &:hover {
        color: var(--color-on-accent);
        background: var(--color-accent);
      }
    }
  }
</style>
