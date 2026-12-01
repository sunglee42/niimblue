<script lang="ts">
  import { ImageEncoder, LabelType, PageColorType } from "@mmote/niimbluelib";
  import { connectionState, printerBusy, printerClient, printerMeta } from "$/stores/app";
  import { threshold } from "$/utils/post_process";

  let printMessage = $state("");
  async function printStrip(index: number) {
    if ($printerBusy || $connectionState !== "connected" || !strips[index]) return;
    const client = $printerClient;
    const meta = $printerMeta;
    const taskName = client.getPrintTaskType();
    if (!meta || !taskName) {
      printMessage = "無法辨識印表機的列印模式。";
      return;
    }
    $printerBusy = true;
    printMessage = `正在列印第 ${index + 1} 張…`;
    try {
      const image = new Image();
      image.src = strips[index];
      await image.decode();
      if ($printerClient !== client || $connectionState !== "connected") throw new Error("印表機已中斷連線");
      const canvas = document.createElement("canvas");
      canvas.width = Math.round(50 * meta.dpi / 25.4);
      canvas.height = Math.round(12 * meta.dpi / 25.4);
      const ctx = canvas.getContext("2d")!;
      // The 14 mm stock has 1 mm of physical margin on each side of the printhead.
      ctx.drawImage(image, 0, gap, 400, stripHeight, 0, 0, canvas.width, canvas.height);
      ctx.putImageData(threshold(ctx.getImageData(0, 0, canvas.width, canvas.height), 140), 0, 0);
      const encoded = ImageEncoder.encodeCanvas(canvas, PageColorType.SingleColor, meta.printDirection);
      const task = client.protocol.newPrintTask(taskName, {
        totalPages: 1, labelType: LabelType.WithGaps, density: meta.densityDefault,
        speed: 1, pageColor: PageColorType.SingleColor, statusTimeoutMs: 8000, statusPollIntervalMs: 100,
      });
      client.stopHeartbeat();
      try {
        await task.printInit();
        await task.printPage(encoded, 1);
        await task.waitForPageFinished();
        await task.waitForFinished();
      } finally {
        if ($printerClient === client && $connectionState === "connected") {
          try { await task.printEnd(); } finally { client.startHeartbeat(); }
        }
      }
      printMessage = `第 ${index + 1} 張列印完成。`;
    } catch (e) {
      printMessage = `第 ${index + 1} 張列印失敗：${e}`;
    } finally {
      $printerBusy = false;
    }
  }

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
  {#if fullWidth}
    <div class="d-flex flex-wrap gap-2 mt-3">
      {#each [0, 1, 2, 3] as i (i)}
        <button class="btn btn-primary btn-sm" disabled={!strips.length || $connectionState !== "connected" || $printerBusy}
          onclick={() => printStrip(i)}>列印第 {i + 1} 張</button>
      {/each}
    </div>
    <p class="form-text mb-0" role="status">{!strips.length ? "請先選擇圖片。" : ""} {$connectionState !== "connected" ? "請先連接標籤機。" : ""} {printMessage}</p>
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
