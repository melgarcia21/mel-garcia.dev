<script lang="ts">
	import { onMount } from 'svelte';
	export let currentPath: string;

	const navLinks = [
		{ href: '#about', text: 'About' },
		{ href: '#expertise', text: 'Expertise' },
		{
			href: '#hero',
			text: 'Homepage',
			isLogo: true,
			logoSrc: { active: '/logo/MG-Logo.svg', inactive: '/logo/MG-Logo_Inactive.svg' }
		},
		{ href: '#projects', text: 'Projects' },
		{ href: '#experience', text: 'Work' }
	];

	let visible = true;
	let lastScrollY = 0;
	let activeSection = 'hero';

	onMount(() => {
		const handleScroll = () => {
			const currentScrollY = window.scrollY;

			if (currentScrollY > lastScrollY && currentScrollY > 100) { 
				visible = false;
			} else {
				visible = true;
			}
			
			lastScrollY = currentScrollY <= 0 ? 0 : currentScrollY;
		};

		const handleMouseMove = (event: MouseEvent) => {
			if (event.clientY < 50) {
				visible = true;
			}
		};

		const observerOptions = {
			root: null,
			rootMargin: '-20% 0px -70% 0px',
			threshold: 0
		};

		const observer = new IntersectionObserver((entries) => {
			entries.forEach(entry => {
				if (entry.isIntersecting) {
					activeSection = entry.target.id;
				}
			});
		}, observerOptions);

		const sections = ['hero', 'about', 'expertise', 'projects', 'experience', 'education'];
		sections.forEach(id => {
			const el = document.getElementById(id);
			if (el) observer.observe(el);
		});

		window.addEventListener('scroll', handleScroll, { passive: true });
		window.addEventListener('mousemove', handleMouseMove, { passive: true });

		return () => {
			window.removeEventListener('scroll', handleScroll);
			window.removeEventListener('mousemove', handleMouseMove);
			observer.disconnect();
		};
	});
</script>

<nav
	class="fixed top-0 left-0 right-0 z-50 p-[10px] transition-transform duration-300 ease-in-out"
	class:translate-y-0={visible}
	class:-translate-y-full={!visible}
>
	<div
		class="container mx-auto max-w-xl rounded-[8px] border border-gray-800 bg-black/60 p-4 backdrop-blur-md"
	>
		<div class="flex items-center justify-center gap-6 md:gap-10">
			{#each navLinks as link}
				{@const href = currentPath === '/' ? link.href : '/' + link.href}
				{@const isActive = activeSection === link.href.replace('#', '')}
				<a
					{href}
					class="font-jetbrains-mono text-sm md:text-lg transition-colors duration-200"
					class:text-white={isActive}
					class:text-gray-400={!isActive}
					class:hover:text-white={!isActive}
				>
					{#if link.isLogo}
						<img
							src={isActive ? link.logoSrc.active : link.logoSrc.inactive}
							alt={link.text}
							class="h-8 w-auto"
						/>
					{:else}
						{link.text}
					{/if}
				</a>
			{/each}
		</div>
	</div>
</nav>

<style>
	.font-jetbrains-mono {
		font-family: 'JetBrains Mono', monospace;
	}
</style>
