<script lang="ts">
	import { page } from '$app/state';
	import { resolve } from '$app/paths';
	import type { RouteId } from '$app/types';

	const navItems = [
		{
			group: 'Trabajo',
			items: [
				{
					label: 'Nueva cotización',
					href: '/Nueva-cotizacion',
					icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 5h9a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V8l5-3z"/><path d="M9 5v3H4"/></svg>`
				},
				{
					label: 'Cotizaciones',
					href: '/Cotizaciones',
					icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M3 10h18"/></svg>`
				},
				{
					label: 'Catálogo',
					href: '/Catalogo',
					icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 6h16M4 12h16M4 18h10"/></svg>`
				}
			]
		},
		{
			group: 'Sistema',
			items: [
				{
					label: 'Ajustes',
					href: '/Ajustes',
					icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.7 1.7 0 0 0 .3 1.8l.1.1a2 2 0 1 1-2.8 2.8l-.1-.1a1.7 1.7 0 0 0-1.8-.3 1.7 1.7 0 0 0-1 1.5V21a2 2 0 0 1-4 0v-.1a1.7 1.7 0 0 0-1-1.5 1.7 1.7 0 0 0-1.8.3l-.1.1a2 2 0 1 1-2.8-2.8l.1-.1a1.7 1.7 0 0 0 .3-1.8 1.7 1.7 0 0 0-1.5-1H3a2 2 0 0 1 0-4h.1a1.7 1.7 0 0 0 1.5-1 1.7 1.7 0 0 0-.3-1.8l-.1-.1a2 2 0 1 1 2.8-2.8l.1.1a1.7 1.7 0 0 0 1.8.3H9a1.7 1.7 0 0 0 1-1.5V3a2 2 0 0 1 4 0v.1a1.7 1.7 0 0 0 1 1.5 1.7 1.7 0 0 0 1.8-.3l.1-.1a2 2 0 1 1 2.8 2.8l-.1.1a1.7 1.7 0 0 0-.3 1.8V9a1.7 1.7 0 0 0 1.5 1H21a2 2 0 0 1 0 4h-.1a1.7 1.7 0 0 0-1.5 1z"/></svg>`
				}
			]
		}
	];

	$effect(() => {
		// reactive to page changes — no-op, just tracks $page.url
		void page.url.pathname;
	});
</script>

<aside class="sidebar">
	<!-- Brand -->
	<div class="brand">
		<div class="brand-mark">a</div>
		<div>
			<div class="brand-name">Aluval</div>
			<div class="brand-sub">Cotizador</div>
		</div>
	</div>

	<!-- Nav -->
	<nav class="nav">
		{#each navItems as section (section.group)}
			<div class="nav-group">{section.group}</div>
			{#each section.items as item (item.href)}
				<a href={resolve(item.href as RouteId)} class="nav-item" class:active={page.url.pathname.startsWith(item.href)}>
					<!-- eslint-disable-next-line svelte/no-at-html-tags -->
					{@html item.icon}
					{item.label}
				</a>
			{/each}
		{/each}
	</nav>
</aside>

<style>
	.sidebar {
		display: flex;
		flex-direction: column;
		height: 100%;
		gap: 2px;
		padding: 22px 18px;
	}

	/* Brand */
	.brand {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 4px 6px 22px;
	}
	.brand-mark {
		width: 28px;
		height: 28px;
		border-radius: 8px;
		background: oklch(0.22 0.005 80);
		display: grid;
		place-items: center;
		color: #fff;
		font-family: 'Instrument Serif', 'Times New Roman', serif;
		font-style: italic;
		font-size: 18px;
		letter-spacing: -0.02em;
		flex-shrink: 0;
	}
	.brand-name {
		font-weight: 600;
		letter-spacing: -0.01em;
		font-size: 15px;
		color: oklch(0.22 0.005 80);
		line-height: 1.2;
	}
	.brand-sub {
		color: oklch(0.56 0.006 80);
		font-size: 11px;
		margin-top: 1px;
		letter-spacing: 0.04em;
		text-transform: uppercase;
	}

	/* Nav */
	.nav {
		display: flex;
		flex-direction: column;
		gap: 2px;
		flex: 1;
	}
	.nav-group {
		padding: 10px 6px 6px;
		color: oklch(0.56 0.006 80);
		font-size: 11px;
		letter-spacing: 0.08em;
		text-transform: uppercase;
	}
	.nav-item {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 8px 10px;
		border-radius: 8px;
		color: oklch(0.4 0.006 80);
		cursor: pointer;
		font-size: 13.5px;
		text-decoration: none;
		transition: background 0.12s;
	}
	.nav-item :global(svg) {
		width: 16px;
		height: 16px;
		color: oklch(0.56 0.006 80);
		flex-shrink: 0;
	}
	.nav-item:hover {
		background: oklch(0.965 0.008 80);
	}
	.nav-item.active {
		background: #ffffff;
		color: oklch(0.22 0.005 80);
		box-shadow:
			0 1px 0 oklch(0.88 0.005 80 / 0.6),
			0 1px 2px oklch(0 0 0 / 0.04);
		font-weight: 500;
	}
	.nav-item.active :global(svg) {
		color: oklch(0.22 0.005 80);
	}
</style>
