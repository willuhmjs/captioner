<script lang="ts">
	let imageUrl = $state('');
	let topCaption = $state('When your deploy works on first try');
	let bottomCaption = $state('');
	let showTopCaption = $state(true);
	let showBottomCaption = $state(false);
	let fontSize = $state(56);
	let fontWeight = $state('800');
	let fontStyle = $state('normal');
	let fontFamily = $state('Arial');
	let textAlign = $state<CanvasTextAlign>('center');
	let textColor = $state('#000000');
	let backgroundColor = $state('#ffffff');
	let paddingY = $state(22);
	let paddingX = $state(30);
	let maxImageWidth = $state(1400);
	let lineHeightMultiplier = $state(1.18);
	let letterSpacing = $state(0);
	let selectedTheme = $state('Caption Bar');
	let copyStatus = $state('');
	let isDragging = $state(false);
	let canvasElement: HTMLCanvasElement = $state()!;

	function resetDefaultStyle() {
		selectedTheme = 'Caption Bar';
		showTopCaption = true;
		showBottomCaption = false;
		fontSize = 56;
		fontWeight = '800';
		fontStyle = 'normal';
		fontFamily = 'Arial';
		textAlign = 'center';
		textColor = '#000000';
		backgroundColor = '#ffffff';
		paddingY = 22;
		paddingX = 30;
		lineHeightMultiplier = 1.18;
		letterSpacing = 0;
	}

	type ThemeName = 'Caption Bar' | 'Classic Impact' | 'Minimal';

	function applyTheme(theme: ThemeName) {
		selectedTheme = theme;

		if (theme === 'Caption Bar') {
			showTopCaption = true;
			showBottomCaption = false;
			fontFamily = 'Arial';
			fontWeight = '800';
			fontStyle = 'normal';
			fontSize = 56;
			textAlign = 'center';
			textColor = '#000000';
			backgroundColor = '#ffffff';
			paddingY = 22;
			paddingX = 30;
			lineHeightMultiplier = 1.18;
			letterSpacing = 0;
			return;
		}

		if (theme === 'Classic Impact') {
			showTopCaption = true;
			showBottomCaption = true;
			fontFamily = 'Impact';
			fontWeight = '700';
			fontStyle = 'normal';
			fontSize = 64;
			textAlign = 'center';
			textColor = '#ffffff';
			backgroundColor = '#101010';
			paddingY = 18;
			paddingX = 24;
			lineHeightMultiplier = 1.06;
			letterSpacing = 1;
			return;
		}

		showTopCaption = true;
		showBottomCaption = false;
		fontFamily = 'Helvetica';
		fontWeight = '500';
		fontStyle = 'normal';
		fontSize = 44;
		textAlign = 'center';
		textColor = '#1a1a1a';
		backgroundColor = '#f5f5f5';
		paddingY = 20;
		paddingX = 26;
		lineHeightMultiplier = 1.25;
		letterSpacing = 0;
	}

	function loadImage(file: File) {
		if (!file.type.startsWith('image/')) return;

		if (imageUrl) {
			URL.revokeObjectURL(imageUrl);
		}

		imageUrl = URL.createObjectURL(file);
	}

	function handleImageUpload(event: Event) {
		const input = event.target as HTMLInputElement;
		const file = input.files?.[0];
		if (file) loadImage(file);
	}

	function handleDrop(event: DragEvent) {
		event.preventDefault();
		isDragging = false;
		const file = event.dataTransfer?.files?.[0];
		if (file) loadImage(file);
	}

	function handleDragOver(event: DragEvent) {
		event.preventDefault();
		isDragging = true;
	}

	function handleDragLeave(event: DragEvent) {
		event.preventDefault();
		isDragging = false;
	}

	function handlePaste(event: ClipboardEvent) {
		const items = event.clipboardData?.items;
		if (!items) return;

		for (const item of items) {
			if (!item.type.startsWith('image/')) continue;
			const file = item.getAsFile();
			if (!file) continue;
			loadImage(file);
			event.preventDefault();
			break;
		}
	}

	$effect(() => {
		const onGlobalPaste = (event: ClipboardEvent) => handlePaste(event);
		window.addEventListener('paste', onGlobalPaste);
		return () => window.removeEventListener('paste', onGlobalPaste);
	});

	$effect(() => {
		return () => {
			if (imageUrl) URL.revokeObjectURL(imageUrl);
		};
	});

	function applyLetterSpacing(ctx: CanvasRenderingContext2D, text: string, x: number, y: number) {
		if (letterSpacing === 0) {
			ctx.fillText(text, x, y);
			return;
		}

		let drawX = x;
		for (const char of text) {
			ctx.fillText(char, drawX, y);
			drawX += ctx.measureText(char).width + letterSpacing;
		}
	}

	function measureLine(ctx: CanvasRenderingContext2D, line: string): number {
		if (letterSpacing === 0) return ctx.measureText(line).width;
		let total = 0;
		for (let i = 0; i < line.length; i += 1) {
			total += ctx.measureText(line[i]).width;
			if (i < line.length - 1) total += letterSpacing;
		}
		return total;
	}

	function wrapText(ctx: CanvasRenderingContext2D, text: string, maxWidth: number): string[] {
		const normalized = text.trim().replace(/\s+/g, ' ');
		if (!normalized) return [];

		const words = normalized.split(' ');
		const lines: string[] = [];
		let current = '';

		for (const word of words) {
			const candidate = current ? `${current} ${word}` : word;
			if (measureLine(ctx, candidate) <= maxWidth || !current) {
				current = candidate;
			} else {
				lines.push(current);
				current = word;
			}
		}

		if (current) lines.push(current);
		return lines;
	}

	function captionHeight(lines: string[], lineHeight: number): number {
		if (lines.length === 0) return 0;
		return lines.length * lineHeight + paddingY * 2;
	}

	function drawMeme() {
		if (!canvasElement || !imageUrl) return;

		const img = new Image();
		img.onload = () => {
			const ctx = canvasElement.getContext('2d');
			if (!ctx) return;

			const scale = Math.min(1, maxImageWidth / img.width);
			const drawWidth = Math.round(img.width * scale);
			const drawHeight = Math.round(img.height * scale);

			ctx.font = `${fontStyle} ${fontWeight} ${fontSize}px ${fontFamily}`;
			const textAreaWidth = Math.max(0, drawWidth - paddingX * 2);
			const topLines = showTopCaption ? wrapText(ctx, topCaption, textAreaWidth) : [];
			const bottomLines = showBottomCaption ? wrapText(ctx, bottomCaption, textAreaWidth) : [];
			const lineHeight = Math.round(fontSize * lineHeightMultiplier);
			const topBarHeight = captionHeight(topLines, lineHeight);
			const bottomBarHeight = captionHeight(bottomLines, lineHeight);

			canvasElement.width = drawWidth;
			canvasElement.height = drawHeight + topBarHeight + bottomBarHeight;

			if (topBarHeight > 0) {
				ctx.fillStyle = backgroundColor;
				ctx.fillRect(0, 0, drawWidth, topBarHeight);
			}

			ctx.drawImage(img, 0, topBarHeight, drawWidth, drawHeight);

			if (bottomBarHeight > 0) {
				ctx.fillStyle = backgroundColor;
				ctx.fillRect(0, topBarHeight + drawHeight, drawWidth, bottomBarHeight);
			}

			ctx.fillStyle = textColor;
			ctx.font = `${fontStyle} ${fontWeight} ${fontSize}px ${fontFamily}`;
			ctx.textBaseline = 'top';

			topLines.forEach((line, index) => {
				const lineWidth = measureLine(ctx, line);
				let x = paddingX;
				if (textAlign === 'center') x = (drawWidth - lineWidth) / 2;
				if (textAlign === 'right') x = drawWidth - paddingX - lineWidth;
				const y = paddingY + index * lineHeight;
				applyLetterSpacing(ctx, line, x, y);
			});

			bottomLines.forEach((line, index) => {
				const lineWidth = measureLine(ctx, line);
				let x = paddingX;
				if (textAlign === 'center') x = (drawWidth - lineWidth) / 2;
				if (textAlign === 'right') x = drawWidth - paddingX - lineWidth;
				const y = topBarHeight + drawHeight + paddingY + index * lineHeight;
				applyLetterSpacing(ctx, line, x, y);
			});
		};

		img.src = imageUrl;
	}

	function downloadMeme() {
		if (!canvasElement) return;
		const link = document.createElement('a');
		link.download = 'discord-meme.png';
		link.href = canvasElement.toDataURL('image/png');
		link.click();
	}

	async function copyMemeToClipboard() {
		copyStatus = '';
		if (!canvasElement) return;

		if (!window.ClipboardItem || !navigator.clipboard?.write) {
			copyStatus = 'Clipboard image copy is not supported in this browser.';
			return;
		}

		try {
			const blob = await new Promise<Blob | null>((resolve) => {
				canvasElement.toBlob((result) => resolve(result), 'image/png');
			});

			if (!blob) {
				copyStatus = 'Failed to create image for clipboard.';
				return;
			}

			await navigator.clipboard.write([new ClipboardItem({ 'image/png': blob })]);
			copyStatus = 'Copied image to clipboard. Paste directly into Discord.';
		} catch {
			copyStatus = 'Copy failed. Try Download PNG instead.';
		}
	}

	$effect(() => {
		if (!imageUrl) return;

		topCaption;
		bottomCaption;
		showTopCaption;
		showBottomCaption;
		fontSize;
		fontWeight;
		fontStyle;
		fontFamily;
		textAlign;
		textColor;
		backgroundColor;
		paddingY;
		paddingX;
		maxImageWidth;
		lineHeightMultiplier;
		letterSpacing;
		selectedTheme;

		setTimeout(drawMeme, 0);
	});
