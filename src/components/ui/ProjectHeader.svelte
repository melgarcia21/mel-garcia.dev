<!-- src/components/ui/ProjectHeader.svelte -->
<script lang="ts">
  import type { Project } from "../../data/projects";
  import ProjectCarousel from "./ProjectCarousel.svelte";
  // Import the new reusable component
  import TechStackSection from "./TechStack.svelte";

  export let project: Project;

  // --- This logic remains the same ---
  const techDefinitions = {
    language: ["TypeScript", "JavaScript", "PHP", "Python", "Dart", "CSharp"],
    frontend: ["Next.js", "React", "Astro", "Svelte", "Flutter", "React Native"],
    backend: ["Node.js", "Express.js", "Laravel", ".NET Core", "Firebase"],
    database: ["MongoDB", "Mongoose", "MySQL", "PostgreSQL"],
    styling: ["Tailwind CSS"],
    integration: ["OpenAI", "Vapi", "Google Gemini", "JSON"],
    tooling: ["Vercel", "AWS", "Docker", "Postman", "Git"],
  };

  function getTechFor(category: keyof typeof techDefinitions): string[] {
    if (!project || !project.techStack) return [];
    return project.techStack.filter((tech) =>
      techDefinitions[category]?.includes(tech)
    );
  }

  $: technologySuite = {
    language: getTechFor("language"),
    framework: getTechFor("frontend"),
    styling: getTechFor("styling"),
    frontend: getTechFor("frontend"),
    backend: getTechFor("backend"),
    database: getTechFor("database"),
    integration: getTechFor("integration"),
  };
</script>

<!-- Main Header Section -->
<div class="flex flex-col md:flex-row md:gap-8">
  <!-- Left Column: Title and Carousel -->
  <div class="w-full md:w-3/4 lg:w-4/5">
    <header class="mb-8">
      <h1 class="text-4xl md:text-5xl font-bold text-blue-400 mb-2">
        {project.title}
      </h1>
      <p class="text-lg text-gray-400 max-w-4xl">{project.description}</p>
    </header>
    <ProjectCarousel media={project.media} />
  </div>

  <!-- Right Column: Tech Stack Sidebar (Now much cleaner) -->
  <aside class="w-full md:w-1/4 lg:w-1/5 mt-8 md:mt-0">
    <div class="space-y-6">
      {#if project.category === "Website"}
        <TechStackSection title="Language" techList={technologySuite.language} />
        <TechStackSection title="Framework" techList={technologySuite.framework} />
        <TechStackSection title="Styling" techList={technologySuite.styling} />
      {:else}
        <!-- For Web App, Mobile, and Desktop -->
        <TechStackSection title="Frontend" techList={technologySuite.frontend} />
        <TechStackSection title="Backend" techList={technologySuite.backend} />
        <TechStackSection title="Database" techList={technologySuite.database} />
        <TechStackSection title="Integration" techList={technologySuite.integration} />
      {/if}

      <!-- The 'Features' section uses the 'wrap' layout prop -->
      <TechStackSection title="Features" techList={project.features} layout="wrap" />
    </div>
  </aside>
</div>