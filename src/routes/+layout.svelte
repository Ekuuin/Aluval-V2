<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import NavBar from '$lib/components/ui/NavBar.svelte';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div class="app-shell">
	<NavBar />
	<main>
		{@render children()}
	</main>
</div>

<style>
	.app-shell {
		display: grid;
		grid-template-columns: 220px 1fr;
		min-height: 100vh;
		background: oklch(0.975 0.004 80);
		font-family:
			'Inter Variable',
			-apple-system,
			BlinkMacSystemFont,
			sans-serif;
		font-size: 14px;
		line-height: 1.45;
		-webkit-font-smoothing: antialiased;
	}

	/* Only the left NavBar aside — direct child of app-shell */
	.app-shell > :global(aside.sidebar) {
		background: oklch(0.975 0.004 80);
		border-right: 1px solid oklch(0.915 0.004 80);
		position: sticky;
		top: 0;
		height: 100vh;
		overflow-y: auto;
	}

	main {
		background: oklch(0.985 0.003 80);
		overflow-y: auto;
		height: 100vh;
	}
</style>
