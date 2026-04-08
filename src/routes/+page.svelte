<script lang="ts">
	let imageFile: File | null = $state(null);
	let imageUrl: string = $state('');
	let caption: string = $state('');
	let fontSize: number = $state(48);
	let fontWeight: string = $state('bold');
	let textColor: string = $state('#000000');
	let backgroundColor: string = $state('#ffffff');
	let padding: number = $state(20);
	let canvasElement: HTMLCanvasElement = $state()!;
	let isDragging: boolean = $state(false);

	function loadImage(file: File) {
		if (file.type.startsWith('image/')) {
			imageFile = file;
			imageUrl = URL.createObjectURL(file);
		}
	}

	function handleImageUpload(event: Event) {
		const input = event.target as HTMLInputElement;
		if (input.files && input.files[0]) {
			loadImage(input.files[0]);
		}
	}

	function handleDrop(event: DragEvent) {
		event.preventDefault();
		isDragging = false;

		const files = event.dataTransfer?.files;
		if (files && files[0]) {
			loadImage(files[0]);
		}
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
		if (items) {
			for (const item of items) {
				if (item.type.startsWith('image/')) {
					const file = item.getAsFile();
					if (file) {
						loadImage(file);
						event.preventDefault();
					}
				}
			}
		}
	}

	$effect(() => {
		const handleGlobalPaste = (event: ClipboardEvent) => handlePaste(event);
		window.addEventListener('paste', handleGlobalPaste);

		return () => {
			window.removeEventListener('paste', handleGlobalPaste);
		};
	});

	function drawMeme() {
		if (!imageUrl || !canvasElement) return;

		const img = new Image();
		img.onload = () => {
			const ctx = canvasElement.getContext('2d');
			if (!ctx) return;

			// Scale down large images to max 1200px width
			const maxWidth = 1200;
			let drawWidth = img.width;
			let drawHeight = img.height;

			if (img.width > maxWidth) {
				const scale = maxWidth / img.width;
				drawWidth = maxWidth;
				drawHeight = img.height * scale;
			}

			// Calculate caption box height
			ctx.font = `${fontWeight} ${fontSize}px Arial`;
			const textHeight = fontSize * 1.2; // Line height
			const lines = wrapText(ctx, caption, drawWidth - padding * 2);
			const captionBoxHeight = lines.length * textHeight + padding * 2;

			// Set canvas size
			canvasElement.width = drawWidth;
			canvasElement.height = drawHeight + captionBoxHeight;

			// Draw caption box
			ctx.fillStyle = backgroundColor;
			ctx.fillRect(0, 0, drawWidth, captionBoxHeight);

			// Draw text
			ctx.fillStyle = textColor;
			ctx.font = `${fontWeight} ${fontSize}px Arial`;
			ctx.textBaseline = 'top';

			lines.forEach((line, i) => {
				const textWidth = ctx.measureText(line).width;
				const x = (drawWidth - textWidth) / 2; // Center text
				const y = padding + i * textHeight;
				ctx.fillText(line, x, y);
			});

			// Draw scaled image below caption
			ctx.drawImage(img, 0, captionBoxHeight, drawWidth, drawHeight);
		};
		img.src = imageUrl;
	}

	function wrapText(ctx: CanvasRenderingContext2D, text: string, maxWidth: number): string[] {
		const words = text.split(' ');
		const lines: string[] = [];
		let currentLine = '';

		for (const word of words) {
			const testLine = currentLine ? `${currentLine} ${word}` : word;
			const metrics = ctx.measureText(testLine);

			if (metrics.width > maxWidth && currentLine) {
				lines.push(currentLine);
				currentLine = word;
			} else {
				currentLine = testLine;
			}
		}

		if (currentLine) {
			lines.push(currentLine);
		}

		return lines.length > 0 ? lines : [''];
	}

	function downloadMeme() {
		if (!canvasElement) return;

		const link = document.createElement('a');
		link.download = 'meme.png';
		link.href = canvasElement.toDataURL('image/png');
		link.click();
	}

	$effect(() => {
		if (imageUrl) {
			// Include all dependencies to trigger redraw on any change
			caption;
			fontSize;
			fontWeight;
			textColor;
			backgroundColor;
			padding;
			setTimeout(drawMeme, 0);
		}
	});
</script>

<div
	class="container"
	ondrop={handleDrop}
	ondragover={handleDragOver}
	ondragleave={handleDragLeave}
	role="application"
