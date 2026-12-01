<script lang="ts">
  let { fullWidth = false }: { fullWidth?: boolean } = $props();
  const width = $derived(fullWidth ? 400 : 368);
  const inputId = $props.id();
  const stripHeight = 96;
  const gap = 8;
  const count = 4;
  const height = count * stripHeight + (count - 1) * gap;

  let source = $state<HTMLImageElement>();
  let zoom = $state(1);
  let x = $state(0);
  let y = $state(0);
  let drag: { id: number; left: number; top: number; x: number; y: number } | undefined;

  function reset() {
    zoom = 1;
    x = 0;
    y = 0;
  }

  function startDrag(e: PointerEvent) {
    if (!e.isPrimary || e.button !== 0) return;
    (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
    drag = { id: e.pointerId, left: e.clientX, top: e.clientY, x, y };
  }

  function move(e: PointerEvent) {
    if (drag?.id !== e.pointerId) return;
    const ratio = 400 / (e.currentTarget as HTMLElement).getBoundingClientRect().width;
    x = drag.x + (e.clientX - drag.left) * ratio;
    y = drag.y + (e.clientY - drag.top) * ratio;
  }
  let joined = $state(true);
  let error = $state("");
  let selection = 0;

  async function preview(event: Event) {
    const file = (event.currentTarget as HTMLInputElement).files?.[0];
    const request = ++selection;
    source = undefined;
    drag = undefined;
    reset();
    error = "";
    if (!file) return;

    const url = URL.createObjectURL(file);
    try {
      const image = new Image();
      image.src = url;
      await image.decode();
      if (request !== selection) return;

      source = image;
    } catch {
      if (request === selection) error = "無法讀取圖片，請改用 PNG 或 JPEG。";
    } finally {
      URL.revokeObjectURL(url);
    }
  }
  const strips = $derived.by(() => {
    const image = source;
    if (!image) return [];
    const frame = document.createElement("canvas");
    frame.width = width;
    frame.height = height;
    const ctx = frame.getContext("2d")!;
    ctx.fillStyle = "white";
    ctx.fillRect(0, 0, width, height);
    const scale = zoom * Math.min(width / image.width, height / image.height);
    const w = image.width * scale;
    const h = image.height * scale;
    ctx.drawImage(image, (width - w) / 2 + x, (height - h) / 2 + y, w, h);

    const label = document.createElement("canvas");
    label.width = 400;
    label.height = 112;
    const paper = label.getContext("2d")!;
    return Array.from({ length: count }, (_, i) => {
      paper.fillStyle = "white";
      paper.fillRect(0, 0, label.width, label.height);
      paper.drawImage(frame, 0, i * (stripHeight + gap), width, stripHeight, 400 - width, gap, width, stripHeight);
      return label.toDataURL();
    });
  });
</script>

<details open data-bs-theme="dark" class="card p-3 mb-3">
  <summary class="fw-semibold">N1 四張拼貼編輯器 · {fullWidth ? "左右滿版" : "左側留白 4 mm"} · EW 14 × 50 mm</summary>
  <label class="form-label mt-3" for={inputId}>選擇圖片</label>
  <input id={inputId} class="form-control" type="file" accept="image/*" onchange={preview} />
  <p class="form-text">建議 {width} × 408 px。圖片會等比例置中，比例不同時以白色補邊。三道接縫各略過原圖 8 px。</p>
  {#if error}<p role="alert">{error}</p>{/if}
  {#if strips.length}
    <div class="d-flex flex-wrap align-items-center gap-3 mb-2">
      <label>縮放 {Math.round(zoom * 100)}% <input type="range" min="0.1" max="4" step="0.01" bind:value={zoom} /></label>
      <button class="btn btn-outline-light btn-sm" onclick={reset}>重設位置與縮放</button>
    </div>
    <p class="form-text">在貼紙上拖曳圖片以調整位置。</p>
    <label class="mb-2"><input type="checkbox" bind:checked={joined} /> 拼接顯示（相鄰白邊重疊 1 mm）</label>
    <div class="labels" role="group" aria-label="圖片位置" class:joined
      onpointerdown={startDrag} onpointermove={move} onlostpointercapture={() => drag = undefined}>
      {#each strips as strip, i (i)}
        <img draggable="false" src={strip} alt={`第 ${i + 1} 張貼紙（從上往下）`} />
      {/each}
    </div>
    <div class="d-flex flex-wrap gap-2 mt-3">
      {#each strips as strip, i (i)}
        <a class="btn btn-outline-light btn-sm" href={strip} download={`N1-${i + 1}.png`}>下載第 {i + 1} 張</a>
      {/each}
    </div>
  {/if}
</details>

<style>
  details { background-color: #21262d; color: #f1f4f8; color-scheme: dark; }
  .form-text { color: #c4cdd7; }
  .labels { width: min(100%, 400px); touch-action: none; user-select: none; cursor: grab; }
  .labels:active { cursor: grabbing; }
  .labels img { display: block; width: 100%; height: auto; }
  .labels img + img { margin-top: .75rem; }
  /* 8 pixels of paper overlap on a 400-pixel-wide label. */
  .labels.joined img + img { margin-top: -2%; }
</style>
