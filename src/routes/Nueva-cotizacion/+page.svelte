<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import {
		Search,
		Plus,
		Eye,
		Save,
		Copy,
		Pencil,
		Trash2,
		ChevronRight,
		FileText,
		MessageCircle,
		Mail
	} from '@lucide/svelte';
	import ModalNewProduct from '$lib/components/ui/modalNewProduct.svelte';

	// ── Seed data ──────────────────────────────────────
	let products = $state([
		{
			id: 1,
			type: 'Ventana corrediza',
			ubicacion: 'Sala',
			ancho: 1.8,
			alto: 1.2,
			cristal: '6mm templado',
			perfil: '3" Línea española',
			color: 'Blanco',
			cantidad: 1,
			precio: 3200,
			adicionales: ['Mosquitero', 'Cerradura de seguridad'],
			notas: 'Muro de tabique, instalar a 0.9m del piso.'
		},
		{
			id: 2,
			type: 'Ventana abatible',
			ubicacion: 'Recámara principal',
			ancho: 0.9,
			alto: 1.1,
			cristal: '6mm templado',
			perfil: '3" Línea española',
			color: 'Negro',
			cantidad: 2,
			precio: 2450,
			adicionales: ['Mosquitero'],
			notas: ''
		},
		{
			id: 3,
			type: 'Ventana fija',
			ubicacion: 'Baño',
			ancho: 0.6,
			alto: 0.8,
			cristal: 'Esmerilado',
			perfil: '2" Serie económica',
			color: 'Blanco',
			cantidad: 1,
			precio: 1250,
			adicionales: [],
			notas: 'Cristal esmerilado para privacidad.'
		},
		{
			id: 4,
			type: 'Puerta corrediza',
			ubicacion: 'Jardín',
			ancho: 2.4,
			alto: 2.1,
			cristal: '9mm templado',
			perfil: '4" Línea europea',
			color: 'Bronce',
			cantidad: 1,
			precio: 8900,
			adicionales: ['Cerradura de seguridad', 'Manija reforzada', 'Instalación'],
			notas: 'Acceso principal al jardín.'
		}
	]);

	// ── Derived totals ──────────────────────────────────
	const fmt = (n: number) => n.toLocaleString('es-MX', { style: 'currency', currency: 'MXN' });
	const subtotal = $derived(
		products.reduce((suma, producto) => suma + producto.precio * producto.cantidad, 0)
	);
	const iva = $derived(subtotal * 0.16);
	const total = $derived(subtotal + iva);
	const itemCount = $derived(products.reduce((suma, producto) => suma + producto.cantidad, 0));

	// ── Actions ─────────────────────────────────────────
	function removeProduct(id: number) {
		products = products.filter((p) => p.id !== id);
	}
	function duplicate(id: number) {
		const producto = products.find((x) => x.id === id);
		if (!producto) return;
		const copy = { ...producto, id: Date.now(), adicionales: [...producto.adicionales] };
		const idx = products.indexOf(producto);
		products = [...products.slice(0, idx + 1), copy, ...products.slice(idx + 1)];
	}
	function updateQty(id: number, val: string) {
		products = products.map((p) =>
			p.id === id ? { ...p, cantidad: Math.max(1, parseInt(val) || 1) } : p
		);
	}

	// ── Wizard modal state ───────────────────────────────
	let wizardOpen = $state(false);

	// ── PDF Preview modal ─────────────────────────────────
	let pdfOpen = $state(false);
	let pdfGenerating = $state(false);

	async function downloadPDF() {
		if (pdfGenerating) return;
		pdfGenerating = true;
		try {
			// Import dynamically to avoid SSR issues
			const [{ default: jsPDF }, { default: html2canvas }] = await Promise.all([
				import('jspdf'),
				import('html2canvas')
			]);

			const element = document.querySelector('.pdf-page') as HTMLElement;
			if (!element) return;

			// Render at 2× for sharp output
			// html2canvas doesn't support oklch() — patch the clone's CSS before capture
			const canvas = await html2canvas(element, {
				scale: 2,
				useCORS: true,
				logging: false,
				onclone: (clonedDoc: Document) => {
					// ── 1. Override CSS custom properties on :root ────────────
					const root = clonedDoc.documentElement;
					root.style.setProperty('--bg', '#f9f8f6');
					root.style.setProperty('--bg-soft', '#f6f4f1');
					root.style.setProperty('--card', '#ffffff');
					root.style.setProperty('--tint', '#f3f0ec');
					root.style.setProperty('--ink', '#2c2b28');
					root.style.setProperty('--ink-2', '#565048');
					root.style.setProperty('--ink-3', '#7e7368');
					root.style.setProperty('--ink-4', '#a89e94');
					root.style.setProperty('--hair', '#e6e1db');
					root.style.setProperty('--hair-2', '#eeebe6');
					root.style.setProperty('--ok', '#3d8c5c');
					root.style.setProperty('--ok-soft', '#edf7f2');
					root.style.setProperty('--danger', '#c0522a');
					root.style.setProperty('--danger-soft', '#fdf0eb');
					root.style.setProperty(
						'--shadow-sm',
						'0 1px 0 rgba(185,175,165,0.6), 0 1px 2px rgba(0,0,0,0.04)'
					);
					root.style.setProperty(
						'--shadow-md',
						'0 1px 0 rgba(185,175,165,0.6), 0 6px 20px -8px rgba(0,0,0,0.12)'
					);
					root.style.setProperty(
						'--shadow-lg',
						'0 30px 60px -20px rgba(0,0,0,0.25), 0 10px 20px -10px rgba(0,0,0,0.15)'
					);

					// ── 2. Replace raw oklch() literals in every <style> tag ──
					// (html2canvas parses raw CSS text, not just computed values)
					const oklchMap: [RegExp, string][] = [
						// Backgrounds / tints
						[/oklch\(0\.985\s+0\.003\s+80\)/g, '#f9f8f6'],
						[/oklch\(0\.975\s+0\.004\s+80\)/g, '#f6f4f1'],
						[/oklch\(0\.965\s+0\.008\s+80\)/g, '#f3f0ec'],
						// Ink palette
						[/oklch\(0\.22\s+0\.005\s+80\s*\/\s*0\.08\)/g, 'rgba(44,43,40,0.08)'],
						[/oklch\(0\.22\s+0\.005\s+80\)/g, '#2c2b28'],
						[/oklch\(0\.40?\s+0\.006\s+80\)/g, '#565048'],
						[/oklch\(0\.56\s+0\.006\s+80\)/g, '#7e7368'],
						[/oklch\(0\.72\s+0\.005\s+80\)/g, '#a89e94'],
						// Borders / hair
						[/oklch\(0\.915\s+0\.004\s+80\)/g, '#e6e1db'],
						[/oklch\(0\.945\s+0\.003\s+80\)/g, '#eeebe6'],
						[/oklch\(0\.88\s+0\.005\s+80\s*\/\s*\.?6\)/g, 'rgba(185,175,165,0.6)'],
						// Status colours
						[/oklch\(0\.56\s+0\.12\s+150\)/g, '#3d8c5c'],
						[/oklch\(0\.95\s+0\.04\s+150\)/g, '#edf7f2'],
						[/oklch\(0\.52\s+0\.13\s+150\)/g, '#2f7a4e'],
						[/oklch\(0\.55\s+0\.14\s+25\)/g, '#c05228'],
						[/oklch\(0\.96\s+0\.02\s+25\)/g, '#fdf0eb'],
						// Black @ various opacities
						[/oklch\(0\s+0\s+0\s*\/\s*\.?04\)/g, 'rgba(0,0,0,0.04)'],
						[/oklch\(0\s+0\s+0\s*\/\s*\.?08\)/g, 'rgba(0,0,0,0.08)'],
						[/oklch\(0\s+0\s+0\s*\/\s*\.?12\)/g, 'rgba(0,0,0,0.12)'],
						[/oklch\(0\s+0\s+0\s*\/\s*\.?15\)/g, 'rgba(0,0,0,0.15)'],
						[/oklch\(0\s+0\s+0\s*\/\s*\.?25\)/g, 'rgba(0,0,0,0.25)'],
						// Modal scrim
						[/oklch\(0\.2\s+0\.005\s+80\s*\/\s*\.?42\)/g, 'rgba(37,36,34,0.42)'],
						// Accent
						[/oklch\(0\.30\s+0\.035\s+255\)/g, '#3a3d6b'],
						[/oklch\(0\.95\s+0\.015\s+255\)/g, '#eef0fa'],
						[/oklch\(0\.38\s+0\.05\s+255\)/g, '#4a5080'],
						[/oklch\(0\.12\s+0\.006\s+80\)/g, '#1a1918'],
						// Generic fallback — catch any remaining oklch() and make it transparent
						[/oklch\([^)]+\)/g, 'transparent']
					];

					clonedDoc.querySelectorAll('style').forEach((styleEl) => {
						let css = styleEl.textContent ?? '';
						for (const [pattern, replacement] of oklchMap) {
							css = css.replace(pattern, replacement);
						}
						styleEl.textContent = css;
					});

					// ── 3. Convert SVGs to Images to prevent document.styleSheets traversal ────
					// (html2canvas SVG parser crashes if the original document has oklch in ANY external stylesheet)
					const clonedPage = clonedDoc.querySelector('.pdf-page') as HTMLElement | null;
					if (clonedPage) {
						const svgs = clonedPage.querySelectorAll('svg');
						svgs.forEach((svg) => {
							// Inline specific CSS classes that won't carry over into the data URI
							svg.querySelectorAll('.logoA').forEach((el) => el.setAttribute('fill', '#2000ff'));
							svg.querySelectorAll('.logoV').forEach((el) => el.setAttribute('fill', '#a0a0a0'));

							const xml = new XMLSerializer().serializeToString(svg);
							const img = clonedDoc.createElement('img');
							img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(xml);
							// Force image to fit container perfectly, mirroring typical SVG auto-scaling
							img.style.width = '100%';
							img.style.height = '100%';
							img.style.position = 'relative';
							img.style.left = '8px';
							svg.replaceWith(img);
						});
					}

					// ── 4. Prevent any section from being cut at page boundaries ────
					// Covers: product rows, totals block, footer, client section
					if (clonedPage) {
						const pageHeightPx = clonedPage.offsetWidth * (297 / 210);
						const pdfTop = clonedPage.getBoundingClientRect().top;

						// Elements to protect — in document order (querySelectorAll guarantees this)
						const breakableEls = Array.from(
							clonedPage.querySelectorAll(
								'.pdf-table tbody tr, .pdf-client, .pdf-totals, .pdf-footer'
							)
						) as HTMLElement[];

						// Snapshot positions BEFORE any DOM changes
						const snapshot = breakableEls.map((el) => ({
							el,
							top: el.getBoundingClientRect().top - pdfTop,
							height: el.offsetHeight,
							isRow: el.tagName === 'TR'
						}));

						// Process in order, tracking cumulative spacer height added so far
						let addedPx = 0;

						for (const { el, top, height, isRow } of snapshot) {
							const adjTop = top + addedPx;
							const adjBottom = adjTop + height;

							const startPage = Math.floor(adjTop / pageHeightPx);
							const endPage = Math.floor((adjBottom - 1) / pageHeightPx);

							if (endPage > startPage) {
								// Space needed to push this element to the next page
								const spacerPx = (startPage + 1) * pageHeightPx - adjTop;

								if (isRow) {
									// Table row → spacer must also be a <tr>
									const spacerTr = clonedDoc.createElement('tr');
									const spacerTd = clonedDoc.createElement('td');
									spacerTd.setAttribute('colspan', '4');
									spacerTd.style.cssText = `height:${spacerPx}px; padding:0; border:none; background:transparent;`;
									spacerTr.appendChild(spacerTd);
									el.parentElement?.insertBefore(spacerTr, el);
								} else {
									// Block element → plain <div> spacer
									const spacerDiv = clonedDoc.createElement('div');
									spacerDiv.style.cssText = `height:${spacerPx}px; padding:0; margin:0; display:block;`;
									el.parentElement?.insertBefore(spacerDiv, el);
								}

								addedPx += spacerPx;
							}
						}
					}
				}
			});

			const imgData = canvas.toDataURL('image/png');

			const pdf = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
			const pageW = pdf.internal.pageSize.getWidth(); // 210 mm
			const pageH = pdf.internal.pageSize.getHeight(); // 297 mm

			// Total image height in mm (keeping aspect ratio)
			const imgH = (canvas.height * pageW) / canvas.width;

			let remaining = imgH;
			let offset = 0; // Y offset in mm (how much we've already "used")

			while (remaining > 0) {
				// Shift the image up so the right slice is visible on this page
				pdf.addImage(imgData, 'PNG', 0, -offset, pageW, imgH);
				remaining -= pageH;
				offset += pageH;
				if (remaining > 0) pdf.addPage();
			}

			pdf.save('COT-2026-0428.pdf');
		} finally {
			pdfGenerating = false;
		}
	}

	// Client form state (bound to fields)
	let clientNombre = $state('');
	let clientCorreo = $state('');
	let clientTelefono = $state('');
	let clientDireccion = $state('');
	let clientReferencia = $state('');
	let notasCliente = $state('');
	let condicionesPago = $state('50% anticipo · 50% contra entrega');
	let tiempoEntrega = $state('10–15 días hábiles');
