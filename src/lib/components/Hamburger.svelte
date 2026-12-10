<script lang="ts">
	import { NotebookPen, BookOpenText, LockKeyhole } from 'lucide-svelte';
	import gsap from 'gsap';
	import { tick } from 'svelte';

	const navLinks = [
		{ label: 'Blog', href: '/blog', icon: NotebookPen },
		{ label: 'Documentation', href: '/docs', icon: BookOpenText },
		{ label: 'Admin', href: '/auth/lucia', icon: LockKeyhole }
	];

	let open = $state(false);
	let navRef = $state<HTMLElement>();
	let linkRefs: HTMLElement[] = $state([]);

	async function openNav() {
		open = true;
		await tick();

		if (!open || !navRef) return;

		gsap.fromTo(
			navRef,
			{ y: -120, opacity: 0 },
			{
				y: 0,
				opacity: 1,
				duration: 0.4,
				pointerEvents: 'auto',
				ease: 'power2.out',
				overwrite: true
			}
		);

		gsap.fromTo(
			linkRefs.filter(Boolean),
			{ opacity: 0, y: 30 },
			{ opacity: 1, y: 0, duration: 0.5, stagger: 0.08, ease: 'power2.out', overwrite: true }
		);
	}

	function closeNav() {
		if (!navRef) {
			open = false;
			return;
		}

		gsap.to(navRef, {
			y: -120,
			opacity: 0,
			duration: 0.3,
			pointerEvents: 'none',
			ease: 'power2.in',
			overwrite: true,
			onComplete: () => {
				open = false;
				linkRefs = [];
			}
		});
	}

	function handleClickOutside(event: MouseEvent) {
		if (open && navRef && !navRef.contains(event.target as Node)) {
			closeNav();
		}
	}
</script>

<svelte:window on:mousedown={open ? handleClickOutside : null} />

<!-- Hamburger button (center left) -->
<button
	class=" z-[60] flex h-12 w-12 items-center justify-center rounded-full bg-gray-500/40 shadow-lg backdrop-blur-md transition-all hover:cursor-pointer hover:bg-gray-500/60 focus:outline-none"
	aria-label="Open navigation"
	onclick={openNav}
	style:display={open ? 'none' : 'flex'}
>
	<svg
		class="h-7 w-7 text-white"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		viewBox="0 0 24 24"
	>
		<path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
	</svg>
</button>

{#if open}
	<nav
		bind:this={navRef}
		class="fixed top-0 left-0 z-[70] flex w-screen flex-col gap-4 border-b-2 border-gray-400/20 bg-[#1d232a] bg-clip-padding p-4 shadow-xl"
	>
		<!-- Close button -->
		<button
			class="absolute top-2 right-4 z-10 flex h-8 w-8 items-center justify-center rounded-full bg-gray-500/40 hover:bg-gray-500/60 focus:outline-none"
			aria-label="Close navigation"
			onclick={closeNav}
		>
			<svg
				class="h-5 w-5 text-white"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				viewBox="0 0 24 24"
			>
				<path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
			</svg>
		</button>

		{#each navLinks as link, i}
			{@const Icon = link.icon}
			<a
				href={link.href}
				class="flex items-center rounded-xl px-3 py-2 text-white/80 transition-all duration-200 hover:text-purple-500"
				title={link.label}
				bind:this={linkRefs[i]}
				onclick={closeNav}
			>
				<Icon size={24} class="mb-1" aria-hidden="true" />
				<span class="text-md pl-2 font-semibold tracking-wide">{link.label}</span>
			</a>
		{/each}
	</nav>
{/if}

<style>
	nav {
		font-family: 'GT Walsheim Pro';
	}
</style>
