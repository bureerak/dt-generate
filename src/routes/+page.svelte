<script lang="ts">
	type Preset = {
		name: string;
		exposure: number;
		contrast: number;
		saturation: number;
		highlights: number;
		shadows: number;
	}

	// --- DATA ---
	let presets: Preset[] = [
		{ name: 'Standard (Zero)', exposure: 0, contrast: 0, saturation: 0, highlights: 0, shadows: 0 },
		{ name: 'Film Simulation', exposure: 0.3, contrast: 15, saturation: -10, highlights: -20, shadows: 10 },
		{ name: 'Punchy HDR', exposure: 0, contrast: 10, saturation: 20, highlights: -60, shadows: 40 },
		{ name: 'Soft Matte', exposure: 0.3, contrast: -5, saturation: -20, highlights: -10, shadows: 20 },
		{ name: 'Dark & Moody', exposure: -0.5, contrast: 10, saturation: -25, highlights: 0, shadows: -10 }
	];

	let current: Preset = { ...presets[0] };

	// --- BINARY UTILS ---
	function floatToHex(value: number): string {
		const buffer = new ArrayBuffer(4);
		const view = new DataView(buffer);
		view.setFloat32(0, value, true);
		let hex = '';
		const bytes = new Uint8Array(buffer);
		for (let i = 0; i < bytes.length; i++) hex += bytes[i].toString(16).padStart(2, '0');
		return hex;
	}

	function intToHex(value: number): string {
		const buffer = new ArrayBuffer(4);
		const view = new DataView(buffer);
		view.setInt32(0, value, true);
		let hex = '';
		const bytes = new Uint8Array(buffer);
		for (let i = 0; i < bytes.length; i++) hex += bytes[i].toString(16).padStart(2, '0');
		return hex;
	}

	// --- GENERATOR LOGIC ---
	function buildDarktableXmp(p: Preset) {
		const exposureValue = Number(p.exposure) || 0;
		const contrastVal = 1.0 + (Number(p.contrast) / 100.0); 
		const saturationVal = 1.0 + (Number(p.saturation) / 100.0);
		
		const sVal = p.shadows > 0 ? p.shadows : 0;
		const hVal = p.highlights < 0 ? Math.abs(p.highlights) : 0;

		const expMode = intToHex(0);
		const expBlack = floatToHex(0.0);
		const expValue = floatToHex(exposureValue);
		const expDeflicker = "00004842"; // 50.0
		const expTarget = "000080c0"; // -4.0
		const expPadding = "00000000";
		
		const exposureParams = `${expMode}${expBlack}${expValue}${expDeflicker}${expTarget}${expPadding}`;
		const colisaParams = `${floatToHex(contrastVal)}${floatToHex(0.0)}${floatToHex(saturationVal)}`;
		const shadowsHighlightsParams = `${floatToHex(sVal)}${floatToHex(hVal)}${floatToHex(0.0)}${floatToHex(100.0)}${floatToHex(50.0)}${floatToHex(100.0)}${floatToHex(50.0)}`;
		
		const BLENDOP = "gz12eJxjYGBgkGAAgRNODGiAEV0AJ2iwh+CRxQcA5qIZBA==";

		return `<?xml version="1.0" encoding="UTF-8"?>
<x:xmpmeta xmlns:x="adobe:ns:meta/" x:xmptk="XMP Core 4.4.0-Exiv2">
 <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
  <rdf:Description rdf:about=""
    xmlns:exif="http://ns.adobe.com/exif/1.0/"
    xmlns:xmpMM="http://ns.adobe.com/xap/1.0/mm/"
    xmlns:xmp="http://ns.adobe.com/xap/1.0/"
    xmlns:darktable="http://darktable.sf.net/"
    xmlns:dc="http://purl.org/dc/elements/1.1/"
    xmlns:lr="http://ns.adobe.com/lightroom/1.0/"
    exif:DateTimeOriginal="2025:01:01 00:00:00.000"
    xmp:Rating="1"
    darktable:xmp_version="5"
    darktable:raw_params="0"
    darktable:auto_presets_applied="1"
    darktable:history_end="7"
    darktable:iop_order_version="5">
   <darktable:masks_history><rdf:Seq/></darktable:masks_history>
   <darktable:history>
    <rdf:Seq>
     <rdf:li darktable:num="0" darktable:operation="colorin" darktable:enabled="1" darktable:modversion="7" darktable:params="gz48eJxjZBgFowABWAbaAaNgwAEAEDgABg==" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="1" darktable:operation="colorout" darktable:enabled="1" darktable:modversion="5" darktable:params="gz35eJxjZBgFo4CBAQAEEAAC" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="2" darktable:operation="gamma" darktable:enabled="1" darktable:modversion="1" darktable:params="0000000000000000" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="3" darktable:operation="flip" darktable:enabled="1" darktable:modversion="2" darktable:params="ffffffff" darktable:multi_name="_builtin_auto" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="4" darktable:operation="exposure" darktable:enabled="1" darktable:modversion="6" darktable:params="${exposureParams}" darktable:iop_order="21.0" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="5" darktable:operation="colisa" darktable:enabled="1" darktable:modversion="1" darktable:params="${colisaParams}" darktable:iop_order="37.0" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
     <rdf:li darktable:num="6" darktable:operation="shadows_highlights" darktable:enabled="${(sVal > 0 || hVal > 0) ? '1' : '0'}" darktable:modversion="4" darktable:params="${shadowsHighlightsParams}" darktable:iop_order="45.0" darktable:multi_priority="0" darktable:blendop_version="14" darktable:blendop_params="${BLENDOP}"/>
    </rdf:Seq>
   </darktable:history>
   <dc:subject><rdf:Bag><rdf:li>generated</rdf:li></rdf:Bag></dc:subject>
  </rdf:Description>
 </rdf:RDF>
</x:xmpmeta>`;
	}

	// --- ACTIONS ---
	function selectPreset(p: Preset) {
		current = { ...p };
	}

	function download() {
		const xmpContent = buildDarktableXmp(current);
		const blob = new Blob([xmpContent], { type: 'application/xml' });
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		const filename = `${current.name.replace(/\s+/g, '_') || 'preset'}.xmp`;
		a.href = url;
		a.download = filename;
		document.body.appendChild(a);
		a.click();
		a.remove();
		URL.revokeObjectURL(url);
	}
