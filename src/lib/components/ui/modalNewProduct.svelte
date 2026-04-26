<script lang="ts">
	import { Button } from '$lib/components/ui/button';

	let { isOpen = $bindable(), onAddProduct } = $props();

	const fmt = (n: number) => n.toLocaleString('es-MX', { style: 'currency', currency: 'MXN' });

	let wizardStep = $state(1);

	// Step fields
	let wType = $state('Ventana corrediza');
	let wUbicacion = $state('');
	let wAncho = $state(1.2);
	let wAlto = $state(0.9);
	let wCant = $state(1);
	let wCristal = $state('6mm templado');
	let wPerfil = $state('3" Línea española');
	let wColor = $state('Blanco');
	let wAccesorios = $state<string[]>([]);
	let wNotas = $state('');

	const precioAccesorios: Record<string, number> = {
		Mosquitero: 450,
		'Cerradura de seguridad': 350,
		'Manija reforzada': 280,
		'Mano de obra / Instalación': 600,
		'Sello hermético': 320,
		'Tornillería premium': 180
	};

	const wPrecioUnit = $derived.by(() => {
		const m2 = wAncho * wAlto;
		let unit = 1400 * m2;
		if (wCristal.includes('9mm')) unit *= 1.6;
		if (wCristal.includes('Doble')) unit *= 1.8;
		if (wPerfil.includes('4"')) unit *= 1.3;
		if (wType.includes('Puerta')) unit *= 1.5;
		for (const acc of wAccesorios) unit += precioAccesorios[acc] ?? 0;
		return Math.ceil(unit / 50) * 50;
	});

	$effect(() => {
		if (isOpen) {
			wizardStep = 1;
			wType = 'Ventana corrediza';
			wUbicacion = '';
			wAncho = 1.2;
			wAlto = 0.9;
			wCant = 1;
			wCristal = '6mm templado';
			wPerfil = '3" Línea española';
			wColor = 'Blanco';
			wAccesorios = [];
			wNotas = '';
		}
	});

	function closeWizard() {
		isOpen = false;
	}

	function stepNext() {
		if (wizardStep < 3) wizardStep++;
		else commitWizard();
	}

	function stepBack() {
		if (wizardStep > 1) wizardStep--;
	}

	function toggleAcc(name: string) {
		wAccesorios = wAccesorios.includes(name)
			? wAccesorios.filter((a) => a !== name)
			: [...wAccesorios, name];
	}

	function commitWizard() {
		onAddProduct({
			id: Date.now(),
			type: wType,
			ubicacion: wUbicacion.trim() || 'Sin ubicación',
			ancho: wAncho,
			alto: wAlto,
			cristal: wCristal,
			perfil: wPerfil,
			color: wColor,
			cantidad: wCant,
			precio: wPrecioUnit,
			adicionales: [...wAccesorios],
			notas: wNotas.trim()
		});
		closeWizard();
	}
</script>

