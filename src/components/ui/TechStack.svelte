<!-- src/components/ui/TechStackSection.svelte -->
<script lang="ts">
  import TechIconCard from './TechIconCard.svelte';

  export let title: string;
  export let techList: string[];

  export let layout: 'row' | 'wrap' = 'row';
</script>

<!-- This component will only render if there are items in the list -->
{#if techList && techList.length > 0}
  <div>
    <h3 class="text-sm font-semibold text-gray-300/80 mask-b-from-25% mb-2">{title}</h3>

    <div
      class="flex gap-2"
      class:flex-wrap={layout === 'wrap'}
    >
      {#each techList as tech (tech)}
        <TechIconCard {tech} />
      {/each}
    </div>
  </div>
{/if}