</script>

<style>
	:global(body) { margin:0; font-family: 'Inter', system-ui, -apple-system, sans-serif; background:#0d1117; color:#c9d1d9; }
	
	.layout {
		display: grid;
		grid-template-columns: 260px 1fr;
		height: 100vh;
		overflow: hidden;
	}

	/* Sidebar */
	.sidebar {
		background: #161b22;
		border-right: 1px solid #30363d;
		padding: 20px;
		display: flex;
		flex-direction: column;
		gap: 10px;
	}
	
	.brand {
		font-size: 14px;
		font-weight: 700;
		color: #58a6ff;
		margin-bottom: 10px;
		letter-spacing: 0.5px;
		text-transform: uppercase;
	}

	.preset-btn {
		background: transparent;
		border: 1px solid transparent;
		color: #8b949e;
		padding: 10px 12px;
		border-radius: 6px;
		text-align: left;
		cursor: pointer;
		font-size: 13px;
		transition: all 0.2s;
	}
	.preset-btn:hover { background: #21262d; color: #c9d1d9; }
	.preset-btn.active { background: #1f6feb; color: white; border-color: #1f6feb; }
	
	.new-btn {
		margin-top: auto;
		background: #21262d;
		border: 1px solid #30363d;
		color: #c9d1d9;
		padding: 8px;
		border-radius: 6px;
		cursor: pointer;
		font-size: 12px;
	}
	.new-btn:hover { border-color: #8b949e; }

	/* Main Editor */
	.main {
		padding: 40px;
		display: flex;
		flex-direction: column;
		align-items: center;
		overflow-y: auto;
	}

	.editor-card {
		background: #161b22;
		border: 1px solid #30363d;
		border-radius: 12px;
		padding: 30px;
		width: 100%;
		max-width: 500px;
		box-shadow: 0 10px 30px rgba(0,0,0,0.3);
	}

	.header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 30px;
		border-bottom: 1px solid #30363d;
		padding-bottom: 20px;
	}
	.header h2 { margin: 0; font-size: 20px; color: #fff; }
	
	.control-group { display: flex; flex-direction: column; gap: 24px; margin-bottom: 40px; }
	
	.slider-item { display: flex; flex-direction: column; gap: 8px; }
	.label-row { display: flex; justify-content: space-between; font-size: 13px; font-weight: 500; color: #8b949e; }
	.val { font-family: 'SF Mono', monospace; color: #58a6ff; }

	/* Custom Range Slider */
	input[type=range] {
		-webkit-appearance: none;
		appearance: none;
		width: 100%;
		background: transparent;
	}
	input[type=range]::-webkit-slider-thumb {
		-webkit-appearance: none;
		appearance: none;
		height: 16px;
		width: 16px;
		border-radius: 50%;
		background: #ffffff;
		cursor: pointer;
		margin-top: -6px;
		box-shadow: 0 2px 5px rgba(0,0,0,0.3);
	}
	input[type=range]::-webkit-slider-runnable-track {
		width: 100%;
		height: 4px;
		cursor: pointer;
		background: #30363d;
		border-radius: 2px;
	}
	input[type=range]:focus::-webkit-slider-runnable-track { background: #3b424b; }

	/* Big Download Button */
	.download-btn {
		width: 100%;
		background: #238636;
		color: white;
		border: none;
		padding: 14px;
		border-radius: 6px;
		font-size: 14px;
		font-weight: 600;
		cursor: pointer;
		transition: background 0.2s;
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 8px;
	}
	.download-btn:hover { background: #2ea043; }
</style>

<div class="layout">
	<!-- Left Sidebar -->
	<aside class="sidebar">
		<div class="brand">DT.Generator</div>
		{#each presets as p}
			<button class="preset-btn {p.name === current.name ? 'active' : ''}" on:click={() => selectPreset(p)}>
				{p.name}
			</button>
		{/each}
		<button class="new-btn" on:click={() => {
			const newPreset = { name: `Custom Preset ${presets.length}`, exposure:0, contrast:0, saturation:0, highlights:0, shadows:0 };
			presets = [...presets, newPreset];
			selectPreset(newPreset);
		}}>+ New Preset</button>
	</aside>

	<!-- Main Control Area -->
	<main class="main">
		<div class="editor-card">
			<header class="header">
				<div>
					<h2 style="margin-bottom: 4px;">{current.name}</h2>
					<span style="font-size: 12px; color: #8b949e;">Darktable Sidecar Generator</span>
				</div>
				<div style="font-size: 24px;">🎛️</div>
			</header>

			<div class="control-group">
				<div class="slider-item">
					<div class="label-row"><label for="exposure">Exposure</label> <span class="val">{current.exposure > 0 ? '+' : ''}{current.exposure.toFixed(1)}</span></div>
					<input id="exposure" type="range" min="-3" max="3" step="0.1" bind:value={current.exposure} />
				</div>

				<div class="slider-item">
					<div class="label-row"><label for="contrast">Contrast</label> <span class="val">{current.contrast}</span></div>
					<input id="contrast" type="range" min="-50" max="50" step="1" bind:value={current.contrast} />
				</div>

				<div class="slider-item">
					<div class="label-row"><label for="saturation">Saturation</label> <span class="val">{current.saturation}</span></div>
					<input id="saturation" type="range" min="-100" max="100" step="1" bind:value={current.saturation} />
				</div>

				<div class="slider-item">
					<div class="label-row"><label for="highlights">Highlights Recovery</label> <span class="val">{current.highlights}</span></div>
					<!-- Highlights ปกติใช้ค่าลบในการกู้แสง -->
					<input id="highlights" type="range" min="-100" max="0" step="1" bind:value={current.highlights} />
					<div style="font-size:10px; color:#484f58; text-align:right;">Negative value to recover sky</div>
				</div>

				<div class="slider-item">
					<div class="label-row"><label for="shadows">Shadows Lift</label> <span class="val">{current.shadows}</span></div>
					<input id="shadows" type="range" min="0" max="100" step="1" bind:value={current.shadows} />
				</div>
			</div>

			<button class="download-btn" on:click={download}>
				<span>Download .XMP File</span>
			</button>
		</div>
	</main>
</div>