<!-- src/components/ui/TechIconCard.svelte -->
<script lang="ts">
  export let tech: string;

  const iconPath = `/icons/${tech.replace(/\s+/g, "")}.svg`;

  const handleIconError = (e: Event) => {
    const target = e.currentTarget as HTMLImageElement;
    target.style.display = "none";
  };
</script>

<div
  class="
    flex items-center gap-2 font-medium font-mono
    bg-slate-700/5 dark:bg-slate-100/5
    text-slate-800 dark:text-slate-400
    rounded-sm px-2 py-1 text-xs
    md:px-3 md:py-1.5 md:text-sm 
  "
>
  <img
    src={iconPath}
    alt="{tech} icon"
    class="w-3.5 h-3.5 md:w-5 md:h-5"
    loading="lazy"
    on:error={handleIconError}
  />
  <span>{tech}</span>
</div>