</script>

<div
	class="page"
	ondrop={handleDrop}
	ondragover={handleDragOver}
	ondragleave={handleDragLeave}
	role="application"
>
	<header class="hero">
		<h1>Captioner</h1>
		<p>Top-caption bar meme editor for Discord. Drop, paste, style, download.</p>
	</header>

	<section class="uploader" class:dragging={isDragging}>
		<label class="upload-btn" for="image-upload">
			Select Image
			<input id="image-upload" type="file" accept="image/*" onchange={handleImageUpload} />
		</label>
		<span class="hint">or paste an image from clipboard</span>
	</section>

	{#if imageUrl}
		<section class="workspace">
			<div class="controls card">
				<div class="control">
					<label for="theme">Preset Theme</label>
					<select
						id="theme"
						bind:value={selectedTheme}
						onchange={(event) => applyTheme((event.currentTarget as HTMLSelectElement).value as ThemeName)}
					>
						<option value="Caption Bar">Caption Bar</option>
						<option value="Classic Impact">Classic Impact</option>
						<option value="Minimal">Minimal</option>
					</select>
				</div>

				<div class="grid two">
					<label class="toggle">
						<input type="checkbox" bind:checked={showTopCaption} />
						<span>Enable Top Caption</span>
					</label>
					<label class="toggle">
						<input type="checkbox" bind:checked={showBottomCaption} />
						<span>Enable Bottom Caption</span>
					</label>
				</div>

				<div class="control">
					<label for="top-caption">Top Caption</label>
					<textarea
						id="top-caption"
						bind:value={topCaption}
						rows="3"
						placeholder="Type top caption"
					></textarea>
				</div>

				{#if showBottomCaption}
					<div class="control">
						<label for="bottom-caption">Bottom Caption</label>
						<textarea
							id="bottom-caption"
							bind:value={bottomCaption}
							rows="3"
							placeholder="Type bottom caption"
						></textarea>
					</div>
				{/if}

				<div class="grid two">
					<div class="control">
						<label for="font-size">Font Size: {fontSize}px</label>
						<input id="font-size" type="range" min="20" max="140" bind:value={fontSize} />
					</div>
					<div class="control">
						<label for="line-height">Line Height: {lineHeightMultiplier.toFixed(2)}</label>
						<input id="line-height" type="range" min="1" max="1.8" step="0.01" bind:value={lineHeightMultiplier} />
					</div>
				</div>

				<div class="grid three">
					<div class="control">
						<label for="font-family">Font</label>
						<select id="font-family" bind:value={fontFamily}>
							<option value="Arial">Arial</option>
							<option value="Impact">Impact</option>
							<option value="Helvetica">Helvetica</option>
							<option value="Verdana">Verdana</option>
							<option value="Georgia">Georgia</option>
						</select>
					</div>
					<div class="control">
						<label for="font-weight">Weight</label>
						<select id="font-weight" bind:value={fontWeight}>
							<option value="400">Normal</option>
							<option value="600">Semi Bold</option>
							<option value="700">Bold</option>
							<option value="800">Extra Bold</option>
						</select>
					</div>
					<div class="control">
						<label for="font-style">Style</label>
						<select id="font-style" bind:value={fontStyle}>
							<option value="normal">Normal</option>
							<option value="italic">Italic</option>
						</select>
					</div>
				</div>

				<div class="grid three">
					<div class="control">
						<label for="text-align">Alignment</label>
						<select id="text-align" bind:value={textAlign}>
							<option value="left">Left</option>
							<option value="center">Center</option>
							<option value="right">Right</option>
						</select>
					</div>
					<div class="control">
						<label for="letter-spacing">Letter Spacing: {letterSpacing}px</label>
						<input id="letter-spacing" type="range" min="-1" max="8" step="0.2" bind:value={letterSpacing} />
					</div>
					<div class="control">
						<label for="max-image-width">Max Width: {maxImageWidth}px</label>
						<input id="max-image-width" type="range" min="600" max="1800" step="50" bind:value={maxImageWidth} />
					</div>
				</div>

				<div class="grid four">
					<div class="control">
						<label for="text-color">Text Color</label>
						<input id="text-color" type="color" bind:value={textColor} />
					</div>
					<div class="control">
						<label for="bg-color">Caption Bar Color</label>
						<input id="bg-color" type="color" bind:value={backgroundColor} />
					</div>
					<div class="control">
						<label for="padding-y">Vertical Padding: {paddingY}px</label>
						<input id="padding-y" type="range" min="8" max="80" bind:value={paddingY} />
					</div>
					<div class="control">
						<label for="padding-x">Horizontal Padding: {paddingX}px</label>
						<input id="padding-x" type="range" min="8" max="120" bind:value={paddingX} />
					</div>
				</div>

				<div class="actions">
					<button class="btn alt" onclick={resetDefaultStyle}>Reset Default Style</button>
					<button class="btn alt2" onclick={copyMemeToClipboard}>Copy to Clipboard</button>
					<button class="btn" onclick={downloadMeme}>Download PNG</button>
				</div>
				{#if copyStatus}
					<p class="status">{copyStatus}</p>
				{/if}
			</div>

			<div class="preview card">
				<canvas bind:this={canvasElement}></canvas>
			</div>
		</section>
	{/if}
</div>

<style>
	:global(body) {
		min-height: 100vh;
		background:
			radial-gradient(circle at 15% 15%, #c2ffd7 0%, transparent 45%),
			radial-gradient(circle at 85% 0%, #c9e2ff 0%, transparent 48%),
			linear-gradient(135deg, #f5f7fb 0%, #eaf0f9 100%);
	}

	.page {
		max-width: 1360px;
		margin: 0 auto;
		padding: 2rem 1rem 2.6rem;
		font-family: 'Trebuchet MS', 'Verdana', sans-serif;
		color: #1b2430;
	}

	.hero {
		text-align: center;
		margin-bottom: 1.4rem;
	}

	h1 {
		font-size: clamp(2rem, 4vw, 3.2rem);
		line-height: 1;
		margin: 0 0 0.65rem;
		letter-spacing: 0.03em;
	}

	.hero p {
		margin: 0;
		font-size: 1.05rem;
		color: #3f4a5c;
	}

	.uploader {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		align-items: center;
		gap: 0.8rem 1rem;
		margin-bottom: 1.2rem;
		border: 2px dashed #95a7be;
		background: rgba(255, 255, 255, 0.7);
		border-radius: 14px;
		padding: 1.25rem;
		transition: border-color 150ms ease, transform 150ms ease, background 150ms ease;
	}

	.uploader.dragging {
		border-color: #2f6ad9;
		background: rgba(218, 232, 255, 0.82);
		transform: scale(1.01);
	}

	.upload-btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.7rem 1.2rem;
		border-radius: 10px;
		background: #2f6ad9;
		color: #ffffff;
		font-weight: 700;
		cursor: pointer;
	}

	.upload-btn input {
		display: none;
	}

	.hint {
		font-size: 0.95rem;
		color: #55657f;
	}

	.workspace {
		display: grid;
		grid-template-columns: 400px minmax(0, 1fr);
		gap: 1rem;
		align-items: start;
	}

	.card {
		background: rgba(255, 255, 255, 0.84);
		border: 1px solid rgba(66, 95, 137, 0.2);
		border-radius: 14px;
		box-shadow: 0 12px 30px rgba(38, 60, 94, 0.12);
	}

	.controls {
		padding: 1rem;
		display: flex;
		flex-direction: column;
		gap: 0.85rem;
	}

	.control {
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
	}

	.toggle {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.9rem;
		font-weight: 700;
		padding: 0.55rem 0.7rem;
		border: 1px solid #c2d0e3;
		border-radius: 9px;
		background: #ffffff;
	}

	.toggle input {
		accent-color: #2f6ad9;
	}

	label {
		font-size: 0.85rem;
		font-weight: 700;
		letter-spacing: 0.02em;
		color: #22324a;
	}

	textarea,
	select,
	input[type='color'] {
		font: inherit;
		border: 1px solid #c2d0e3;
		border-radius: 9px;
		padding: 0.6rem 0.7rem;
		background: #ffffff;
	}

	textarea {
		min-height: 84px;
		resize: vertical;
	}

	input[type='range'] {
		width: 100%;
		accent-color: #2f6ad9;
	}

	input[type='color'] {
		height: 42px;
		padding: 0.2rem;
	}

	.grid {
		display: grid;
		gap: 0.65rem;
	}

	.two {
		grid-template-columns: repeat(2, minmax(0, 1fr));
	}

	.three {
		grid-template-columns: repeat(3, minmax(0, 1fr));
	}

	.four {
		grid-template-columns: repeat(4, minmax(0, 1fr));
	}

	.actions {
		display: flex;
		gap: 0.7rem;
		padding-top: 0.2rem;
	}

	.btn {
		flex: 1;
		font: inherit;
		font-weight: 700;
		border: none;
		border-radius: 10px;
		padding: 0.68rem 0.8rem;
		background: #2f6ad9;
		color: #fff;
		cursor: pointer;
	}

	.btn.alt {
		background: #253650;
	}

	.btn.alt2 {
		background: #115e45;
	}

	.status {
		font-size: 0.85rem;
		color: #1b4d3e;
		background: #e3f5ee;
		border: 1px solid #b7e5d5;
		border-radius: 9px;
		padding: 0.55rem 0.65rem;
	}

	.preview {
		padding: 0.85rem;
		display: flex;
		justify-content: center;
		align-items: flex-start;
		overflow: auto;
	}

	canvas {
		max-width: 100%;
		height: auto;
		border-radius: 6px;
		box-shadow: 0 8px 22px rgba(19, 32, 51, 0.2);
	}

	@media (max-width: 1080px) {
		.workspace {
			grid-template-columns: 1fr;
		}

		.controls {
			order: 2;
		}

		.preview {
			order: 1;
		}
	}

	@media (max-width: 760px) {
		.two,
		.three,
		.four {
			grid-template-columns: 1fr;
		}

		.actions {
			flex-direction: column;
		}
	}
</style>