{#if isOpen}
	<div
		role="button"
		tabindex="0"
		class="modal-scrim"
		onclick={(e) => {
			if (e.target === e.currentTarget) closeWizard();
		}}
		onkeydown={(e) => {
			if (e.key === 'Escape') closeWizard();
		}}
	>
		<div class="modal">
			<!-- Head -->
			<div class="modal-head">
				<div>
					<div class="modal-title">Agregar producto</div>
					<div class="modal-sub">Configura el producto en 3 pasos rápidos.</div>
				</div>
				<button class="icon-btn ghost" onclick={closeWizard} aria-label="Cerrar">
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

			<!-- Stepper -->
			<div class="wiz-stepper">
				<div class="wiz-step" class:active={wizardStep === 1} class:done={wizardStep > 1}>
					<div class="wiz-dot">{wizardStep > 1 ? '✓' : '1'}</div>
					Tipo
				</div>
				<div class="wiz-line"></div>
				<div class="wiz-step" class:active={wizardStep === 2} class:done={wizardStep > 2}>
					<div class="wiz-dot">{wizardStep > 2 ? '✓' : '2'}</div>
					Medidas y perfil
				</div>
				<div class="wiz-line"></div>
				<div class="wiz-step" class:active={wizardStep === 3}>
					<div class="wiz-dot">3</div>
					Accesorios y notas
				</div>
			</div>

			<!-- Body -->
			<div class="modal-body">
				<!-- ── Step 1: Tipo ──────────────────────────────────────────────── -->
				{#if wizardStep === 1}
					<div class="field" style="margin-bottom:16px">
						<span class="field-label">Tipo de producto</span>
					</div>
					<div class="wiz-type-grid">
						{#each [{ name: 'Ventana corrediza', desc: 'Dos hojas, apertura horizontal', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><path d="M30 2v42"/><path d="M16 23h12M32 23h12" stroke-dasharray="2 2"/>' }, { name: 'Ventana abatible', desc: 'Una hoja, apertura vertical', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><path d="M2 2l28 21L2 44" stroke-dasharray="2 2"/>' }, { name: 'Ventana fija', desc: 'Sin apertura, solo vidrio', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><rect x="8" y="8" width="44" height="30"/>' }, { name: 'Puerta corrediza', desc: 'Dos hojas piso–techo', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><path d="M30 2v42"/><path d="M4 44h52"/>' }, { name: 'Puerta abatible', desc: 'Una hoja con bisagras', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><path d="M2 44c15-10 28-16 56-42" stroke-dasharray="2 2"/>' }, { name: 'Cancel de baño', desc: 'Vidrio templado fijo + hoja', svg: '<rect x="2" y="2" width="56" height="42" rx="1"/><path d="M20 2v42M40 2v42"/>' }] as t (t.name)}
							<div
								role="button"
								tabindex="0"
								class="wiz-type-card"
								class:selected={wType === t.name}
								onclick={() => (wType = t.name)}
								onkeydown={(e) => {
									if (e.key === 'Enter' || e.key === ' ') {
										e.preventDefault();
										wType = t.name;
									}
								}}
							>
								<div class="wiz-type-icon">
									<svg
										width="60"
										height="46"
										viewBox="0 0 60 46"
										fill="none"
										stroke="currentColor"
										stroke-width="1.3"
									>
										<!-- eslint-disable-next-line svelte/no-at-html-tags -->
										{@html t.svg}
									</svg>
								</div>
								<div class="wiz-type-name">{t.name}</div>
								<div class="wiz-type-desc">{t.desc}</div>
							</div>
						{/each}
					</div>

					<div class="field" style="margin-top:20px">
						<label for="w-ubicacion">Ubicación en el proyecto</label>
						<input
							id="w-ubicacion"
							type="text"
							placeholder="Ej. Sala, Recámara principal, Cocina…"
							bind:value={wUbicacion}
						/>
					</div>
				{/if}

				<!-- ── Step 2: Medidas y perfil ──────────────────────────────── -->
				{#if wizardStep === 2}
					<div class="field" style="margin-bottom:10px">
						<span class="field-label">Medidas</span>
					</div>
					<div class="wiz-measure-row">
						<div class="field">
							<label for="w-ancho" style="font-size:11px">Ancho (m)</label>
							<input id="w-ancho" type="number" step="0.01" min="0.1" bind:value={wAncho} />
						</div>
						<div class="field">
							<label for="w-alto" style="font-size:11px">Alto (m)</label>
							<input id="w-alto" type="number" step="0.01" min="0.1" bind:value={wAlto} />
						</div>
						<div class="field">
							<label for="w-cant" style="font-size:11px">Cantidad</label>
							<input id="w-cant" type="number" min="1" bind:value={wCant} />
						</div>
					</div>

					<div class="wiz-two-col" style="margin-top:22px">
						<div>
							<div class="field" style="margin-bottom:8px">
								<span class="field-label">Tipo de cristal</span>
							</div>
							<div class="wiz-pill-group">
								{#each ['6mm templado', '6mm claro', '9mm templado', 'Doble cristal', 'Esmerilado'] as c (c)}
									<div
										role="button"
										tabindex="0"
										class="wiz-pill"
										class:selected={wCristal === c}
										onclick={() => (wCristal = c)}
										onkeydown={(e) => {
											if (e.key === 'Enter' || e.key === ' ') {
												e.preventDefault();
												wCristal = c;
											}
										}}
									>
										{c}
									</div>
								{/each}
							</div>
						</div>
						<div>
							<div class="field" style="margin-bottom:8px">
								<span class="field-label">Perfil de aluminio</span>
							</div>
							<div class="wiz-pill-group">
								{#each ['3" Línea española', '2" Serie económica', '4" Línea europea', 'Eurovent'] as pf (pf)}
									<div
										role="button"
										tabindex="0"
										class="wiz-pill"
										class:selected={wPerfil === pf}
										onclick={() => (wPerfil = pf)}
										onkeydown={(e) => {
											if (e.key === 'Enter' || e.key === ' ') {
												e.preventDefault();
												wPerfil = pf;
											}
										}}
									>
										{pf}
									</div>
								{/each}
							</div>
						</div>
					</div>

					<div style="margin-top:22px">
						<div class="field" style="margin-bottom:8px">
							<span class="field-label">Color del perfil</span>
						</div>
						<div class="wiz-swatches">
							{#each [{ name: 'Blanco', bg: '#fff', border: true }, { name: 'Negro', bg: '#1a1a1a', border: false }, { name: 'Natural', bg: '#a8a8a8', border: false }, { name: 'Bronce', bg: '#3a3529', border: false }, { name: 'Madera clara', bg: '#8b6f47', border: false }, { name: 'Madera oscura', bg: '#4a3426', border: false }] as sw (sw.name)}
								<div
									role="button"
									tabindex="0"
									class="wiz-swatch"
									class:selected={wColor === sw.name}
									style="background:{sw.bg}; {sw.border ? 'border-color:var(--ink-4);' : ''}"
									title={sw.name}
									onclick={() => (wColor = sw.name)}
									onkeydown={(e) => {
										if (e.key === 'Enter' || e.key === ' ') {
											e.preventDefault();
											wColor = sw.name;
										}
									}}
								></div>
							{/each}
						</div>
					</div>
				{/if}

				<!-- ── Step 3: Accesorios y notas ────────────────────────────── -->
				{#if wizardStep === 3}
					<div class="field" style="margin-bottom:10px">
						<span class="field-label">Accesorios incluidos</span>
					</div>
					<div class="wiz-access-list">
						{#each [{ name: 'Mosquitero', price: 450 }, { name: 'Cerradura de seguridad', price: 350 }, { name: 'Manija reforzada', price: 280 }, { name: 'Mano de obra / Instalación', price: 600 }, { name: 'Sello hermético', price: 320 }, { name: 'Tornillería premium', price: 180 }] as acc (acc.name)}
							<div
								role="button"
								tabindex="0"
								class="wiz-access-item"
								class:selected={wAccesorios.includes(acc.name)}
								onclick={() => toggleAcc(acc.name)}
								onkeydown={(e) => {
									if (e.key === 'Enter' || e.key === ' ') {
										e.preventDefault();
										toggleAcc(acc.name);
									}
								}}
							>
								<div class="wiz-access-chk">
									{#if wAccesorios.includes(acc.name)}
										<svg
											width="12"
											height="12"
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="3"><path d="M5 12l5 5L20 7" /></svg
										>
									{/if}
								</div>
								<div class="wiz-access-info">
									<div class="wiz-access-name">{acc.name}</div>
									<div class="wiz-access-price">+ {fmt(acc.price)}</div>
								</div>
							</div>
						{/each}
					</div>

					<div class="field" style="margin-top:20px">
						<label for="w-notas">Observaciones (para el instalador)</label>
						<textarea
							id="w-notas"
							placeholder="Ej. Muro de tablaroca, requiere refuerzo."
							bind:value={wNotas}
						></textarea>
					</div>

					<div class="wiz-price-estimate">
						<div>
							<div class="wiz-price-label">Precio estimado</div>
							<div class="wiz-price-breakdown">
								{wAncho.toFixed(2)} × {wAlto.toFixed(2)} m · {wCristal} · {wCant}
								{wCant === 1 ? 'unidad' : 'unidades'}
							</div>
						</div>
						<div class="wiz-price-val serif">{fmt(wPrecioUnit * wCant)}</div>
					</div>
				{/if}
			</div>

			<!-- Footer -->
			<div class="modal-foot">
				<Button
					variant="ghost"
					class="cursor-pointer gap-2 text-[13.5px] text-gray-500 hover:text-gray-900"
					style={wizardStep === 1 ? 'visibility:hidden;' : ''}
					onclick={stepBack}
				>
					<svg
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="1.8"
						width="15"
						height="15"><path d="M15 18l-6-6 6-6" /></svg
					>
					Atrás
				</Button>
				<div style="display:flex; align-items:center; gap:12px;">
					<span class="muted" style="font-size:12px">Paso {wizardStep} de 3</span>
					<Button class="cursor-pointer gap-2 bg-gray-900 hover:bg-gray-800" onclick={stepNext}>
						{#if wizardStep === 3}
							Agregar al proyecto
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								width="15"
								height="15"><path d="M5 12l5 5L20 7" /></svg
							>
						{:else}
							Siguiente
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
								width="15"
								height="15"><path d="M9 18l6-6-6-6" /></svg
							>
						{/if}
					</Button>
				</div>
			</div>
		</div>
	</div>
{/if}