>
	<h1>Meme Captioner</h1>
	<p class="subtitle">Drag & drop, paste (Ctrl+V), or upload an image to get started!</p>

	<div class="upload-section" class:dragging={isDragging}>
		<label for="image-upload" class="upload-btn">
			Choose Image
			<input
				id="image-upload"
				type="file"
				accept="image/*"
				onchange={handleImageUpload}
			/>
		</label>
	</div>

	{#if imageUrl}
		<div class="editor">
			<div class="controls">
				<div class="control-group">
					<label for="caption">Caption Text</label>
					<textarea
						id="caption"
						bind:value={caption}
						placeholder="Enter your caption here..."
						rows="3"
					></textarea>
				</div>

				<div class="control-row">
					<div class="control-group">
						<label for="font-size">Font Size: {fontSize}px</label>
						<input
							id="font-size"
							type="range"
							min="20"
							max="200"
							bind:value={fontSize}
						/>
					</div>

					<div class="control-group">
						<label for="padding">Padding: {padding}px</label>
						<input
							id="padding"
							type="range"
							min="10"
							max="50"
							bind:value={padding}
						/>
					</div>
				</div>

				<div class="control-row">
					<div class="control-group">
						<label for="font-weight">Font Weight</label>
						<select id="font-weight" bind:value={fontWeight}>
							<option value="normal">Normal</option>
							<option value="bold">Bold</option>
						</select>
					</div>

					<div class="control-group">
						<label for="text-color">Text Color</label>
						<input
							id="text-color"
							type="color"
							bind:value={textColor}
						/>
					</div>

					<div class="control-group">
						<label for="bg-color">Background Color</label>
						<input
							id="bg-color"
							type="color"
							bind:value={backgroundColor}
						/>
					</div>
				</div>

				{#if caption}
					<button class="download-btn" onclick={downloadMeme}>
						Download Meme
					</button>
				{/if}
			</div>

			<div class="preview">
				<canvas bind:this={canvasElement}></canvas>
			</div>
		</div>
	{/if}
</div>

<style>
	:global(body) {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
	}

	.container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 2rem;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
	}

	h1 {
		text-align: center;
		color: white;
		margin-bottom: 0.5rem;
		font-size: 3rem;
		font-weight: 800;
		text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
	}

	.subtitle {
		text-align: center;
		color: rgba(255, 255, 255, 0.95);
		margin-bottom: 2.5rem;
		font-size: 1.1rem;
		text-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
	}

	.upload-section {
		text-align: center;
		margin-bottom: 2.5rem;
		padding: 3rem;
		border: 3px dashed rgba(255, 255, 255, 0.3);
		border-radius: 20px;
		transition: all 0.3s ease;
		background: rgba(255, 255, 255, 0.05);
		backdrop-filter: blur(10px);
	}

	.upload-section.dragging {
		border-color: #57F287;
		background: rgba(87, 242, 135, 0.15);
		transform: scale(1.02);
	}

	.upload-btn {
		display: inline-block;
		padding: 1.25rem 2.5rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-radius: 12px;
		cursor: pointer;
		font-weight: 700;
		font-size: 1.1rem;
		transition: all 0.3s ease;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
		border: 2px solid rgba(255, 255, 255, 0.2);
	}

	.upload-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
		border-color: rgba(255, 255, 255, 0.4);
	}

	.upload-btn input[type="file"] {
		display: none;
	}

	.editor {
		display: grid;
		grid-template-columns: 400px 1fr;
		gap: 2rem;
		margin-top: 2rem;
	}

	.controls {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		background: rgba(255, 255, 255, 0.95);
		padding: 2rem;
		border-radius: 20px;
		box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
		backdrop-filter: blur(10px);
		height: fit-content;
	}

	.control-group {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.control-row {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1.25rem;
	}

	.control-row:has(> :nth-child(3)) {
		grid-template-columns: 1fr 1fr 1fr;
	}

	label {
		font-weight: 700;
		color: #2d3748;
		font-size: 0.95rem;
		letter-spacing: 0.3px;
	}

	textarea {
		padding: 1rem;
		border: 2px solid #e2e8f0;
		border-radius: 12px;
		font-family: inherit;
		font-size: 1rem;
		resize: vertical;
		transition: all 0.2s;
		background: white;
	}

	textarea:focus {
		outline: none;
		border-color: #667eea;
		box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
	}

	input[type="range"] {
		width: 100%;
		height: 8px;
		border-radius: 5px;
		background: linear-gradient(to right, #667eea 0%, #764ba2 100%);
		outline: none;
		-webkit-appearance: none;
	}

	input[type="range"]::-webkit-slider-thumb {
		-webkit-appearance: none;
		appearance: none;
		width: 20px;
		height: 20px;
		border-radius: 50%;
		background: white;
		cursor: pointer;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
		border: 3px solid #667eea;
	}

	input[type="range"]::-moz-range-thumb {
		width: 20px;
		height: 20px;
		border-radius: 50%;
		background: white;
		cursor: pointer;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
		border: 3px solid #667eea;
	}

	select,
	input[type="color"] {
		padding: 0.75rem;
		border: 2px solid #e2e8f0;
		border-radius: 12px;
		font-size: 1rem;
		background: white;
		transition: all 0.2s;
		cursor: pointer;
	}

	select:focus,
	input[type="color"]:focus {
		outline: none;
		border-color: #667eea;
		box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
	}

	input[type="color"] {
		height: 50px;
		padding: 0.25rem;
	}

	.download-btn {
		padding: 1.25rem;
		background: linear-gradient(135deg, #57F287 0%, #3BA55D 100%);
		color: white;
		border: none;
		border-radius: 12px;
		font-weight: 700;
		font-size: 1.1rem;
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 4px 15px rgba(87, 242, 135, 0.3);
		margin-top: 0.5rem;
	}

	.download-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(87, 242, 135, 0.4);
	}

	.download-btn:active {
		transform: translateY(0);
	}

	.preview {
		display: flex;
		justify-content: center;
		align-items: flex-start;
		background: rgba(255, 255, 255, 0.1);
		padding: 2rem;
		border-radius: 20px;
		backdrop-filter: blur(10px);
		min-height: 400px;
	}

	canvas {
		max-width: 100%;
		height: auto;
		border-radius: 16px;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
	}

	@media (max-width: 1000px) {
		.editor {
			grid-template-columns: 1fr;
		}

		.controls {
			order: 2;
		}

		.preview {
			order: 1;
		}

		h1 {
			font-size: 2.5rem;
		}
	}

	@media (max-width: 600px) {
		h1 {
			font-size: 2rem;
		}

		.subtitle {
			font-size: 1rem;
		}

		.control-row {
			grid-template-columns: 1fr;
		}

		.control-row:has(> :nth-child(3)) {
			grid-template-columns: 1fr;
		}
	}
</style>