</script>

<svelte:window
	onkeydown={(e) => {
		// Only trigger the shortcut if the user is NOT typing inside an input field
		const activeTag = (e.target as HTMLElement)?.tagName;
		if (
			e.key.toLowerCase() === 'n' &&
			!e.ctrlKey &&
			!e.metaKey &&
			!e.altKey &&
			!['INPUT', 'TEXTAREA', 'SELECT'].includes(activeTag)
		) {
			e.preventDefault();
			wizardOpen = true;
		}
		if (
			e.key === 'Escape' &&
			!e.ctrlKey &&
			!e.metaKey &&
			!e.altKey &&
			!['INPUT', 'TEXTAREA', 'SELECT'].includes(activeTag)
		) {
			e.preventDefault();
			wizardOpen = false;
		}
	}}
/>

<svelte:head>
	<title>Crear cotización · Aluval</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400;500;600;700&family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<!-- ══ Page ══════════════════════════════════════════════════════════════ -->
<div class="page">
	<!-- Top bar -->
	<div class="topbar">
		<div>
			<div class="crumbs">
				<span class="crumb-link">Cotizaciones</span>
				<ChevronRight size={12} class="crumb-sep" />
				<span>Nueva</span>
			</div>
			<h1>Crear cotización</h1>
			<div class="quote-meta">
				<div><b>Folio</b> · <span class="mono">COT-2026-0428</span></div>
				<div><b>Fecha</b> · 17 abr 2026</div>
				<div><b>Validez</b> · 30 días</div>
			</div>
		</div>
		<div class="topbar-actions">
			<Button
				variant="outline"
				class="sans cursor-pointer gap-2 border border-gray-300 hover:border-gray-400"
				onclick={() => (pdfOpen = true)}
			>
				<Eye size={15} />
				Vista previa PDF
			</Button>
			<Button class="cursor-pointer gap-2 bg-gray-500 hover:bg-gray-600">
				<Save size={15} />
				Guardar
			</Button>
		</div>
	</div>

	<!-- Two-column grid -->
	<div class="content-grid">
		<!-- ── LEFT column ────────────────────────────────── -->
		<div class="left-col">
			<!-- Client info -->
			<section class="card">
				<div class="card-head">
					<div class="section-title">
						<svg
							width="14"
							height="14"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="1.8"
							><circle cx="12" cy="8" r="4" /><path d="M4 21a8 8 0 0 1 16 0" /></svg
						>
						Información del cliente
					</div>
					<Button
						variant="ghost"
						size="sm"
						class="cursor-pointer gap-2 text-xs text-gray-500 hover:border-gray-500"
					>
						<Search size={13} />
						Buscar cliente existente
					</Button>
				</div>
				<div class="fields-3">
					<div class="field">
						<label for="nombre">Nombre completo</label>
						<Input id="nombre" placeholder="Ej. Laura Mendoza García" bind:value={clientNombre} />
					</div>
					<div class="field">
						<label for="correo">Correo electrónico</label>
						<Input
							id="correo"
							type="email"
							placeholder="laura@correo.com"
							bind:value={clientCorreo}
						/>
					</div>
					<div class="field">
						<label for="telefono">Teléfono</label>
						<Input
							id="telefono"
							type="tel"
							placeholder="+52 55 0000 0000"
							bind:value={clientTelefono}
						/>
					</div>
				</div>
				<div class="fields-2" style="margin-top: 16px;">
					<div class="field">
						<label for="direccion"
							>Dirección del proyecto <span class="muted">(opcional)</span></label
						>
						<Input
							id="direccion"
							placeholder="Calle, número, colonia, ciudad"
							bind:value={clientDireccion}
						/>
					</div>
					<div class="field">
						<label for="referencia"
							>Referencia del proyecto <span class="muted">(opcional)</span></label
						>
						<Input
							id="referencia"
							placeholder="Ej. Casa Polanco, Oficina matriz…"
							bind:value={clientReferencia}
						/>
					</div>
				</div>
			</section>

			<!-- Products -->
			<section class="card">
				<div class="card-head">
					<div class="section-title">
						<svg
							width="14"
							height="14"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="1.8"
							><rect x="3" y="3" width="18" height="18" rx="2" /><path d="M3 9h18M9 3v18" /></svg
						>
						Productos
						<span class="count-badge">{products.length}</span>
					</div>
					<div class="head-right">
						<span class="tip-text">Tip: presiona <kbd>N</kbd> para agregar</span>
						<Button
							size="sm"
							class="cursor-pointer gap-2 bg-gray-900 text-xs hover:bg-gray-800"
							onclick={() => (wizardOpen = true)}
						>
							<Plus size={14} />
							Agregar producto
						</Button>
					</div>
				</div>

				{#if products.length === 0}
					<div class="empty-state">
						Aún no hay productos. Usa <b>Agregar producto</b> para empezar.
					</div>
				{:else}
					<table class="prod-table">
						<thead>
							<tr>
								<th style="width:50%">Producto</th>
								<th class="num-col" style="width:10%">Cant.</th>
								<th class="num-col" style="width:15%">Precio unit.</th>
								<th class="num-col" style="width:15%">Importe</th>
								<th style="width:10%"></th>
							</tr>
						</thead>
						<tbody>
							{#each products as p (p.id)}
								<tr>
									<td>
										<div class="prod-cell">
											<div class="prod-thumb">
												{#if p.type.includes('corrediza') && p.type.includes('Puerta')}
													<!-- Puerta corrediza -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<path d="M32 2v44" />
														<path d="M3 46h58" />
													</svg>
												{:else if p.type.includes('corrediza')}
													<!-- Ventana corrediza -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<path d="M32 2v44" />
														<path d="M18 24h12M34 24h12" stroke-dasharray="2 2" />
													</svg>
												{:else if p.type.includes('abatible') && p.type.includes('Puerta')}
													<!-- Puerta abatible -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<path d="M2 46c16-12 30-18 60-44" stroke-dasharray="2 2" />
													</svg>
												{:else if p.type.includes('abatible')}
													<!-- Ventana abatible -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<path d="M2 2l30 22L2 46" stroke-dasharray="2 2" />
													</svg>
												{:else if p.type.includes('fija')}
													<!-- Ventana fija -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<rect x="8" y="8" width="48" height="32" />
													</svg>
												{:else if p.type.toLowerCase().includes('cancel')}
													<!-- Cancel de baño -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
														<path d="M22 2v44M42 2v44" />
													</svg>
												{:else}
													<!-- Genérico -->
													<svg
														viewBox="0 0 64 48"
														fill="none"
														stroke="currentColor"
														stroke-width="1.3"
														width="48"
														height="36"
													>
														<rect x="2" y="2" width="60" height="44" rx="1" />
													</svg>
												{/if}
											</div>
											<div class="prod-info">
												<div class="prod-title">
													{p.type} <span class="prod-loc">· {p.ubicacion}</span>
												</div>
												<div class="spec-chips">
													{#each [p.cristal, p.perfil, p.color, `${p.ancho.toFixed(2)} × ${p.alto.toFixed(2)} m`] as s (s)}
														<span class="spec-chip">{s}</span>
													{/each}
												</div>
												{#if p.adicionales.length}
													<div class="prod-access"><b>Incluye:</b> {p.adicionales.join(' · ')}</div>
												{/if}
												{#if p.notas}
													<div class="prod-notes">"{p.notas}"</div>
												{/if}
											</div>
										</div>
									</td>
									<td class="num-col" style="padding-top:20px">
										<input
											class="qty-input"
											type="number"
											min="1"
											value={p.cantidad}
											onchange={(e) => updateQty(p.id, e.currentTarget.value)}
										/>
									</td>
									<td class="unit-price" style="padding-top:22px">{fmt(p.precio)}</td>
									<td class="row-total" style="padding-top:22px">{fmt(p.precio * p.cantidad)}</td>
									<td style="padding-top:16px">
										<div class="row-actions">
											<button
												class="icon-btn ghost"
												title="Duplicar"
												onclick={() => duplicate(p.id)}
											>
												<Copy size={15} />
											</button>
											<button class="icon-btn ghost" title="Editar">
												<Pencil size={15} />
											</button>
											<button
												class="icon-btn danger-ghost"
												title="Eliminar"
												onclick={() => removeProduct(p.id)}
											>
												<Trash2 size={15} />
											</button>
										</div>
									</td>
								</tr>
							{/each}
						</tbody>
					</table>
				{/if}

				<button class="add-bar" onclick={() => (wizardOpen = true)}>
					<div class="add-plus">
						<Plus size={14} />
					</div>
					Agregar otro producto al proyecto
				</button>
			</section>

			<!-- Notes & Terms -->
			<section class="card">
				<div class="card-head">
					<div class="section-title">
						<svg
							width="14"
							height="14"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="1.8"><path d="M4 4h16v16H4z" /><path d="M8 9h8M8 13h8M8 17h5" /></svg
						>
						Términos y notas
					</div>
				</div>
				<div class="fields-2">
					<div class="field">
						<label for="condiciones">Condiciones de pago</label>
						<select id="condiciones" bind:value={condicionesPago}>
							<option>50% anticipo · 50% contra entrega</option>
							<option>60% anticipo · 40% contra entrega</option>
							<option>Pago único al confirmar</option>
							<option>Crédito 15 días</option>
						</select>
					</div>
					<div class="field">
						<label for="tiempoEstimado">Tiempo de entrega estimado</label>
						<select id="tiempoEstimado" bind:value={tiempoEntrega}>
							<option>10–15 días hábiles</option>
							<option>15–20 días hábiles</option>
							<option>20–30 días hábiles</option>
						</select>
					</div>
				</div>
				<div class="field" style="margin-top:16px">
					<label for="notas"
						>Notas para el cliente <span class="muted">(aparecerán en el PDF)</span></label
					>
					<textarea
						id="notas"
						placeholder="Ej. Instalación incluida dentro del área metropolitana. Precios en MXN."
						bind:value={notasCliente}
					></textarea>
				</div>
			</section>
		</div>

		<!-- ── RIGHT sidebar ──────────────────────────────── -->
		<aside class="sidebar">
			<div class="card">
				<div class="section-title" style="margin-bottom:14px">Resumen del proyecto</div>

				<div class="summary-row"><span>Productos</span><b class="sans">{itemCount} items</b></div>
				<div class="summary-row"><span>Subtotal</span><b class="sans">{fmt(subtotal)}</b></div>
				<div class="summary-row"><span>IVA (16%)</span><b class="sans">{fmt(iva)}</b></div>

				<div class="summary-total">
					<span class="total-label">Total</span>
					<span class="total-val serif">{fmt(total)}</span>
				</div>

				<Button class="w-full gap-2 bg-green-700 text-white hover:bg-green-800">
					<Save size={16} />
					Guardar cotización
				</Button>
				<p class="save-sub">El cliente no verá esta cotización hasta que la envíes.</p>

				<hr class="divider" />

				<div class="sidebar-actions">
					<button class="sidebar-btn" onclick={() => (pdfOpen = true)}>
						<FileText size={15} />
						Vista previa PDF
					</button>
					<button class="sidebar-btn">
						<MessageCircle size={15} />
						Enviar por WhatsApp
					</button>
					<button class="sidebar-btn">
						<Mail size={15} />
						Enviar por correo
					</button>
				</div>
			</div>
		</aside>
	</div>
</div>

<!-- ══ Wizard modal ══════════════════════════════════════════════════════ -->
<ModalNewProduct bind:isOpen={wizardOpen} onAddProduct={(p) => (products = [...products, p])} />

<!-- ══ PDF Preview modal ════════════════════════════════════════════════ -->
{#if pdfOpen}
	<div
		role="button"
		tabindex="0"
		class="modal-scrim"
		onclick={(e) => {
			if (e.target === e.currentTarget) pdfOpen = false;
		}}
		onkeydown={(e) => {
			if (e.key === 'Escape') pdfOpen = false;
		}}
	>
		<div class="modal pdf-modal">
			<!-- Header -->
			<div class="modal-head">
				<div>
					<div class="modal-title">Vista previa de la cotización</div>
					<div class="modal-sub">Así lo verá el cliente en el PDF.</div>
				</div>
				<div style="display:flex; gap:8px; align-items:center;">
					<button class="pdf-download-btn" onclick={downloadPDF} disabled={pdfGenerating}>
						{#if pdfGenerating}
							<svg
								class="spin"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								width="15"
								height="15"
								><path
									d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83"
								/></svg
							>
							Generando…
						{:else}
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
								width="15"
								height="15"><path d="M12 3v12m0 0l-5-5m5 5l5-5M5 21h14" /></svg
							>
							Descargar
						{/if}
					</button>
					<button class="icon-btn ghost" onclick={() => (pdfOpen = false)} aria-label="Cerrar">
						<svg
							width="16"
							height="16"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"><path d="M6 6l12 12M18 6l-12 12" /></svg
						>
					</button>
				</div>
			</div>

			<!-- Body -->
			<div class="modal-body pdf-modal-body">
				<div class="pdf-page">
					<!-- PDF Header -->
					<div class="pdf-head">
						<div class="pdf-logo">
							<div class="pdf-mark">
								<svg width="40" height="44" viewBox="0 -6 40 44" xmlns="http://www.w3.org/2000/svg">
									<polygon
										class="logoA"
										points="8 18, 15 18, 20 30, 25 18, 32 18, 20 44"
										transform="rotate(180, 20, 22)"
									>
									</polygon>
									<polygon class="logoV" points="8 14, 15 14, 20 26, 25 14, 32 14, 20 38">
									</polygon>
								</svg>
							</div>
							<div>
								<div class="pdf-biz">ALUVAL</div>
								<div class="pdf-biz-sub">Aldama 118 · Pénjamo, Gto. · RFC: ALU200101ABC</div>
							</div>
						</div>
						<div class="pdf-meta">
							<h3 class="pdf-meta-title">Cotización</h3>
							<div><b>Folio:</b> COT-2026-0428</div>
							<div><b>Fecha:</b> 17 abr 2026</div>
							<div><b>Válida hasta:</b> 17 may 2026</div>
						</div>
					</div>

					<!-- Client info -->
					<div class="pdf-client">
						<div>
							<h4 class="pdf-client-label">Cliente</h4>
							<div>{clientNombre || 'Sin nombre'}</div>
							{#if clientCorreo || clientTelefono}
								<div class="pdf-client-sub">
									{[clientCorreo, clientTelefono].filter(Boolean).join(' · ')}
								</div>
							{/if}
						</div>
						<div>
							<h4 class="pdf-client-label">Proyecto</h4>
							{#if clientReferencia}<div>{clientReferencia}</div>{/if}
							{#if clientDireccion}<div class="pdf-client-sub">{clientDireccion}</div>{/if}
							{#if !clientReferencia && !clientDireccion}<div class="pdf-client-sub">
									Sin especificar
								</div>{/if}
						</div>
					</div>

					<!-- Products table -->
					<table class="pdf-table">
						<thead>
							<tr>
								<th>Descripción</th>
								<th class="pdf-num">Cant.</th>
								<th class="pdf-num">P. Unit.</th>
								<th class="pdf-num">Importe</th>
							</tr>
						</thead>
						<tbody>
							{#each products as p (p.id)}
								<tr>
									<td>
										<b>{p.type}</b> — {p.ubicacion}<br />
										<span class="pdf-desc-sub">
											{p.cristal} · {p.perfil} · {p.color} · {p.ancho.toFixed(2)}×{p.alto.toFixed(
												2
											)} m{p.adicionales.length ? ' · ' + p.adicionales.join(', ') : ''}
										</span>
									</td>
									<td class="pdf-num">{p.cantidad}</td>
									<td class="pdf-num">{fmt(p.precio)}</td>
									<td class="pdf-num">{fmt(p.precio * p.cantidad)}</td>
								</tr>
							{/each}
							{#if products.length === 0}
								<tr><td colspan="4" class="pdf-empty">Sin productos agregados.</td></tr>
							{/if}
						</tbody>
					</table>

					<!-- Totals -->
					<div class="pdf-totals">
						<table class="pdf-totals-table">
							<tbody>
								<tr><td>Subtotal</td><td class="pdf-num">{fmt(subtotal)}</td></tr>
								<tr><td>IVA (16%)</td><td class="pdf-num">{fmt(iva)}</td></tr>
								<tr class="pdf-total-row"><td>Total</td><td class="pdf-num">{fmt(total)}</td></tr>
							</tbody>
						</table>
					</div>

					<!-- Conditions footer -->
					<div class="pdf-footer">
						<b class="pdf-footer-label">Condiciones:</b>
						{condicionesPago}. Tiempo de entrega estimado: {tiempoEntrega} a partir de la confirmación
						del anticipo. Precios en pesos mexicanos (MXN).{notasCliente ? ' ' + notasCliente : ''}
					</div>
				</div>
			</div>
		</div>
	</div>
{/if}

<style>
	@import './page.css';
</style>
